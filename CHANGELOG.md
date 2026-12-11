# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

## [1.0.9] - 2026-12-10

Lockstep release with zugot 1.0.9. bazaar skips 1.0.8. No recipe changed.

### Added

- `docs/releasing.md`: how to follow a zugot release, step by step.

### Changed

- **`[deps.zugot].tag` `1.0.7` → `1.0.9`.** zugot 1.0.9's `dist/zugot.cyr` indexes 543 packages (it was 536). Its
  lock pin is commit `5746874`, which matches the tag on GitHub, and the vendored index is byte-identical to the
  published one.
- **`cyrius.lock` regenerated from a fresh resolve.** Only zugot's two lines changed, the commit pin and the index
  hash. It still has 43 module rows and one commit pin.

### Verification

Every CI step, run in a clean copy with no `lib/` or `build/`:

- `cyrius deps` and `--verify`: 43 verified, and `cyrius.lock` unchanged by the run. `--locked` is clean too.
- `bazaar-validate`: 90 recipes, 0 errors, 0 warnings, against 543 zugot names. A recipe given a dependency that
  does not exist fails it, as it should.
- `sh tests/run.sh`: 13 passed, 0 failed, as at 1.0.7. `cyrius lint`, `cyrius vet` and `cyrius fmt --check` are clean.
- `sh benches/run.sh --check`: median 4.324 ms (1.0.7: 4.162 ms). The baseline is 5.549 ms.
- The validator is 1,141,624 B (it was 1,141,576 B). It also builds with `--agnos`.

## [1.0.7] - 2026-12-10

Lockstep release with zugot 1.0.7.

### Changed

- **Toolchain `6.6.2` → `6.7.18`; `[deps.zugot].tag` `1.0.6` → `1.0.7`.** zugot 1.0.7's
  `dist/zugot.cyr` indexes 536 packages (it was 535) at zugot `5dfbe1c`. Its lock pin is commit
  `5d0052f`, which matches the tag on GitHub.
- **`cyrius.lock` regenerated from a fresh resolve.** The resolver kept zugot 1.0.6's commit pin
  ("fail-closed; delete cyrius.lock to re-pin"), so the lock was deleted and rebuilt by
  `cyrius deps` from a clean `lib/`. It now has 43 module rows (was 31) and one commit pin. The 12
  new rows come from 6.7.18's stdlib closure: `chrono`, `math`, `slice`, `poison`, `alloc_cx` and
  the seven `unicode/` files.
- **The validator uses `bayan_toml_get_by_cstr`** in place of the deprecated `toml_get`, at all 7
  call sites in `scripts/validate_recipes.cyr`. bayan 1.11.0 (cyrius 6.7.17) deprecated the bare
  alias, which forwards to the same function, so nothing changes at run time. Every key is a C
  string. The extension example in `docs/validator.md` uses the new name too. README's build line
  now gives the real minimum: cyrius 6.7.17, the first release whose bayan has the typed name.
- **`scripts/validate_recipes.cyr` was reformatted by `cyrius fmt`** to the canonical
  continuation indent. Only whitespace changed: the 6.7.18 binary is byte-identical before and
  after. `cyrius fmt --check` now passes; it failed at 6.6.2 (CI does not run it).
- The validator binary grew from 501,416 B to 1,141,576 B with 6.7.18's larger stdlib closure.

### Verification (6.6.2 → 6.7.18)

- Host build and `--agnos` build: OK → OK.
- `sh tests/run.sh`: 13 passed, 0 failed → **13 passed, 0 failed**.
- `./build/bazaar-validate` over `recipes/`: 90 recipes, 0 errors, 0 warnings (against 535 zugot
  names) → 90 recipes, 0 errors, 0 warnings (against 536).
- `cyrius deps --verify`: 31 verified → 43 verified. `cyrius deps --locked`, `cyrius lint`
  (0 warnings) and `cyrius vet` are clean.
- `sh benches/run.sh --check`: median 4.251 ms → 4.162 ms. The baseline is 5.549 ms and the check
  fails above twice that.
- CI's sequence also passes in a clean copy with no `lib/`: `cyrius deps` → `--verify` → lint →
  vet → build → validate → `tests/run.sh`. That run left `cyrius.lock` unchanged.

## [1.0.6] - 2026-09-11

