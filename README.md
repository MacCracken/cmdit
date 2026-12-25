# cmdit

> Sovereign **CLI / argument-parsing** library in [Cyrius](https://github.com/MacCracken/cyrius)
> — getopt-long shaped, zero external code. The one place AGNOS tools register
> flags, parse argv, and print `--help`/`--version`, instead of hand-rolling it
> on top of the bare `args` primitive.

**Status:** v1.5.3 — public API frozen at 1.0.0; everything since is append-only on it
(1.1.0 `cmdit_help_flags`; 1.2.0 verb introspection + shell completions; 1.2.2 verb
command-line forwarding). 1.2.5–1.2.6 are toolchain refreshes; 1.3.0 makes `cmdit_new` ~6×
faster; 1.3.1 stops two silent misparses (positionals past 128, `--bool=0`); 1.3.2 is an
audit sweep with a completion-script security fix; 1.3.3 adds `cmdit_err_token` /
`cmdit_err_value` and error lines that name the offending text; 1.3.4 adds POSIX
`cmdit_stop_at_positional`; 1.3.5 adds help on a chosen stream and hidden verbs; 1.3.6 adds
four small modifiers (once-only, case-insensitive choices, a second long name, refusing a
flag-shaped value); 1.3.7 adds flag-table introspection and per-verb flags in completions;
1.4.0 is a refactor and speed sweep with no API or output change (a parse ~2× faster,
`--help` over 10×); 1.4.1 moves to cyrius 6.7.18; 1.4.2 reads a command line past 2 MiB whole
on 6.7.12+; 1.5.0 makes the bash and fish completion scripts complete file names whole;
1.5.1 gives a tool with no verbs a working completion script, adds
`cmdit_continue_on_error`, and stops C1 controls in error lines; 1.5.2 moves to cyrius 6.7.24;
1.5.3 is an audit: a verb's own `-h` no longer switches off a required global flag, cmdit
survives `alloc_reset()`, and the completion scripts were repaired at every cursor position
tried in real shells.
**1.2.4 is a security release** — the completion generator interpolated
the program name, which on the `cmdit_new(0)` path comes from `argv[0]`, raw into the
scripts it emits; it also closes three memory-safety/contract defects. No API change.
**Consumers on any earlier version that generate completions should update.**
**License:** GPL-3.0-only. Distributed as
`dist/cmdit.cyr` — consumers import it via `[deps.cmdit] modules = ["dist/cmdit.cyr"]`.

## Why

An ecosystem review (2026-06-25) found **~40 AGNOS binaries hand-roll** flag/help/
version parsing on the stdlib `args` primitive (`argc`/`argv`), and ~29 hand-write
their own `--help` walls that drift from the parse logic. A stdlib parser
(`lib/flags.cyr`) already existed and ~9 repos consumed it — but it lives in the
toolchain (can't grow `enum`/`repeat`/verb features without a cyrius release) and
the long tail never adopted it. **cmdit is `flags.cyr` productized as a standalone
distlib + extended**: the proven getopt-long core (byte-compatible types + error
codes) plus the three things every structured consumer copies by hand.

## What it does (0.1.0)

- **Typed flags** — `cmdit_bool` / `cmdit_int` / `cmdit_str`, short + long aliases.
- **getopt-long syntax** — `--name`, `--name=value`, `--name value`, `-x`, `-x value`,
  `--` terminator, lone `-` positional; positionals captured in argv order, with no
  count limit (1.3.1). A bool given `--flag=value` is an error (1.3.1), as in getopt_long.
- **The argv materialize bridge** — `cmdit_argv` turns `argc()/argv(i)` into one
  contiguous `cstr*` array (the boilerplate every structured consumer re-copied).
- **Auto `--help`/`-h` + `--version`/`-V`** — registered for free; `cmdit_parse`
  returns `CMDIT_HELP` / `CMDIT_VERSION` instead of `CMDIT_OK`. The whole argv is still
  scanned first, so an error anywhere wins (`--help --bogus` is `CMDIT_ERR_UNKNOWN`).
- **Generated help** — `cmdit_help` prints `Usage:` + the flag list from the table
  (kills hand-written-help drift); `cmdit_version` centralizes the version line.
- **Standard errors + exit codes** — `cmdit_print_error` + `CMDIT_EXIT_OK/RUN/USAGE`
  (the `0`/`1`/`2` AGNOS userland convention as named constants). The error line names
  what the user typed (`tool: unknown flag: --bogus`, `tool: --count: invalid integer value
  'abc'`), with control bytes in any argv-derived text shown as `?` (1.3.3).
- **Pure, testable core** — `cmdit_parse_argv(h, argc, argv)` never reads `/proc`
  or the environment, so tests drive synthetic argv. **Escape hatch**
  `cmdit_raw_argv` for non-getopt grammars (e.g. `dig`'s `@server`).

## Flag modifiers (0.2.0)

Five modifiers that subsume the patterns the ecosystem survey found hand-rolled
(all append-only on the byte-compatible core):

- **`cmdit_enum`** — choice flags: `cmdit_enum(h, 0, "color", "auto", "auto|always|never", help)`.
  Validated at parse (`CMDIT_ERR_BAD_ENUM` otherwise); `cmdit_get_enum` returns the
  0-based index for dispatch, `cmdit_get_str` the raw choice.
- **`cmdit_repeat`** — repeatable flags (`-H a -H b`): `cmdit_repeat_count` /
  `cmdit_repeat_get` read the accumulated list; `cmdit_get_str` is last-wins.
- **`cmdit_required`** — `cmdit_required(h, idx)` marker (any type incl. bool);
  absent → `CMDIT_ERR_REQUIRED_MISSING`. `cmdit_seen(h, idx)` queries presence.
- **`cmdit_range`** — `cmdit_range(h, idx, min, max)` inclusive int bounds, rejected
  (not clamped) → `CMDIT_ERR_OUT_OF_RANGE`.
- **`cmdit_env`** — `cmdit_env(h, idx, "MYTOOL_COLOR")` env fallback; CLI wins,
  bool = presence, bad values non-fatal. Presence counts an empty value as set, where
  no-color.org does not: a tool that follows `NO_COLOR` to the letter calls `getenv` itself.

The env + required checks run in **`cmdit_finalize`** (chained by `cmdit_parse`);
the pure `cmdit_parse_argv` core stays env-free. `cmdit_print_error` names the
offending flag and lists the valid enum set.

## Verb dispatch (0.3.0)

Subcommands by **identify-and-return** (switch on the id, like `cmdit_get_enum`):

```cyrius
var h = cmdit_new("tool");
cmdit_bool(h, 0, "verbose", "global flag (before OR after the verb)");
cmdit_verb(h, "add", "add a thing");          # id 0
cmdit_verb(h, "remove", "remove a thing");    # id 1
cmdit_verb_alias(h, 1, "rm");

var r = cmdit_dispatch(h);                     # one pass; globals bind before/after the verb
if (r == CMDIT_HELP)       { cmdit_help(h); return CMDIT_EXIT_OK; }      # global help + command list
if (r == CMDIT_VERSION)    { return cmdit_version(h, "1.0"); }           # "tool 1.0"
if (r == CMDIT_RESULT_ERR) { cmdit_print_error(h); return CMDIT_EXIT_USAGE; }   # unknown command + list
var v = cmdit_verb_matched(h);                # -1 if no verb token
if (v == 0) {
    var vh = cmdit_new("tool add");           # per-verb scope: its own flags
    var f_name = cmdit_str(vh, 110, "name", 0, "");
    var vr = cmdit_parse_verb(vh, h);         # re-parse the remainder slice (argv[0] = verb name)
    if (vr == CMDIT_HELP)       { cmdit_help(vh); return CMDIT_EXIT_OK; }
    if (vr == CMDIT_VERSION)    { return cmdit_version(vh, "1.0"); }
    if (vr == CMDIT_RESULT_ERR) { cmdit_print_error(vh); return CMDIT_EXIT_USAGE; }
    ...
}
```

Check `cmdit_parse_verb`'s result, and call it for a verb with no flags of its own too:
without it `tool add --help` runs the verb.

- **Globals before OR after the verb** resolve in one pass (the ark double-scan fix).
- **`--help`/`--version` defer** past the verb — `tool add --help` shows the
  subcommand's help, even when a global flag is `cmdit_required` (1.3.2); `tool --help`
  shows global help + the command list. `cmdit_help_short` / `cmdit_version_short` are per
  handle, so remap them on each verb handle too. When the verb's parse does not return help
  or version after all (`tool add -h` with a `-h` of the verb's own), `cmdit_parse_verb`
  reports the required flag missing (1.5.3). It checks the handle it is given, so a tool that
  parses the slice by hand, or nests, checks the rest with `cmdit_seen`.
- **`--` before the verb** ends *global* flags only: `tool -- add --verbose` does not apply
  `--verbose` as a global, and the verb scope parses it. After the verb, `--` reaches the
  verb scope as its own terminator.
- **`cmdit_verb_trailing_after(h, v, n)`** makes everything after the verb's first `n`
  positionals a verbatim payload (`exec <container> <cmd>...`). Only positionals count
  toward `n`, so verb flags and globals before them still parse (1.3.2), and a `--` right at
  the threshold is consumed, kubectl-style (1.3.2). The dispatcher does not know the verb's
  own flags, so the separate value of one (`exec -w /app c1 ls`) counts as a positional:
  write `--workdir=/app`, or put globals before it.
- **`cmdit_verb_hidden(h, id)`** keeps a verb dispatchable but out of help, the
  unknown-command list and completions (1.3.5); `cmdit_verb_is_hidden(h, i)` for listings
  built from the introspection accessors.
- **`cmdit_verb_flags(h, id, vh)`** attaches the verb's own handle (1.3.7). The completion
  scripts then offer that verb's flags once it is typed, and `cmdit_verb_flags_at(h,
  cmdit_verb_matched(h))` hands it back after dispatch. cmdit never parses with it.
- **`cmdit_stop_at_positional(h, 1)`** on the handle that dispatches makes the verb the first
  operand: globals apply only before it, and a global after it goes to the verb's scope
  (1.3.4). For a verb that forwards a command line, set it on the verb's handle as well.
- **One-pass caveats:** a global value flag right before the verb can take the verb as its
  value (`tool --config build install`), and a verb value flag whose separate value spells a
  global flag gives the global (`tool add --name --verbose`), even when the verb's flag has
  `cmdit_reject_flag_value`. Write `--config=build` / `--name=--verbose` to be unambiguous.
- **Nested sub-verbs** are re-entry: dispatch a child handle on `cmdit_verb_argv(h)`. The
  outer handle has applied its globals by then, so a payload boundary set on a nested verb
  does not keep them out: mark the outer verb with `n + 1`, which holds for all its
  sub-verbs, or use `cmdit_stop_at_positional` on the outer handle. The leaf's
  `cmdit_parse_verb(leaf, child)` sees only the child's required flags. If the outer handle
  has any, test `cmdit_seen(h, idx)` for each once the leaf's parse returns `CMDIT_OK`:
  `tool grp sub -h`, with a `-h` of sub's own, gets that far without them.
- **`cmdit_basename`** + `cmdit_raw_argv` give the argv[0] busybox multiplexer, caller-side.
- **`cmdit_require_positionals(h, min)`** gates minimum positional count.

See `programs/verbs.cyr` for a runnable demo.

## v1.0 completeness delta

The final surface a 23-repo re-survey of hand-rolled CLI code found still uncovered
(all append-only — `CMDIT_BOOL/INT/STR` = {0,1,2} and every prior offset/error code
are untouched; entry grew 104→112 B for the metavar):

- **`cmdit_help_short(h, ch)` / `cmdit_version_short(h, ch)`** — remap (any ASCII
  byte) or disable (`ch = 0`) the auto `-h` / `-V` short letters while keeping the
  `--help`/`--version` long forms. Frees `-h` for a consumer's own flag (the
  `df -h`/`ls -h` "human-readable" convention that hard-binding `-h`=help fights).
- **`cmdit_metavar(h, idx, name)`** — override a value flag's generated help
  placeholder (`--out <FILE>` instead of `<str>`); cosmetic, parsing-neutral. The
  generated help now also shows the registered default of string flags
  (`(default: …)`).
- **`cmdit_require_positionals_max(h, max)` / `cmdit_require_positionals_exact(h, n)`**
  — the upper-bound and both-bounds mirrors of `cmdit_require_positionals`; over the
  max yields `CMDIT_ERR_TOO_MANY_POSITIONAL` (`too many arguments`, exit 2).

## API reference (frozen surface)

The full public surface. **Frozen at v1.0** — names, signatures, and semantics are
stable; `CMDIT_*_SIZE` / `CMDIT_*_MAX` / `CMDIT_ATTR_*` are internal layout/cap
constants, not API (do not depend on their values).

- **Lifecycle:** `cmdit_new(prog)` → handle; `cmdit_argv(h)` (materialize bridge),
  `cmdit_parse(h)` / `cmdit_parse_argv(h, argc, argv)` (pure), `cmdit_finalize(h)`,
  `cmdit_dispatch(h)` / `cmdit_dispatch_argv(h, argc, argv)` (pure), `cmdit_parse_verb(vh,
  h)` (0.3.0: parse and finalize the matched verb's own handle). A handle is
  **single-parse**: build a fresh one per argv. A second parse on the same handle resets
  only the error fields (1.2.4); positionals, flag values, the matched verb and a verb
  handle's trailing-verbatim mark carry over. A 0 handle (`cmdit_new`'s OOM result) is safe
  everywhere and reports `CMDIT_ERR_NOMEM` (1.3.2). A handle does not outlive the heap it
  uses: build a new one after `alloc_reset()`, or after resetting an `alloc_push` scope it
  was made, registered or parsed in (1.5.3). A string from `cmdit_get_str` or `cmdit_repeat_get` is not a
  copy and can be on that heap too (an environment value is), so copy what must outlive a
  reset. cmdit keeps process-wide state for the parse and the output: call it from **one
  thread at a time**, even with separate handles.
- **Register:** `cmdit_bool` / `cmdit_int` / `cmdit_str` / `cmdit_enum` /
  `cmdit_repeat`; modifiers `cmdit_required` / `cmdit_range` / `cmdit_env` /
  `cmdit_metavar`, and (1.3.6) `cmdit_once` (a second occurrence is
  `CMDIT_ERR_REPEATED`), `cmdit_enum_nocase` (case-insensitive choices),
  `cmdit_long_alias(h, idx, name)` (a second long name) and `cmdit_reject_flag_value`
  (`--root --dry-run` is a missing value, not root = `--dry-run`); verbs `cmdit_verb` /
  `cmdit_verb_alias` / `cmdit_verb_trailing_after` (1.2.2) / `cmdit_verb_hidden` (1.3.5) /
  `cmdit_verb_flags` (1.3.7); auto-flag config `cmdit_help_short` / `cmdit_version_short`; `cmdit_stop_at_positional(h, on)` (1.3.4:
  POSIX — option recognition stops at the first positional, for tools whose operands are
  another command line: `sudo`-shaped, `xargs`, `env`, `nice`);
  `cmdit_continue_on_error(h, on)` (1.5.1: parse on past a bad token, for a tool that must
  act on what it understood. The result is still `CMDIT_RESULT_ERR`, and `cmdit_error` names
  the first error).
- **Read:** `cmdit_get_bool` / `cmdit_get_int` / `cmdit_get_str` / `cmdit_get_enum`,
  `cmdit_seen`, `cmdit_repeat_count` / `cmdit_repeat_get`, `cmdit_positional` /
  `cmdit_positional_count`, `cmdit_verb_matched` / `cmdit_verb_argc` /
  `cmdit_verb_argv`, `cmdit_raw_argv` / `cmdit_raw_argc`, `cmdit_basename`.
- **Introspect** (what was registered, by index): verbs (1.2.0) `cmdit_verb_count` /
  `cmdit_verb_name_at` / `_help_at` / `_canonical_at` / `cmdit_verb_is_alias` /
  `cmdit_verb_is_hidden` (1.3.5) / `cmdit_verb_flags_at` (1.3.7) / `cmdit_verb_trailing_at`
  (1.2.2); flags (1.3.7)
  `cmdit_flag_count` / `cmdit_flag_short_at` / `_long_at` / `_long_alias_at` / `_type_at` /
  `_help_at` / `_default_at` / `_choices_at` / `_metavar_at` / `cmdit_flag_is_required` /
  `cmdit_flag_is_repeat`, and `cmdit_flag_find_short(h, ch)` /
  `cmdit_flag_find_long(h, name, len)`, the parser's own `-x` / `--name` lookup (index or
  -1). For tools that render their own help, emit `--help=json`, or scan argv before cmdit
  parses it.
- **Validate / errors:** `cmdit_require_positionals` / `_max` / `_exact`,
  `cmdit_error` (last `CmditErr`, `CMDIT_ERR_NONE` 0 … `CMDIT_ERR_REPEATED` 14),
  `cmdit_err_flag` (offending flag index), `cmdit_err_token` (the argv token behind the
  error, as typed) and `cmdit_err_value` (the value a BAD_INT / BAD_ENUM / OUT_OF_RANGE /
  UNEXPECTED_VALUE rejected) — both 1.3.3, interior pointers into argv or 0.
- **Output:** `cmdit_help` (Usage + flag list) / `cmdit_help_flags` (table-only rows,
  for tools framing their own help) / `cmdit_verbs_help`, `cmdit_version`, `cmdit_print_error`.
  The three help renderers write stderr; `cmdit_help_fd` / `cmdit_help_flags_fd` /
  `cmdit_verbs_help_fd(h, fd)` take the stream (1.3.5) — pass 1 for GNU-style `--help` on
  stdout. `cmdit_completions(h, shell)` writes a bash, zsh or fish completion script to
  stdout (1.2.0; per-verb flags 1.3.7; file names kept whole in bash and fish 1.5.0). A tool
  with no verbs gets a flags-and-files script, with an enum's choices after its flag (1.5.1).
  For zsh, save it on `fpath` as `_tool`, or `eval` it after `compinit` (1.5.3); a tool named like one of zsh's
  own functions (`tags`, `files`) needs another file name, such as `_tags_tool`.
- **Result codes:** `CMDIT_OK` / `CMDIT_HELP` / `CMDIT_VERSION` / `CMDIT_RESULT_ERR`.
  **Exit codes:** `CMDIT_EXIT_OK` (0) / `CMDIT_EXIT_RUN` (1) / `CMDIT_EXIT_USAGE` (2).
  Note the two namespaces collide by value on purpose (`CMDIT_OK` = `CMDIT_EXIT_OK`
  = 0; `CMDIT_HELP` = `CMDIT_EXIT_USAGE` = 2) — they are distinct concepts (parse
  result vs process exit); never substitute one for the other.

## Usage

```cyrius
fn main(): i64 {
    var h    = cmdit_new("mytool");                              # auto --help/-h, --version/-V
    var f_o  = cmdit_str (h, 111, "output", 0, "output file");   # -o / --output
    var f_n  = cmdit_int (h, 110, "count", 1, "repeat count");   # -n / --count
    var r = cmdit_parse(h);
    if (r == CMDIT_HELP)       { cmdit_help(h);                  return CMDIT_EXIT_OK; }
    if (r == CMDIT_VERSION)    { return cmdit_version(h, "1.0"); }   # "mytool 1.0"
    if (r == CMDIT_RESULT_ERR) { cmdit_print_error(h); cmdit_help(h); return CMDIT_EXIT_USAGE; }
    var out = cmdit_get_str(h, f_o);
    var n   = cmdit_get_int(h, f_n);
    var i = 0;
    while (i < cmdit_positional_count(h)) { ...cmdit_positional(h, i)...; i = i + 1; }
    return CMDIT_EXIT_OK;
}
fn _entry(): i64 { var r = main(); sys_exit(r); return 0; }
_entry();
```

Consuming repos add to `cyrius.cyml`:

```cyml
[deps.cmdit]
git = "https://github.com/MacCracken/cmdit"
tag = "1.5.3"
modules = ["dist/cmdit.cyr"]
```

List stdlib `"args"` (the command line) and `"io"` (`getenv`) in the consumer's `[deps] stdlib`,
so that its `lib/` and `cyrius.lock` cover them. The bundle includes both itself, and without
the entries the build takes the toolchain's copies. A caller that drives `cmdit_parse_argv`
directly invokes neither.

## Roadmap

- **0.1.0** — the extraction: getopt-long core + materialize bridge + auto help/
  version + exit constants + raw-argv escape.
- **0.2.0** — `cmdit_enum` (choice flags + index), `cmdit_repeat`, `cmdit_required`,
  `cmdit_range`, `cmdit_env`, `cmdit_finalize` + flag-named errors.
- **0.3.0** — verb / subcommand dispatch (`cmdit_verb` / `cmdit_verb_alias` /
  `cmdit_dispatch`), before-or-after-verb globals, per-verb scopes + nested
  re-entry, `cmdit_require_positionals`, `cmdit_basename` multiplexer.
- **1.0.0** — the completeness delta (`cmdit_help_short`/`_version_short`,
  `cmdit_metavar` + shown defaults, `cmdit_require_positionals_max`/`_exact`) plus
  the freeze: API frozen, **230/230 tests**, [benchmarks](docs/benchmarks.md), and a
  [security audit](docs/audit/2026-06-25-audit.md) pass.
- **1.1.0** — `cmdit_help_flags`, the table-only flag renderer for tools that frame
  their own help around a generated flag list.
- **1.2.0** — verb introspection (`cmdit_verb_count` / `_name_at` / `_help_at` /
  `_is_alias` / `_canonical_at`) + `cmdit_completions` for bash/zsh/fish.
- **1.2.1** — completion-generator fixes: the verb-position guard, and
  whitelist-filtered names (`compgen -W` re-expands, so escaping alone cannot hold).
- **1.2.2** — verb command-line forwarding: `--` is forwarded past the dispatcher, and
  `cmdit_verb_trailing_after` takes a verbatim trailing argument list.
- **1.2.3** — maintenance: toolchain pin 6.5.35 + vendored stdlib refresh, no source change.
- **1.2.4** — **security + P-1 audit**: the completion generator no longer interpolates the
  program name raw (an `argv[0]`-derived name could inject shell into the emitted script);
  plus the flag-modifier and repeat-accessor bounds guards, the `err_entry` reset, and
  alloc-failure/input validation. **345/345 tests**, every fix mutation-proven.
- **1.2.5** — maintenance: toolchain pin 6.6.2, no source change.
- **1.2.6** — maintenance: toolchain pin 6.6.20 + full vendored stdlib refresh; `dist/`
  now carries a compile-verified `# Requires` block and a 4-leaf `cmdit.deps` sidecar.
- **1.3.0** — toolchain pin 6.7.9; `cmdit_new` **~6× faster** (1.97 µs, was ~11.5) by zeroing
  the entry table a word at a time; `cmdit_argv` linear on Linux (20,000 args: 2.6 s → 11 ms);
  **357/357 tests**; a real fuzz harness over both parse cores (the old one
  was a stub); benchmarks re-captured with a 1.0.0 → 1.3.0 bisect. No API change.
- **1.3.1** — stdlib parity: positionals and repeat lists **grow** instead of silently dropping
  past 128 / 64, and a bool given `=value` is `CMDIT_ERR_UNEXPECTED_VALUE` (11) instead of
  turning the flag on. A refused growth is `CMDIT_ERR_NOMEM` (12). **400/400 tests**, every
  change mutation-proven.
- **1.3.2** — **audit sweep + security**: a program name starting with `-` (attacker-chosen
  `argv[0]`) was read as options by `complete` in the generated completion script; a command
  line too long or impossible to read whole parsed as a silent prefix, now
  `CMDIT_ERR_ARGV` (13). Plus slot-count wrap guards, 0-handle safety on every entry point,
  immutable layout constants, the zsh/fish name whitelist, five verb-dispatch contract fixes,
  and a ~3× faster verb-tool construction. **503/503 tests**, 33/33 repairs mutation-proven;
  [audit report](docs/audit/2026-10-14-audit.md).
- **1.3.3** — `cmdit_err_token` / `cmdit_err_value`: the argv token and the rejected value
  behind the last error (seven tools re-scanned argv for these). `cmdit_print_error` now
  prints them, with argv-derived text escaped. **562/562 tests**, 18/18 mutation-proven.
- **1.3.4** — `cmdit_stop_at_positional(h, on)`: POSIX stop at the first positional (a lone
  `-` included); a `--` after it stays data, unlike the per-verb trailing mark. Unblocks
  shakti and kriya's `xargs`/`env`. **596/596 tests**, 7/7 mutation-proven.
- **1.3.5** — `cmdit_help_fd` / `cmdit_help_flags_fd` / `cmdit_verbs_help_fd(h, fd)` (help on
  stdout, as 14 of 18 surveyed tools print it) and `cmdit_verb_hidden` /
  `cmdit_verb_is_hidden` (dispatchable, unadvertised verbs). **629/629 tests**, 12/12
  mutation-proven.
- **1.3.6** — `cmdit_once`, `cmdit_enum_nocase`, `cmdit_long_alias`, `cmdit_reject_flag_value`
  (cyim, phylax, ark, hapi) and `CMDIT_ERR_REPEATED` (14). **694/694 tests**, 16/16
  mutation-proven.
- **1.3.7** — flag-table introspection, `cmdit_flag_*_at` plus `cmdit_flag_find_short` /
  `_find_long` (kriya), and `cmdit_verb_flags`, which puts each verb's own flags in all three
  completion scripts (ark). Fixes fish quoting of a help text containing a backslash.
  **786/786 tests**, 38/39 seeded reverts caught (the survivor is unobservable).
- **1.4.0** — refactor and optimization sweep; no API or output change. Named field
  offsets, one token-to-flag path for both parse cores, flag and verb tables that grow on
  demand, one write(2) per rendered help, error line or completion script, and faster
  long-name lookup. **887/887 tests**, 27/31 seeded reverts caught (the 4 survivors are
  unobservable).
- **1.4.1** — maintenance: toolchain pin 6.7.18 + full vendored stdlib refresh, no source
  change; output byte-identical.
- **1.4.2** — a command line past 2 MiB is read whole on cyrius 6.7.12+ (its `args_init` now
  reads to EOF); only an exact 2 MiB read, which an older stdlib may have cut, is still
  `CMDIT_ERR_ARGV`. **892/892 tests**, 6/6 seeded mutants caught.
- **1.5.0** — the completion scripts complete file names: bash no longer splits a name at its
  spaces or globs it (and quotes what it inserts, bash 4+), and fish completes files after the
  verb. The suite now runs the generated bash script. Reported by sit. **904/904 tests**, 9/9
  seeded mutants caught.
- **1.5.1** — three consumer reports. A tool with no verbs gets a completion script that
  works: the first argument completes files in all three shells, zsh and fish complete its
  flags, and an enum offers its choices (owl). `cmdit_continue_on_error` keeps parsing past a
  bad token, and the first error is the one reported (commandress). Error lines show C1
  controls as `?` and keep real UTF-8 (commandress). **1086/1086 tests**, 82/85 seeded
  mutants caught; run in real bash, zsh and fish.
- **1.5.2** — maintenance: toolchain pin 6.7.24 + full vendored stdlib refresh, no source
  change; output byte-identical. Built on 6.7.24, a tool needs no `/proc` to read its arguments
  or environment, and runs in 29–56% fewer instructions.
- **1.5.3** — a P(-1) audit and its repairs, no API change. A `cmdit_required` global was
  skipped when a verb was given a `--help` that was not help; a program that reset its heap
  crashed or lost its arguments on the next parse; and fourteen defects in the bash, zsh and fish
  scripts (a `--root=/x` before the verb, `eval` in zsh, `--`, TAB inside a word). A mixed
  parse runs in 38% fewer instructions. **1343/1343 tests**, 605/637 seeded changes caught;
  [audit report](docs/audit/2026-12-24-audit.md).
- **1.5.x** — the intake for what comes next: see the [roadmap](docs/development/roadmap.md).

Consumers: **kii**, **anuenue**, **ifran**, **stiva**, **dig**, **commandress**, **sit**, **owl**,
**bannermanor**, **chakshu**, **hapi**, **hoosh**, **vansh** — all on `[deps.cmdit]`.

## Build

```sh
cyrius build programs/smoke.cyr build/cmdit-smoke   # compile-link smoke / demo
cyrius distlib                                       # produce dist/cmdit.cyr
cyrius test                                          # run tests/*.tcyr
cyrius fuzz                                          # both parse cores against their invariants
cyrius build tests/cmdit.bcyr build/cmdit-bench && ./build/cmdit-bench    # the benchmarks
```
