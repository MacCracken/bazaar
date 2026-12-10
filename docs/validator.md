# The Validator

`scripts/validate_recipes.cyr` is a Cyrius program that walks `recipes/` and checks each `.cyml` file against the recipe schema. It's the primary gate on every PR.

## Quick reference

```sh
# Build
cyrius build scripts/validate_recipes.cyr build/bazaar-validate

# Run on the full corpus
./build/bazaar-validate

# Run on a specific subdirectory (tests + fixtures use this)
./build/bazaar-validate recipes/editors
./build/bazaar-validate tests/fixtures/ok/recipes

# Test suite
tests/run.sh

# Benchmark with regression check
benches/run.sh --check
```

## What it checks

| Check | Severity | Notes |
|---|---|---|
| File parses as TOML/CYML | error | Empty files fail here. |
| Required keys present | error | `name`, `version`, `description`, `license`, `groups`, `url`, `sha256`, `runtime`, `make`, `install`. |
| Filename stem matches `[package].name` (or `pkgbase` if set) | error | Catches typos and copy-paste mistakes. |
| `[package].name` / `pkgbase` is ASCII-only | error | Blocks homoglyph attacks — see [`audit/2026-04-16.md`](audit/2026-04-16.md) F3. |
| `[source].url` uses `https://` scheme | error | No HTTP, FTP, file://, git+ssh:// — see audit F4. |
| `sha256` is 64-char hex | error | Must be a real digest. |
| `sha256` is empty | warning | Grace period during drafting. Reviewer requires real digest before merge. |
| Version appears in source URL | warning | Helps catch mismatched version bumps. |
| `version` has no shell metacharacters | warning | Guards against command injection if interpolated into `[build]` — see audit F5. |
| Every `[depends]` entry resolves against `zugot ∪ bazaar` | error | Cross-check runs against the hashmap populated at startup from `zugot_names()` (imported via `[deps.zugot]`) plus names collected from bazaar's own recipes. See [ADR-006](adr/006-zugot-as-cyrius-dep.md). |

Exit code: `0` clean, `1` any errors, `2` I/O or usage error.

## Architecture

One source file, two kinds of deps in `cyrius.cyml`:

```toml
[deps]
stdlib = ["string", "fmt", "alloc", "args", "vec", "str", "io", "syscalls", "fs", "bayan", "hashmap", "result", "fnptr", "tagged"]

[deps.zugot]
git    = "https://github.com/MacCracken/zugot.git"
tag    = "1.0.5"
modules = ["dist/zugot.cyr"]
```

`hashmap` powers O(1) dep lookups. `args` provides `argc()`/`argv()` for the optional recipe-root argument. `zugot` provides a generated `zugot_names(out)` function used to seed the universe of valid package names (see [ADR-006](adr/006-zugot-as-cyrius-dep.md)).

The program flow:

1. `alloc_init()` + stdlib `args_init()`; an optional first positional arg (via `argv(1)`, guarded on `argc()`) overrides the default `recipes/` root
2. Build the package-name universe: seed from `zugot_names()`, then first-pass scan over `recipes/` collecting every bazaar `[package].name`
3. `collect_cyml(root, …)` — a validator-local recursive walk over `getdents64`, using the `d_type` field to descend (stdlib `find_files`/`is_dir` silently skips whole directories — see Known rough edges)
4. Second pass: for each file, `toml_parse_file()` → check required keys → filename match → sha256 format → https URL → shell-metachar version → cross-check every `[depends]` entry against the universe
5. Print summary, exit with error count

### A limitation: flat-pair mode

toml parsing now comes from **bayan** (`lib/bayan.cyr`) — at the 6.2.x pin the cyrius stdlib dropped its own `toml` module and folded it into bayan, which re-exports the legacy `toml_*` names via compat aliases. Unlike the old stdlib parser, bayan parses `[section]` headers, so the validator re-flattens every section's pairs into one namespace (`flatten_pairs()`) and treats the recipe as a flat key/value map. Consequences:

- ✅ Can verify required keys exist anywhere in the file
- ❌ Can't enforce that `sha256` is inside `[source]` specifically

When nous' fuller `cyml_parse` lands in stdlib, the validator should switch to it (see [ADR-002](adr/002-cyrius-native-validator.md)).

## Extending the validator

