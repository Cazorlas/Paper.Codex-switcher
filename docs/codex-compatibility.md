---
title: Codex compatibility
type: reference
created: 2026-10-14
updated: 2026-12-22
sources:
  - code: src/codex_compat.rs
  - code: assets/upstream-codex/NOTICE.md
  - ext: https://github.com/openai/codex/releases
verified_at: 24021f6
---

# Codex compatibility

Checked 2026-12-22. The latest stable OpenAI Codex CLI release and npm
`@openai/codex@latest` both resolve to **0.179.0**; the local PATH CLI is
0.179.0. The switcher's minimum remains **0.159.2**.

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
- [0.173.0](https://github.com/openai/codex/releases/tag/rust-v0.173.0), [0.174.0](https://github.com/openai/codex/releases/tag/rust-v0.174.0), [0.175.0](https://github.com/openai/codex/releases/tag/rust-v0.175.0), [0.176.0](https://github.com/openai/codex/releases/tag/rust-v0.176.0), [0.177.0](https://github.com/openai/codex/releases/tag/rust-v0.177.0), [0.178.0](https://github.com/openai/codex/releases/tag/rust-v0.178.0).
- 0.173.0 - 0.178.0: see the section below for what matters to the switcher
- [0.179.0](https://github.com/openai/codex/releases/tag/rust-v0.179.0): TUI navigation and Cloud task fixes, separate approval for unsandboxed retries, HTTP connection reuse. No auth, token or usage-client contract change.
- The [official product changelog](https://learn.chatgpt.com/docs/changelog) announces GPT-6.1 Sol Ultrafast on 2026-10-08. Availability depends on plan and workspace settings; this update does not force a model or service tier.

## Repository changes

The transport fallback and `doctor.aligned_version` use 0.179.0. A detected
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
The weekly health workflow now watches for releases beyond minor 179.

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

### 0.172.0 -> 0.178.0 (2026-12-16)

Tags `3d86e43b` -> `1009efd5`. `codex-rs/models-manager/prompt.md` is
byte-identical. Nothing the switcher depends on broke:

- `TokenData` and the `auth.json` root fields (`auth_mode`, `OPENAI_API_KEY`,
  `tokens`, `last_refresh`) are unchanged. Codex can now keep several native
  logins in one `auth.json`: an optional `session` object and an
  `other_sessions` array sit beside the active (flattened) login. The
  switcher reads and writes `auth.json` as a JSON value, so both survive a
  switch; a profile copied in replaces them together with the active login.
- File storage is still the default. Atomic replace, `<CODEX_HOME>/auth.lock`
  and the `auth.json.lock` sidecar are as in 0.172; a token refresh may now
  also rotate an inactive saved login, never the account swapped in.
- OAuth client id, issuer, `/oauth/token`, the refresh grant body and the
  ChatGPT device-code endpoints are unchanged. Browser "add account" login
  sends `prompt=select_account`.
- `/wham/usage` request and window fields are unchanged; `PlanType` adds
  `hc_consumption`, `law` and `finserv` (the switcher shows unknown plans by
  their raw name).
- Rollouts keep `sessions/YYYY/MM/DD/rollout-*.jsonl` with `session_meta`
  first (`id`, `cwd`, `creator_account_id`); cold compression is unchanged
  (files older than 7 days). `resume --last` stays account-scoped;
  `resume <SESSION_ID>` still resumes by thread id.
- The catalog removes `ModelInfo.web_search_provider` (the switcher never
  wrote it) and adds only optional fields; `shell_type: "shell_command"` is
  now an alias of `unified_exec` and still parses.
- CLI: `resume [SESSION_ID]`, `resume --last`, `--no-daemon`,
  `app-server daemon restart|version` and `exec` are present in 0.178.0's
  `--help`; `apply` and `cloud` were removed upstream (unused here).
- Live with npm `@openai/codex@0.178.0` on PATH: `doctor` (then
  `above_baseline_unverified`), `launch <profile> -- exec "Reply with exactly: ok"
  (printed `ok`, exit 0), `auto --once --dry-run` and `list --force` all fine.

### 0.178.0 -> 0.179.0 (2026-12-22)

Tags `1009efd5` -> `def35dcf`. `codex-rs/models-manager/prompt.md`,
`login/src/token_data.rs`, `login/src/auth/storage.rs` and
`codex-rs/backend-client` have no changes. Nothing the switcher depends on
broke:

- The `codex-rs/login` changes cover HTTP client reuse, workspace routing and
  provider gateway sign-in (device login preferred when no browser is
  available), not the ChatGPT login the switcher uses.
- Rollouts: the `session_meta` fields are unchanged; only when Git info is
  collected moved. Moved archives are now repaired in the state database.
- The catalog only adds optional, serde-defaulted fields
  (`defer_skill_tools`, `short_skill_tool_descriptions`,
  `defer_environment_context`, `async_compaction`).
- CLI: `resume [SESSION_ID]`, `resume --last`, `--no-daemon` and
  `app-server daemon restart|version` are present in `--help`. `codex update`
  may now also update and restart the managed background server.
  No new root, `exec` or `resume` option takes a value. The launch parser
  now also skips the values of the older `--env`, `--thread-source`,
  `--cyber-access-program`, `--color`, `--output-schema` and `-o` when it
  looks for the `resume` thread id.
- Live with Codex 0.179.0 on PATH and switcher 1.0.27: `doctor`
  (`above_baseline_unverified`), `launch <profile> -- exec` (printed `ok`,
  exit 0, `auth.json` unchanged afterwards), `auto --once --dry-run` and
  `list --force` all fine. An account swap was not exercised.

## Validation

Verification results are recorded in the repository's
[progress board](progress/board.html). Static upstream review, deterministic
tests and a read-only live version probe are separate evidence. Real OAuth
login, quota refresh, warmup, switching accounts and desktop-server restart
have not been exercised for this update.