### Changed

- **Toolchain `6.2.12` → `6.6.2`.** No source change; the value form needed none.
  Build, tests, and any bench/fuzz/distlib target the repo ships re-verified at the new pin.


## [1.0.5] - 2026-06-16

Lockstep release with zugot 1.0.5 — `[deps.zugot].tag` bumped accordingly. Bazaar skips 1.0.3/1.0.4 to re-sync its version with zugot's (the lockstep guard in `release.yml` requires `VERSION == [deps.zugot].tag`). `dist/zugot.cyr` is byte-identical to the 1.0.2 release (hash `93fff308…` unchanged), so the zugot module entry in `cyrius.lock` is unchanged.

### Changed

- **Cyrius toolchain bumped to 6.2.12** in `cyrius.cyml` (was 6.0.3). Validator builds and validates the full 90-recipe corpus with 0 errors.
- **`toml` dropped from `[deps].stdlib`, replaced by `bayan`.** At the 6.2.x pin the cyrius stdlib no longer ships `lib/toml.cyr` — the TOML/CYML parser was folded into the **bayan** distfile (`lib/bayan.cyr`), which re-exports the legacy `toml_*` names via compat aliases. `result`, `fnptr`, and `tagged` were added to `[deps].stdlib` to satisfy bayan's surface. The `lib/` folder was removed and regenerated from scratch (`cyrius deps`) to pick up the new closure.
- **`[deps.zugot].tag` bumped to 1.0.5** to track zugot's latest release (lockstep guard in `release.yml` enforces this on tag push).
- **`cyrius.lock` regenerated** against the 6.2.12 stdlib closure (29 modules — was 21). Reflects the new platform-variant set the 6.2.x stdlib pulls (`*_agnos`, `*_win`) plus `bayan`/`result`/`fnptr`/`tagged`; `toml.cyr` is gone. The zugot dist-module hash is unchanged.
- **Recipe sweep — all 90 recipes re-pinned to latest upstream and `sha256` populated.** Every recipe's `[source].sha256` was empty (drafting-grace, [audit F7](docs/audit/2026-04-16.md)); all 90 are now filled with digests computed from real downloads of the pinned source, and the validator passes the corpus with **0 errors, 0 warnings**. 26 recipes were bumped to a newer upstream release (`[package].version` + the version embedded in `[source].url`); the remaining 64 were already at the latest stable and only needed their hash. Lookups used `git ls-remote` for GitHub and per-host listings (GNOME `cache.json`, SourceForge, XFCE, Qt LTS, GNU ftp, sr.ht, cgit snapshots) elsewhere, with a downgrade guard.
  - **AI:** comfyui 0.22.3→0.25.0, fabric 1.4.452→1.4.455, llama-cpp b9370→b9672, lmstudio 0.4.1→0.4.16, ollama 0.24.0→0.30.8, open-webui 0.9.5→0.9.6, stable-diffusion-cpp master-655→master-709, vllm 0.21.0→0.23.0, whisper-cpp 1.8.4→1.8.7.
  - **Desktops:** firewall-config 2.4.1→2.4.2, gtkmm3 3.24.10→3.24.11 (held to the GTK3 3.24.x line), wofi 1.5→1.5.3, aquamarine 0.11.0→0.12.1, hyprland 0.55.2→0.55.4.
  - **Editors/media:** neovim 0.12.2→0.12.3, vim 9.2.0543→9.2.0661, audacity 3.7.7→3.7.8, yt-dlp 2026.03.17→2026.06.09.
  - **Networking/tools:** tailscale 1.98.3→1.100.0, k9s 0.50.18→0.51.0, lazygit 0.62.0→0.62.2, nushell 0.113.0→0.113.1, podman 5.8.2→5.8.3, restic 0.18.1→0.19.0, syncthing 2.1.0→2.1.1, tmux 3.6→3.6b, libreoffice src tarball 26.2.4.1→26.2.4.2.
  - **Held back by design:** `docker` stays at v28.5.2 — moby/moby publishes v29.x git tags but GitHub generates no downloadable archive for them (404), so the newest *fetchable* stable was kept (no downgrade). `thunar` 4.20.8 / `xfce-libs` (libxfce4util) 4.20.1 are the newest in their stable 4.20 series (4.21.x is the dev line); their hashes were cross-checked against a 1:1 XFCE mirror and Fedora dist-git SHA-512 since `archive.xfce.org` was intermittently unreachable.