Additional checks go in `validate_file()`. Pattern:

```cyr
var my_field = bayan_toml_get_by_cstr(pairs, "my_field");
if (my_field > 0 && is_bad(my_field) == 1) {
    report_error(path, "my_field is malformed");
}
```

Helpers already defined:

- `report_error(path, msg_cstr)` — prints `<path>: error: <msg>` and bumps `g_errors`
- `report_warn(path, msg_cstr)` — same for warnings
- `require_key(pairs, key_cstr, path)` — emits an error if the key is missing

Then add a fixture under `tests/fixtures/` that triggers the new check, and a row in `tests/run.sh`:

```sh
run_case  my_new_check  1  1  0    # exit=1, 1 error, 0 warnings
```

Rebuild and run `tests/run.sh` to confirm.

## Performance

Validator is ~3.5ms median on 90 recipes on commodity Linux — ~12× faster than the Python prototype it replaced. (The original pre-cross-check validator was ~2.3ms; adding the zugot cross-check with a 592-name universe added ~1.2ms.) The bottleneck is filesystem (`getdents64` + `openat` + `read` per recipe). See `benches/bench-history.csv` for the tracked history.

`benches/run.sh --check` fails CI if the median exceeds 2× the best historical median. That's the regression gate.

## CI integration

Configured in `.github/workflows/validate-recipes.yml`:

1. Install Cyrius toolchain (`curl https://…/install.sh | sh`)
2. `cyrius deps` — resolve stdlib + `[deps.zugot]` into `lib/` (pins to zugot tag from `cyrius.cyml`)
3. `cyrius build scripts/validate_recipes.cyr build/bazaar-validate`
4. `./build/bazaar-validate` — validate live recipes including the zugot ∪ bazaar cross-check
5. `sh tests/run.sh` — 13 fixture tests
6. `sh benches/run.sh --check` — regression check
7. Advisory GPG signature check on PR commits

The workflow exposes a `workflow_call:` trigger so `release.yml` can gate tagged releases on it. Scripts are POSIX `sh`, not bash — see [ADR-004](adr/004-posix-sh-for-ci-scripts.md). Third-party actions are SHA-pinned — see [audit/2026-04-16.md](audit/2026-04-16.md) F1.

## Known rough edges

- **stdlib `argv(n)` returns a non-null pointer past the last arg when `n == argc()`** (not `0`). The optional-root handling guards on `argc() > 1` before reading `argv(1)`; testing the pointer alone treats the no-arg case as an empty-string root (silently validates nothing). The older `args_init` stack-dangle bug that forced a hand-rolled `/proc/self/cmdline` reader was fixed in 6.0.3 — that workaround has been removed in favor of stdlib `args_init`/`argv`.
- **stdlib `is_dir()` 32-byte `getdents64` buffer (worked around)** — `is_dir()` reports "not a directory" when a dir's first entry (in filesystem hash order, *not* `.`/`..` first on ext4/btrfs) has a name ≥ 13 chars, because `getdents64` returns `-EINVAL` when the buffer can't hold the first record. This made stdlib `find_files`/`dir_walk` silently skip whole subtrees (`recipes/ai`, `recipes/networking`, `recipes/games`, `recipes/desktops/hyprland` — 26 recipes invisible to the validator *and* CI). The validator now uses its own `collect_cyml()` walk driven by `getdents64` `d_type`, with a large-buffer `dir_ok()` fallback for `DT_UNKNOWN`. Remove when stdlib `is_dir` is fixed upstream (report filed against cyrius).
- **bayan's `toml` parser keeps sections separate; the validator re-flattens them** (`flatten_pairs()`) into one namespace — it can check required keys exist but not enforce section membership. Switch to nous' `cyml_parse` when it lands in stdlib.
- **Filename/name mismatch error doesn't suggest `pkgbase`** — just says the stems don't match. If a contributor hits this legitimately (parallel version), they have to find [ADR-003](adr/003-pkgbase-for-filename-divergence.md) themselves.
- **Empty `sha256` is a warning, not an error** — intentional drafting grace period. A `--strict` mode that errors on this, toggled on for merge-targeting PRs, is tracked in [audit F7](audit/2026-04-16.md).
- **Typosquat detection is manual** — Levenshtein-1 checks live with reviewers for now. Tracked in [audit F6](audit/2026-04-16.md).
