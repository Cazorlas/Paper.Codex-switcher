---
title: Raising the verified Codex baseline
type: operation
created: 2026-12-01
updated: 2026-12-01
sources:
  - code: src/codex_compat.rs
  - code: src/auth.rs
  - code: src/app_server.rs
  - code: src/launch.rs
  - code: src/usage/scoring.rs
  - code: src/output.rs
  - code: src/tui/ui.rs
  - code: src/tui/menu.rs
  - code: src/rollout_lookup.rs
  - code: tests/test_launch_passthrough.rs
  - code: .github/workflows/health.yml
  - code: README.md
  - code: README.vi.md
  - code: assets/upstream-codex/NOTICE.md
  - ext: https://github.com/openai/codex/releases
verified_at: 24021f6
---

# Raising the verified Codex baseline

The switcher accepts any Codex CLI at or above `MINIMUM_CODEX_VERSION` and calls one
exact version "aligned": `ALIGNED_CODEX_VERSION` (`src/codex_compat.rs:10`). `doctor`
reports anything newer as `above_baseline_unverified`. The weekly
`.github/workflows/health.yml` opens a `health` issue when the latest Codex minor is
above `VERIFIED_CODEX_MINOR` (`.github/workflows/health.yml:16`). This page is what to do
when that issue appears, or when the user says "Codex updated".

The per-version findings live in [[codex-compatibility]], and the work record in
`docs/progress/board.html`. Do not repeat them here.

## Steps

1. `codex --version` locally and `npm view @openai/codex dist-tags.latest`. Only stable
   tags count; the alpha tags change daily.
2. Read the release notes of every minor between the old baseline and the new one.
3. Diff upstream source between the two tags (see the trap about the compare API).
   The contracts the switcher depends on, and where they live upstream:

   | Contract | Upstream path |
   |---|---|
   | Vendored prompt | `codex-rs/models-manager/prompt.md` (must stay byte-identical) |
   | `auth.json` token data, file storage, OAuth client / issuer | `codex-rs/login/src` |
   | `/wham/usage` client and rate-limit payload | `codex-rs/backend-client/src`, `codex-rs/protocol/src/protocol.rs` |
   | Rollout head (`session_meta`, `cwd`, `creator_account_id`), `sessions/` layout | `codex-rs/rollout/src`, `codex-rs/thread-store` |
   | `app-server daemon version` / `restart` | `codex-rs/app-server-daemon` |
   | Model catalog structs | `codex-rs/protocol/src/openai_models.rs` |

4. Check the CLI flags the switcher passes still exist in the new `--help`:
   `--no-daemon` (`src/launch.rs`), `resume [SESSION_ID]` and `resume --last`
   (`src/rollout_lookup.rs`), `app-server daemon version` and `restart`
   (`src/app_server.rs`).
5. Raise the version everywhere it is written: `src/codex_compat.rs` (constant and its
   tests), `src/auth.rs` tests, `tests/test_launch_passthrough.rs`, the baseline line in
   `README.md` and `README.vi.md`, the recheck sentence in
   `assets/upstream-codex/NOTICE.md`, `VERIFIED_CODEX_MINOR` in `health.yml`, a new
   section in `docs/codex-compatibility.md`, and an entry on the progress board.
   `grep -rn "0\.<old>\.0"` outside `target/` finds them all.
6. Build, test, run `doctor` (must say `aligned`) and `auto --once --dry-run`, then
   release: bump `Cargo.toml`, `VERSION`, `npm/package.json`, commit with
   `Closes #<health issue>`, push, tag `vX.Y.Z`.

> ⚠️ The GitHub compare API truncates at 300 files and a Codex minor touches ~2,000.
> Use a partial clone in the scratchpad instead:
> `git fetch --filter=blob:none --depth=1 origin tag rust-vA tag rust-vB`, then
> `git diff --stat rust-vA rust-vB -- <paths from the table>`.

> ⚠️ Bumping the version makes `cargo build --locked` fail until `Cargo.lock` is
> refreshed (`cargo build --offline` once). The release workflow builds with `--locked`,
> so a stale lockfile fails the whole release.

> ⚠️ Dependabot often merges lockfile bumps to `main` while this work is in progress,
> and the push is rejected. Rebase, rebuild with `--locked`, rerun the tests, then tag.
> Never move a tag that has already published to npm; bump instead.

> ⚠️ `RateLimitWindow.used_percent` is documented as able to exceed 100 as of
> Codex 0.172 (doc comment in the 0.170..0.172 diff; not seen live). Every
> `100.0 - used` in `src/usage/scoring.rs`, `src/output.rs` and `src/tui/` must stay
> clamped, guarded by `used >= 100.0`, or only pick a color (`remaining_color`).

> ⚠️ On this machine the full test suite at default parallelism can exhaust the paging
> file (os error 1455). Run `cargo test --locked -j 2` with the
> `stable-x86_64-pc-windows-gnu` toolchain.
