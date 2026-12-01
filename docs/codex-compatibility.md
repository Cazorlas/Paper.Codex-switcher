---
title: Codex compatibility
type: reference
created: 2026-10-14
updated: 2026-12-01
sources:
  - code: src/codex_compat.rs
  - code: assets/upstream-codex/NOTICE.md
  - ext: https://github.com/openai/codex/releases
verified_at: 24021f6
---

# Codex compatibility

Checked 2026-12-01. The latest stable OpenAI Codex CLI release and npm
`@openai/codex@latest` both resolve to **0.172.0**; the local PATH CLI is
0.172.0. The switcher's minimum remains **0.159.2**.

## Relevant upstream updates

- [0.160.0](https://github.com/openai/codex/releases/tag/rust-v0.160.0): explicit provider model catalogs are authoritative; failed refreshes must not reuse stale entries. Provider credential documentation clarifies storage backends.
- [0.161.0](https://github.com/openai/codex/releases/tag/rust-v0.161.0): GPT-6.1 Sol becomes the bundled default; authentication documentation accounts for keyring storage. This switcher still requires file credentials.
- [0.162.0](https://github.com/openai/codex/releases/tag/rust-v0.162.0): custom Responses providers can configure live web access and remote compaction; retries honor server advice; Windows installer and filesystem fixes.
- [0.162.1](https://github.com/openai/codex/releases/tag/rust-v0.162.1): fixes multiline asynchronous-question crashes and startup feature mismatches with a running background server.
- [0.163.0](https://github.com/openai/codex/releases/tag/rust-v0.163.0): `/config` and `/daemon` restart in the TUI, instant interrupts, parallel read-only tools; resumed threads restore their permissions. No auth, token or usage-client contract change.
- [0.164.0](https://github.com/openai/codex/releases/tag/rust-v0.164.0): enterprise MCP sign-in with account grants, credential masking in remote shells, Windows proxy Negotiate/NTLM auth, daemon log bounds.
- [0.165.0](https://github.com/openai/codex/releases/tag/rust-v0.165.0) / [0.166.0](https://github.com/openai/codex/releases/tag/rust-v0.166.0): GPT-6.1 Terra in the catalogs; `codex queue --resume`; reasoning-token accounting kept across resume and fork.
- [0.167.0](https://github.com/openai/codex/releases/tag/rust-v0.167.0) - 0.167.2: `codex agents --no-daemon`; API key and cloud sign-in under "Sign in another way"; compaction accounts for failed responses.
- [0.168.0](https://github.com/openai/codex/releases/tag/rust-v0.168.0): **local history, `resume --last` and the resume picker only show threads created by the signed-in ChatGPT account** ([#58918](https://github.com/openai/codex/pull/58918)). Older threads stay shared; resume by thread id still works. `launch --auto-swap` therefore resumes by id since v1.0.24.
- [0.169.0](https://github.com/openai/codex/releases/tag/rust-v0.169.0) / 0.169.1: app-server docs for listing models or authorizing a gateway per provider.
- [0.170.0](https://github.com/openai/codex/releases/tag/rust-v0.170.0): realtime voice WebRTC, MCP OAuth races fixed, Windows atomic file replacement fixed.
- [0.171.0](https://github.com/openai/codex/releases/tag/rust-v0.171.0): GPT-6.2 Sol (default) and Astra in the catalogs; TUI workspace on by default; `codex exec --remote <ADDR>`; `/rc` and `/remote`.
- [0.172.0](https://github.com/openai/codex/releases/tag/rust-v0.172.0): `codex exec resume` restores saved sandbox permissions and working directory; provider errors name the API spend limit reached; Code Mode uses gRPC.
- The [official product changelog](https://learn.chatgpt.com/docs/changelog) announces GPT-6.1 Sol Ultrafast on 2026-10-08. Availability depends on plan and workspace settings; this update does not force a model or service tier.

## Repository changes

The transport fallback and `doctor.aligned_version` use 0.172.0. A detected
CLI version still supplies the HTTP client version; the fallback applies only
when the version cannot be determined. Launch still rejects versions below
0.159.2 and unknown versions.

`doctor` distinguishes the exact baseline (`aligned`), supported older
versions (`below_baseline_unverified`) and future versions
(`above_baseline_unverified`). Both unverified statuses satisfy the minimum;
neither certifies a complete live account-switching workflow.

Source comparison between the release tags found the vendored
`codex-rs/models-manager/prompt.md` and `codex-rs/login/src/lib.rs` unchanged.
The catalog's nested `ModelMessages` type adds optional, serde-defaulted
`content_filter_guidance`; generated catalogs do not need to populate it.
The existing catalog instruction template remains compatible with the upstream
removal of personality variables. The prompt's original attribution and hash
remain in [NOTICE.md](../assets/upstream-codex/NOTICE.md).

The token-data, auth-header, OAuth client, device-code login, backend usage
client, rate-limit parser and rate-limit payload/window source files are
unchanged between these tags. Auth storage changes add keyring diagnostics
and telemetry; no changed serialized `auth.json` token fields were found.
The weekly health workflow now watches for releases beyond minor 163.

### 0.162.1 -> 0.163.0 (2026-10-21)

`codex-rs/models-manager/prompt.md` and `codex-rs/login/src/lib.rs` are
unchanged; the login crate only restyles its browser success/error pages. No
non-test source file about auth, token data, keyring or rate limits changed.
The backend client also falls back to its alternate route on request errors,
and incomplete responses now carry their token usage. The catalog's
`ToolMessages` gains optional, serde-defaulted `incremental_tools` and
`functions_namespace_functions_description_prefixes`; generated catalogs do
not need to populate them.

### 0.163.0 -> 0.170.0 (2026-11-19)

Tags `83086188` -> `29eb79e9`. `codex-rs/models-manager/prompt.md` is
byte-identical (SHA-256 `ac8ae107...0559807`). Auth-relevant changes:

- `TokenData` gains optional, serde-defaulted `oauth_provenance`
  (`issuer`, `client_id`) and `login_owner_id`. The switcher reads and writes
  `auth.json` as a JSON value, so both fields survive a switch or a refresh.
  When `oauth_provenance` is present Codex refreshes at `<issuer>/oauth/token`;
  for ChatGPT logins that is the same `https://auth.openai.com/oauth/token`.
- The refresh grant may send an optional `refresh_reason`; not required.
- File storage now replaces `auth.json` atomically (temp file + rename,
  Windows DACL copied) and refuses hard-linked or read-only files. It takes
  `<CODEX_HOME>/auth.lock` and commits a token refresh only when `auth.json`
  is unchanged since it was read (`compare_and_save`), so a Codex refresh no
  longer overwrites an account the switcher swapped in meanwhile. The
  switcher's own lock lives in `~/.paper-codex-switch/auth.lock` and does not
  collide.
- OAuth client id, issuer, device-code flow and `/wham/usage` path are
  unchanged; the usage payload's `PlanType` adds `sci` and `sci_plus`
  (unknown values already parse).
- Catalog structs only add optional, serde-defaulted fields
  (`web_search_provider`, `apps`, `plugins`, many `ToolMessages` strings);
  `used_fallback_model_metadata` (never serialized) was removed.
- 0.170.0's CLI still has `--no-daemon`, `resume --last` and
  `app-server daemon restart` (checked with `--help` of the npm package).

### 0.170.0 -> 0.172.0 (2026-12-01)

Tags `29eb79e9` -> `3d86e43b`. `codex-rs/models-manager/prompt.md` is
unchanged. Nothing the switcher depends on changed:

- `login/src/auth` token data and file storage are unchanged (only
  workload identity changed); `login/src/lib.rs` only re-exports a type.
  Device-code login can send an optional `resource` parameter for other
  authorization servers; the ChatGPT client id, issuer and token endpoint are
  unchanged.
- `backend-client` only adds an audio transcription call; the `/wham/usage`
  client and payload types are unchanged. `RateLimitWindow.used_percent` is
  now documented as able to exceed 100; the switcher already treats >= 100 as
  exhausted and clamps remaining and bars at 0. New spend-limit error codes
  (`ApiKeySpendLimitExceeded` and others) apply to API-key providers.
- Rollout files keep the same `session_meta` head and `sessions/` layout;
  the cold-rollout `.jsonl.zst` compression (already in 0.170, files older
  than 7 days) does not touch the fresh rollout `launch --auto-swap` reads.
- `app-server-daemon` is unchanged; `app-server daemon version`, `restart`,
  `--no-daemon`, `resume [SESSION_ID]` and `resume --last` are present in
  0.172.0's `--help`.
- Catalog structs only add optional, serde-defaulted fields
  (`multi_agent_tools_in_code_mode`, `daybreak_availability`).

## Validation

Verification results are recorded in the repository's
[progress board](progress/board.html). Static upstream review, deterministic
tests and a read-only live version probe are separate evidence. Real OAuth
login, quota refresh, warmup, switching accounts and desktop-server restart
have not been exercised for this update.
