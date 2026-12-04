# 0011: Settings and secrets split out

<!-- Add a line for this record to the index in docs/design/README.md (CI checks). -->

Status: Proposed
Date: 2026-12-04
Authors: andronics; drafted by Claude

## Context

`interpose.settings` and `interpose.secret` now live in their own repositories, as modules with one
reason to change each:

| Here | Now | Import | Repository | Release |
|---|---|---|---|---|
| `interpose.settings` | settings | `settings` | [andronics/settings](https://github.com/andronics/settings) | v1.0.0 |
| `interpose.secret` | secret | `secret` | [andronics/secret](https://github.com/andronics/secret) | v1.0.0 |

Settings changed in most of interpose's releases, and in every breaking one, so every consumer took
releases for modules it may not use. Without a record here, both copies can keep changing and drift
apart ([#70](https://github.com/metalayerlab/interpose/issues/70)). settings' scope record held its
1.0.0 until this library had recorded its side of the split; settings released 1.0.0 on 2026-12-04,
before this record was approved.

The new modules are not byte-for-byte copies of interpose v0.5.0. Before their first releases they
fixed cases where a `ConfigError` or an escaping exception behaved differently, closed some places
where an error could carry a secret, and changed a few values on purpose. Section 4 compares the two,
row by row.

Constraints:

- **Consumers.** The public ones, [sluice](https://github.com/metalayerlab/sluice) and
  [mitm-proxy](https://github.com/metalayerlab/mitm-proxy), pin interpose v0.5.0 and import both
  modules; others do too. Both new modules now have a 1.0.0 release to move to.
- **What stays.** `interpose.pipeline` and `interpose.metrics` stay here, unchanged. Neither imports
  the two modules or PyYAML, and nor does anything in `scripts/`, `benchmarks/` or `meta/` (checked
  with `git grep` at `62f81a9`).
- **Records.** 0001 put settings and secrets in interpose; 0007, 0009 and 0010 extended them. They are
  Implemented and stay as written; this record amends 0001's scope and, through questions 2 and 7, one
  rule each of 0010's and 0009's (see Consequences).

## Decision

### 1. The two modules are frozen: security fixes only

From this record's approval, `src/interpose/settings.py`, `src/interpose/secret.py`, their tests and
their wiki sections take security fixes only.

**Admitted:** a change that stops a secret setting's value, a secret leaf, text expanded from a
variable, or a secret file's content from reaching an error message, a warning, a `repr()`, or an
exception an application is likely to print or log; or one that stops configuration from making the
process read a file or variable it wasn't meant to (0009's decisions C and E). With it go the test
that fails without it and the wiki lines it changes.

**How:** a fix is the one the new module made, ported with the same behaviour and the same text, so
the copies converge rather than drift. A problem found here first is fixed in the new module first, or
in the same change set, then ported. Each one is a `fix(settings):` or `fix(secret):` PR that says in
its body which admitted case it is, and is released as a patch ([question 7](#open-questions)).

**Excluded:** everything else, including a crash that becomes a `ConfigError` but leaks nothing, error
text changed for clarity, features, options, refactoring, typing and performance, and the new modules'
deliberate changes (`ConfigError.category`, `SecretError`, `read_secret_dir`'s values, the depth limit,
the default-type check). A consumer gets those by moving. Repository-wide work (dependency, template
and CI updates) goes on as before; it doesn't change the modules.

**Admitted now**, from section 4's comparison, as questions 1 to 6 recommend:

| Rows | What | Port |
|---|---|---|
| 7, 8 | A YAML error carries text from the file, or escapes as Python's own exception | settings' handler around `yaml.safe_load` |
| 12 | An error about a `secret_file` path from a variable names the expanded path | settings' rule: the path as written |
| 13 | A list section's check error shows the items of an expanded value | settings' masking of those items |
| 26 | Comparing two `Secret`s can raise an exception holding the value | secret's encoding in `__eq__` |
| 23 | `read_secret_dir` keeps a non-UTF-8 file's bytes on the error's `__context__` | secret's raise outside the handler |

Rows 15 and 16 (the same kind of `__context__` in settings) wait for a fix in settings, then are
ported under this rule; row 25 is excluded ([questions 5 and 6](#open-questions)).

### 2. How a consumer moves

**Imports.** The names are the same, from a new place:

| Before | After |
|---|---|
| `from interpose.settings import ...` (the twelve names) | `from settings import ...`, the same twelve |
| `from interpose.secret import MASK, Secret, read_secret_dir` | `from secret import MASK, Secret, read_secret_dir` |
| `except ConfigError` around `read_secret_dir` | `except SecretError`, from `secret` |

**Pins.** Both by git URL, at release tags:

```toml
dependencies = [
    "settings @ git+https://github.com/andronics/settings@v1.0.0",
    "secret @ git+https://github.com/andronics/secret@v1.0.0",
]
```

- **Name `secret` with the same URL and tag that settings pins** (settings v1.0.0's own dependency is
  `secret @ git+https://github.com/andronics/secret@v1.0.0`). With settings pinned at v1.0.0, uv
  refuses to lock when the two resolve to different commits. Another spelling of the same commit (a branch, or no ref) locks today and
  breaks when the branch moves. When settings moves its pin, the consumer moves its own in the same
  change.
- **Never by name alone:** PyPI's `secret` and `settings` are unrelated projects.
- A consumer that still uses the pipeline or metrics keeps interpose too; the three install side by
  side.

**Move both together.** A secret setting's value from `interpose.settings` is interpose's `Secret`;
from `settings`, it is secret's. The two classes are unrelated: `isinstance` fails across them, two
of the same value compare unequal, and `except` interpose's `ConfigError` doesn't catch settings'.
So a consumer changes every import of both modules, tests included, in one change. One that uses
only `interpose.secret` can move it alone.

**When.** Both can be pinned today: secret v1.0.0 and settings v1.0.0, the tags above. A consumer
moves whenever it is ready, in one change, as above.

**What a consumer can notice**, all in section 4: `read_secret_dir` raises `SecretError` (row 19)
and keeps a CR in a value that has one (rows 21, 22); `ConfigError` gains `category = "invalid"`
(row 1); YAML errors end in `invalid YAML` instead of PyYAML's wording (row 6); bad input that crashed
is a `ConfigError` (rows 5, 8 to 11); an empty `<PREFIX>CONFIG` means the default path (row 4); a
section deeper than 100 is refused (row 10); a default that isn't a `str`, `int` or `bool` is a
`ValueError` when the settings are declared (row 3); and error text differs in the leak rows (7, 12,
13). Code that matches error text, or catches `ValueError` or `RecursionError` from `resolve()`,
should be checked.

### 3. When the old modules are removed

**Condition**, every part checkable:

1. settings has released 1.0.0: `gh release view v1.0.0 -R andronics/settings` succeeds. This was
   already met when the record was written (released 2026-12-04).
2. No consumer imports them: in a fresh clone of sluice and of mitm-proxy on their default branches,
   `git grep -nE 'interpose\.(settings|secret)' -- '*.py'` prints nothing, and the same holds for
   every other consumer the maintainers track.

So what still gates removal is part 2: each consumer moving its imports.

**Then** one PR, `feat!: remove interpose.settings and interpose.secret (design 0011)`, removes:

- the two modules and their tests;
- PyYAML from `dependencies` (only settings and its tests use it);
- their wiki content: API-Reference's two sections, the Secrets part of Security, their
  Troubleshooting entries, and their parts of Home, Introduction, Quick-Start, Testing-Guide and
  Architecture-Internals; the README's quick start and the project description name the pipeline and
  metrics only;
- TODO.md's settings entries, which live on in settings' records.

Its body says how each part of the condition was checked. It is breaking, so release-please, which
bumps the minor for a breaking change before 1.0, releases it as the next minor
([question 9](#open-questions)).

**What stays.** The pipeline and metrics are untouched by the removal: nothing in them imports the
two modules today. Until removal, nothing new in interpose may import them either. Anything here that
later needs settings or secrets takes the new module as a dependency, which is a new dependency and
needs its own record.

Records 0001, 0007, 0009 and 0010 stay as history; on removal, their index rows say "removed by
0011".

### 4. How they compare

interpose at `62f81a9` (v0.5.0; neither module has changed since) against settings at `e3c4636` and
secret at `9a2f4b6` (v1.0.0), with PyYAML 6.0.4. settings' v1.0.0 tag (`dd366f2`) has the same code and
tests as `e3c4636`: the release changed only the version, the changelog and the lock file. Every row was run on both sides on Python 3.13.15 and
3.14.7, with the same result on both unless the row says. Starting points were settings' records 0001
(with its change log) and 0002 and secret's 0001 and 0002; the code and tests were then diffed for
differences no record names. Row 26 is in no record: secret fixed it in a PR after its 0002.

**Errors and values, settings:**

| # | Input | interpose | settings | Security |
|---|---|---|---|---|
| 1 | `ConfigError.category` | no such attribute | `"invalid"` | |
| 2 | A secret setting's value | `interpose.secret.Secret` | `secret.Secret`, an unrelated class | |
| 3 | A default that isn't a `str`, `int` or `bool` | a float default is accepted and the setting acts as a str; `None` is a `ConfigError` at `resolve()` | `ValueError` at declaration | |
| 4 | `<PREFIX>CONFIG` set to the empty string | `ConfigError`: cannot read the working directory | the default path is read | |
| 5 | A NUL byte in `<PREFIX>CONFIG`, a `_FILE` variable, a section's `_FILE` or a `secret_file` leaf | `ValueError` escapes | `ConfigError` ending `not a usable path` | |
| 6 | A YAML syntax error | `ConfigError`: position and PyYAML's problem text | `ConfigError`: position and `invalid YAML` | |
| 7 | A YAML error whose problem text quotes the file | that text is in the `ConfigError` | position and `invalid YAML` | Leak: text from the file, which may be a secret, in the message ([question 1](#open-questions)) |
| 8 | A value PyYAML can't construct (an impossible date, a typed tag it can't apply, an int past Python's 4300-digit limit) | Python's own exception escapes (`ValueError`, `KeyError`, `AttributeError`); for some, its text holds the value | `ConfigError`: `cannot parse <file>: invalid YAML` | Leak: the value in an exception a `ConfigError` handler misses ([question 1](#open-questions)) |
| 9 | YAML nested past the parser's reach | `RecursionError` escapes | `ConfigError`: `nested too deeply` | |
| 10 | A section 150 mappings deep; 2000 deep | resolves; `RecursionError` escapes | `ConfigError`: `<key>: nested too deeply` for both | |
| 11 | An int setting from a variable with more than 4300 digits | `ValueError` escapes | `ConfigError`: `expected int` | |
| 12 | An error about a `secret_file` path that came from `${VAR}` (missing file, relative with no base, `~`) | names the expanded path | names the path as written (`${VAR}`) | Leak: expanded text in the message, against 0009's rule ([question 2](#open-questions)) |
| 13 | A list section's check error that shows the items a list field made from an expanded value | the items, unmasked | each item masked | Leak: expanded text in the message, against 0009's rule ([question 3](#open-questions)) |
| 14 | A str setting's check error that shows its expanded value | the text as written | the same | |
| 15 | A config file, `_FILE` or `secret_file` that isn't UTF-8 | `ConfigError: ... not UTF-8`; the suppressed `__context__` holds the `UnicodeDecodeError`, and with it the file's bytes | the same | Known limit, both: not printed in a traceback, but readable by code ([question 5](#open-questions)) |
| 16 | Any `ConfigError` raised from another exception | raised `from None`, but `__context__` still holds the original (PyYAML's text, a check's own reason, an OS error's file name) | the same | Known limit, both, as row 15 |
| 17 | A `_FILE` value with trailing blank lines and spaces; a `secret_file` with CRLF line breaks | all trailing whitespace removed; CRLF read as LF | the same | |
| 18 | An unknown key's warning | as 0009, with a did-you-mean | the same | |

**Errors and values, secret:**

| # | Input | interpose | secret | Security |
|---|---|---|---|---|
| 19 | The error `read_secret_dir` raises | interpose's `ConfigError`, no category | `SecretError`, `category = "invalid"`; the same text | |
| 20 | A file ending `\n` or `\r\n`, or `\n\n` | one line break removed | the same | |
| 21 | A CRLF inside a value | read as LF | kept | |
| 22 | A value ending in a lone `\r`, or in `\n\r` | the `\r` removed | kept | |
| 23 | A file that isn't UTF-8 | `ConfigError`; its `__context__` holds the file's bytes | `SecretError` with no context | Leak, not printed ([question 5](#open-questions)) |
| 24 | A NUL byte in the directory's path | `ValueError` escapes | `SecretError` | |
| 25 | A directory that can be listed but not searched, or a link into one | Python 3.13: `PermissionError` escapes; 3.14: an empty mapping, silently | `SecretError` on both | A secret silently missing on 3.14 ([question 6](#open-questions)) |
| 26 | Comparing two `Secret`s whose value has a character UTF-8 can't encode (a lone surrogate, as `os.environ` gives for undecodable bytes) | `UnicodeEncodeError`: the message has one character of the value and its position, and the exception holds the whole value | compares | Leak ([question 4](#open-questions)) |
| 27 | Dangling links, link loops, subdirectories, dot-entries; a missing directory | skipped; an empty mapping | the same | |
| 28 | `str()`, `repr()`, `format()`, `bool()`, `hash()` of a `Secret` | masked; as 0001 | the same | |

## Alternatives considered

- **Keep developing both copies.** Twice the work, and the drift this record exists to stop.
- **Remove the modules now.** Breaks sluice, mitm-proxy and every other consumer before they have
  moved their imports, though both new modules have a release to move to.
- **Make the old modules re-export the new ones.** Consumers would keep their imports and get one
  `Secret` class. But interpose would take two git-URL dependencies, so every consumer's pins would
  have to match interpose's; and a release that looks like a patch would change values and errors
  under consumers that didn't choose to move.
- **Freeze with no fixes at all.** The leaks in section 4 stay in a release consumers still run, some
  against interpose's own records.
- **Port every change the new modules made.** That is developing the module here, with the freeze in
  name only; consumers get those changes by moving.
- **Fix the leaks here differently.** Two fixes for one problem are the drift the freeze is for.

## Consequences

- **Consumers** move by section 2; both releases exist. Until they move they keep interpose v0.5.x
  and get any admitted fix as a patch.
- **This repository** keeps releasing the pipeline and metrics as before. A PR touching the frozen
  files must name its admitted case.
- **Amends 0001's scope:** settings and secrets are no longer interpose's to develop, and go when
  section 3's condition holds. 0001 isn't rewritten; its index row points here.
- **Amends 0010, section 3,** for a `secret_file` path that came from a variable, if question 2 is
  answered as recommended: errors name the path as written and not the expanded or resolved one.
  0010's index row points here.
- **Amends 0009's decision D** ("changing file error messages is a breaking release") for admitted
  fixes only, if question 7 is answered as recommended: they ship as patches.
- **Wiki,** on approval: README, Home, Introduction, Quick-Start and API-Reference say the two modules
  are frozen and link to the new repositories. With each admitted fix: Security and Troubleshooting.
  On removal: section 3's pages.
- **TODO.md's "Decided against"** gains: re-exporting from the new modules, and developing both copies.
- **Rollback.** Before removal there is nothing to undo but this record. The removal is undone by
  reverting its PR and releasing again.

## Open questions

Questions 1 to 6 are about section 4's security rows: whether the freeze admits a fix here. Each fix
would be ported from the new module, so the copies converge.

1. **YAML errors (rows 7 and 8).** interpose copies PyYAML's problem text into the error, and that text
   can quote the file; and a value PyYAML can't construct escapes as Python's own exception, whose text
   can hold the value, past an application's `except ConfigError`, into a printed traceback. Options:
   (a) port settings' handler as it is: position and `invalid YAML`, and every failure inside PyYAML a
   `ConfigError` (rows 6 and 9 change with it); (b) port only the text change (row 7), leaving row 8;
   (c) neither. **Recommend (a):** row 7 breaks 0001's rule that YAML errors give the line and column,
   never the text; it is one handler, identical to settings'; the cost is that every YAML error's text
   changes.
2. **A `secret_file` path from a variable (row 12).** interpose names the expanded path in errors.
   Options: (a) port settings' rule: name the path as written (`${TOKEN_FILE}`), and for such a path not
   the resolved one; (b) leave it. **Recommend (a):** 0009 says an error shows expanded text as written,
   because a variable may hold a secret. It amends 0010's message rule for these paths only.
3. **Check errors on list sections (row 13).** interpose masks an expanded value in a check's reason,
   but not the items a list field splits it into. Options: (a) port settings' masking of those items;
   (b) leave it, as the wiki already warns that a check echoing part of a value isn't caught.
   **Recommend (a):** the split is interpose's own doing, not the check's, and 0009's rule covers it.
4. **`Secret` equality (row 26).** Options: (a) port secret's one-line change, encoding with
   `surrogatepass` so no value fails to encode; (b) leave it. **Recommend (a):** the message prints one
   character of the secret and its position, the exception holds the rest, and a value read from the
   environment can hold such a character.
5. **File bytes on `__context__` (rows 15, 16 and 23).** Not printed by a traceback or by `logging`,
   but code that walks an error's context can read them. Options: (a) port secret's fix to
   `read_secret_dir` now (row 23), and settings' fix for rows 15 and 16 once settings makes one; (b) fix
   all of them here now; (c) none, documented as a known limit. **Recommend (a):** row 23 then matches
   secret; fixing rows 15 and 16 here first would make interpose differ from settings, which has the same
   limit, and the fix belongs there first.
6. **An unsearchable secrets directory (row 25).** On Python 3.14, interpose returns no secrets
   instead of failing. Options: (a) exclude it: not a disclosure, so outside the freeze; (b) port
   secret's handling of each entry. **Recommend (a):** a consumer that needs a secret already reports
   it missing; the port changes what `read_secret_dir` does for other entries too; a consumer that
   needs it moves to secret.
7. **How admitted fixes are released.** Several change error text, which 0009's decision D called
   breaking. Options: (a) a patch (`fix:`), the change named in the release notes; (b) a breaking
   release. **Recommend (a):** a fix that takes a secret out of a message must reach consumers on the
   line they run; code that matched the old text was matching a secret.
8. **A warning on import.** Options: (a) none: the README and wiki say the modules are frozen and
   where they went; (b) a `DeprecationWarning` when either module is imported. **Recommend (a):**
   projects generated from the Python template run their tests with warnings as errors, so a warning
   would fail every consumer's CI on a release meant to change nothing; section 3 tracks consumers by
   name instead.
9. **The removal's version.** Options: (a) the next minor, marked breaking, as release-please does for
   a breaking change before 1.0; (b) 1.0.0, for the pipeline and metrics that remain. **Recommend
   (a):** whether the pipeline and metrics are stable enough for 1.0 is its own decision, and needs its
   own record.
