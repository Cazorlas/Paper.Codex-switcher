# paper-codex-switch -- documentation

CLI and TUI that switches OpenAI Codex between ChatGPT accounts and API providers, and swaps automatically before an account hits its usage limit.

This directory is a wiki maintained by an LLM: linked markdown pages, nothing outside the
repository. The rules are in [`CLAUDE.md`](CLAUDE.md).

## Start here

This wiki grows as work touches new areas (see `docs/CLAUDE.md`).

- Codex released a new version: [[codex-baseline-upgrade]]

---

## concepts

<!-- TODO: pages under Domain and product concepts. Mostly survive code changes. `- [[page-name]] -- one line` -->

## architecture

<!-- TODO: pages under System structure, data model, main flows. `- [[page-name]] -- one line` -->

## subsystems

<!-- TODO: pages under Per-subsystem implementation. `- [[page-name]] -- one line` -->

## decisions

<!-- TODO: pages under Why it was decided that way (ADRs, known defects). `- [[page-name]] -- one line` -->

## reference

- [[codex-compatibility]] -- what each upstream Codex release changed, and what was checked

## operations

- [[codex-baseline-upgrade]] -- verify a new Codex CLI release and raise the aligned baseline

## history

<!-- TODO: pages under Development history, lessons, migrated records. `- [[page-name]] -- one line` -->

---

## Using this wiki

```
/docs-sync     right after a deploy or release -- reads only what changed since verified_at
/docs-lint     integrity check (orphans, broken links, broken sources, stale, unverified)
/docs-query    ask the docs. If it is not there, the answer says so
/docs-status   commits not yet reflected, stale pages, recent work
```

Every page carries `verified_at`, the commit it was checked against. Change code, run
`/docs-sync`.