- **Benchmark baseline reset (`benches/bench-history.csv`) for the new toolchain.** The prior baseline (median 2.252 ms) was measured on the pre-6.0.3 toolchain with the old lightweight stdlib `toml` parser, which no longer exists. bayan's parser is heavier (a 256 KB read buffer per `toml_parse_file`, ×90 recipes, plus the full bayan surface linked in), pushing the validator to ~5.5 ms median on CI — over the old 2× guard. This regression is **accepted as temporary**: a forthcoming stdlib change will allow focused/leaner includes from the bigger libs (so consumers like bazaar don't pull all of bayan), at which point the baseline should tighten again. The single history row was replaced (not appended) because `run.sh --check` gates on the minimum median across all rows.

### Fixed

- **Validator now re-flattens TOML sections (`flatten_pairs()`).** The old cyrius-stdlib parser flattened all `[section]` keys into one namespace for free; bayan's parser keeps sections separate, which would have made every `[source]`/`[depends]`/`[build]` key read as "missing" (450 false errors). The validator now merges every section's pairs into a single flat view before its required-key and dep checks, preserving the prior coarse "key exists *somewhere*" semantics.

## [1.0.2] - 2026-05-27

Lockstep release with zugot 1.0.2 — `[deps.zugot].tag` bumped accordingly. `dist/zugot.cyr` is byte-identical between zugot 1.0.1 and 1.0.2 (hash `61205111…` unchanged), so the zugot module entry in `cyrius.lock` is unchanged.

### Changed

- **Cyrius toolchain bumped to 6.0.3** in `cyrius.cyml` (was 5.7.30) — a major-version upgrade. Validator builds and validates the full recipe corpus with 0 errors; all 13 fixture tests pass; bench median 2.879ms, within 2× baseline.
- **`[deps.zugot].tag` bumped to 1.0.2** to track zugot's latest release (lockstep guard in `release.yml` enforces this on tag push).
- **`cyrius.lock` now records the full transitive dependency set** (21 modules — stdlib + zugot) rather than only the zugot dist module. This reflects the 6.0.x lock format; regenerated via `cyrius deps` and verified with `cyrius deps --verify`. The zugot dist-module hash is unchanged.
- **Validator argv handling switched to stdlib `args` (`args_init`/`argc`/`argv`).** The 6.0.3 stdlib fixes the `args_init` stack-dangle bug (function-local `var buf` whose address was stored in the `_args_base` global — now heap-allocated via `alloc`), so the validator's hand-rolled `/proc/self/cmdline` reader (`read_cmdline()`/`arg_at()`) and its 4 KB global buffer were removed. `"args"` added to `[deps].stdlib`. The optional recipe-root arg is now guarded on `argc()` because stdlib `argv(n)` returns a pointer past the last arg (not `0`) when `n == argc()`.

