# Contributing Guide

## Setup

```bash
cp .env.example .env   # set PUBLIC_BOT_ID
bun install
bun run dev
```

## Writing pages

- Pages are `docs/*.md`, written in Japanese for bot users (not developers).
- Add new pages to `sidebar` in `docs/.vitepress/config.ts`.
- Describe what the bot actually does; the source of truth is [studio-distopia/distopia](https://github.com/studio-distopia/distopia). `/sync-docs` (Claude Code) or `$sync-docs` (Codex) drafts updates from it.

## Before opening a PR

```bash
bun run typecheck
bun run lint
bun run fmt        # or fmt:check
bun run docs:build
```

CI runs the same checks. Cloudflare Pages deploys `main` automatically.