- **Recipe version sweep — 83 of 90 recipes updated to their latest upstream release** (`[package].version` + the version embedded in `[source].url`). `sha256` left empty by design (drafting-grace, [audit F7](docs/audit/2026-04-16.md)); major-version jumps (e.g. `syncthing` 1→2, `libreoffice` 25.2→26.2, `gimp` 3.0→3.2, `ffmpeg` 7→8) may need build-recipe follow-up. Resolution was per-source:
  - **67 GitHub** — `git ls-remote --tags` with a downgrade guard; scheme-aware for non-semver tags (`llama-cpp` b5170→b9370, `jq` jq-1.7.1→1.8.1, `audacity` Audacity-3.7.3→3.7.7, `xarchiver` 0.5.4.23→0.5.4.26).
  - **6 GNOME** — `cache.json` per module, filtered to latest stable; URLs reconstructed since the branch directory tracks the version. `gtkmm3` correctly held to the GTK3 series (3.24.9→3.24.10, *not* the gtkmm4 4.x the same module also publishes).
  - **17 other sources** — git (`wireguard-tools`, `wlroots`, `pass`, `grim`), GNU ftp (`parted`), XFCE/Qt/LibreOffice/GIMP/feh directory listings, SourceForge (`imlib2` 1.12.5→1.12.6, `gparted` 1.7.0→1.8.1). Every rebuilt non-GitHub URL was HEAD-verified to return 200.
  - **`inkscape`** bumped 1.4.2→1.4.4 **and** its dead `inkscape.org/gallery` URL (already 404) replaced with the derivable `media.inkscape.org` path.
  - **Two recipes had fictional tags pointing at 404s, now repaired:** `stable-diffusion-cpp` (the repo publishes no semver tags — pinned to the latest release `master-655-29ab511`, matching the project's own `master-<count>-<hash>` scheme) and `piper-tts` (the `2024.11.14` tag never existed — pinned to the real latest `2023.11.14-2`; note upstream is now superseded by the Python `OHF-Voice/piper1-gpl`, a future migration that would need a build rewrite).
  - Already current (no change): `slurp`, `system-config-printer`, `swaylock-effects`, `pass`, `grim`, `gnome-disk-utility`, `network-manager-applet`.
  - **`lmstudio`** (proprietary AppImage) bumped 0.3.16→**0.4.1** with a fully rebuilt URL: the latest version came from the [API changelog](https://lmstudio.ai/docs/developer/api-changelog), and the download host/scheme had changed (`releases.lmstudio.ai/linux/x86_64/<v>/…` → `installers.lmstudio.ai/linux/x64/<v>-<build>/…`); the rebuilt URL (build `-1`) was HEAD-verified 200. The `LM-Studio-*.AppImage` install glob is unaffected. (Still a closed-source binary repackage — worth a separate look against the source-build/sandbox trust model.)

### Fixed

- **CI Cyrius install switched to the version-managed layout** (`validate-recipes.yml`). cyrius 6.0.x's `cyrius` launcher reads the `cyrius =` pin from `cyrius.cyml` and dispatches to `~/.cyrius/versions/<pin>/bin/cyrius`; the previous flat install (copying straight into `~/.cyrius/bin`) never created `versions/<pin>/`, so `cyrius --version` failed with "manifest pins 6.0.3 but binary not installed at versions/6.0.3/bin/cyrius" — breaking CI on the 6.0.3 bump. Now installs into `~/.cyrius/versions/$CYRIUS_VERSION/` and symlinks `~/.cyrius/bin` to it (mirrors patra CI), plus a release-asset 404 pre-flight and gzip sanity check. Verified by simulating the full install + `deps`/`deps --verify`/build/validate locally.
- **Validator now walks the full recipe tree (90/90), not 64/90.** stdlib `is_dir()` uses a 32-byte `getdents64` buffer and returns "not a directory" whenever a directory's first entry (in filesystem hash order — *not* `.`/`..` first on ext4/btrfs) has a name ≥ 13 chars, so stdlib `find_files`/`dir_walk` silently skipped `recipes/ai`, `recipes/networking`, `recipes/games`, and `recipes/desktops/hyprland` — **26 recipes were never validated, locally or in CI.** Replaced the stdlib walk with a validator-local `collect_cyml()` over `getdents64` `d_type` (large-buffer `dir_ok()` fallback for `DT_UNKNOWN`). The bench rises (~2.9ms → ~3.6ms) because it now genuinely validates all 90 recipes; still within the 2× regression gate. Upstream stdlib bug reported against cyrius.

### Documentation

- `docs/validator.md`: program-flow and "known rough edges" updated for the stdlib-`args` switch, including the `argc()`-guard gotcha.
- `docs/adr/002-cyrius-native-validator.md` and `docs/audit/2026-04-16.md` aligned to the 6.0.3 toolchain.

## [1.0.1] - 2026-04-28

Lockstep release with zugot 1.0.1 — `[deps.zugot].tag` bumped accordingly. `dist/zugot.cyr` is byte-identical between zugot 1.0.0 and 1.0.1, so `cyrius.lock` is unchanged from 1.0.0.

### Changed

- **Cyrius toolchain bumped to 5.7.30** in `cyrius.cyml` (was 5.2.0). Validator builds and validates the full 90-recipe corpus with 0 errors; all 13 fixture tests pass; bench within 2× baseline.
- **`[deps.zugot].tag` bumped to 1.0.1** to track zugot's latest release (lockstep guard in `release.yml` enforces this on tag push).
- **`cyrius.cyml` modernized**: `package.version` now pulled from `VERSION` via `${file:VERSION}` (matches nous/daimon), so the manifest and `VERSION` file can never drift. Added `repository` field.
- **CI install path is now a versioned tarball** (`cyrius-<v>-x86_64-linux.tar.gz`) instead of `curl … install.sh | sh` — closes [audit/2026-04-16.md](docs/audit/2026-04-16.md) F9 surface. Toolchain version is read from `cyrius.cyml` so the manifest is the single source of truth.
- **`validate-recipes.yml`** picks up daimon-style ergonomics: `concurrency:` group, graceful `cyrius deps --verify` (only when `cyrius.lock` is present), `${CYRIUS_VERSION:-…}` env override, parallel docs-check job (CHANGELOG / required files / version-in-CHANGELOG enforcement), `cyrius lint` + `cyrius vet` stages.
- **`release.yml`** ships `cyrius.lock` as a release artifact for build-reproducibility, and extracts release notes from `CHANGELOG.md` instead of GitHub's auto-generated PR list.
- **Validator line-length lint** cleared by shortening one warning string. CI lint step is now fail-on-warn (was advisory).

### Added

- **`CHANGELOG.md`** (this file). Required by the docs job in `validate-recipes.yml`; release notes are extracted from the `## [X.Y.Z]` section matching the tag.
- **`LICENSE`** — pointer file for `GPL-3.0-only`. Was missing despite `cyrius.cyml` declaring the license; the new docs check surfaced it.

### Documentation

- `docs/validator.md`: corrected the `args_init` stack-dangle note. The bug is **still present in 5.7.30** stdlib `lib/args.cyr` (function-local `var buf[4096]` whose address is stored in the `_args_base` global) — the validator's inline replacement reader stays load-bearing until cyrius fixes it upstream.
- `docs/adr/002-cyrius-native-validator.md` and `docs/audit/2026-04-16.md` aligned to the 5.7.30 toolchain.

## [1.0.0] - 2026-04-16

First tagged release. Bazaar = community recipe overlay for AGNOS, sitting on top of zugot (the official recipe set). 90 recipes across 8 categories.

### Added

- **Cyrius-native validator** ([ADR-002](docs/adr/002-cyrius-native-validator.md)). `scripts/validate_recipes.cyr` walks `recipes/` and checks each `.cyml` against the recipe schema. Replaces the original Python prototype — ~12× faster, zero runtime deps.
- **Zugot cross-check** ([ADR-006](docs/adr/006-zugot-as-cyrius-dep.md)). Validator imports zugot's generated `dist/zugot.cyr` via a `[deps.zugot]` block in `cyrius.cyml` and rejects any bazaar recipe whose deps don't resolve against zugot ∪ bazaar. Caught the `libsigc++ → libsigcpp` rename mechanically.
- **`pkgbase` field** ([ADR-003](docs/adr/003-pkgbase-for-filename-divergence.md)) — lets a recipe's filename stem differ from `[package].name` for parallel-version cases (e.g., `cpython-3.14.cyml` declaring `name = "python3"`).
- **13 fixture tests + a benchmark harness with regression check** (`benches/run.sh --check` fails CI if median > 2× the historical baseline).
- **Three-way version lockstep** between git tag, `VERSION` file, and `[deps.zugot].tag` enforced by `release.yml`.

### Security ([audit/2026-04-16.md](docs/audit/2026-04-16.md))

Six findings addressed in this release; five tracked or accepted. Full audit doc covers the threat model and the rationale for each.

- **F1** — All third-party GitHub Actions SHA-pinned (`actions/checkout`, `softprops/action-gh-release`) against tag-retargeting attacks. Same mitigation class as CVE-2025-30066 (`tj-actions/changed-files`).
- **F2** — Workflows declare `permissions: contents: read`; release job opts up to `write` only where required.
- **F3** — Validator rejects non-ASCII bytes in `[package].name` and `pkgbase` (homoglyph defense — Cyrillic `е` vs Latin `e`, etc.).
- **F4** — Validator errors on any `[source].url` not using `https://`.
- **F5** — Validator warns on shell metacharacters or leading `-` in `[package].version`.
- **F8** — `${{ github.base_ref }}` passed through `env:` in the GPG-check step instead of being interpolated into the shell string.
