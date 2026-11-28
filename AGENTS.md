# AGENTS.md

VitePress help site for the Distopia Discord bot ([docs.distopia.top](https://docs.distopia.top)). Package manager: bun.

## Layout

- `docs/*.md` — pages, written in Japanese. A new page must also be added to `sidebar` in `docs/.vitepress/config.ts`.
- `docs/.vitepress/config.ts` — site config. Requires `PUBLIC_BOT_ID` (from `.env` or the environment) or the build throws.
- `docs/public/` — static assets served at `/`.

## Commands

```bash
bun run dev          # dev server
bun run docs:build   # production build
bun run typecheck    # tsc on config.ts
bun run lint         # oxlint
bun run fmt          # oxfmt (fmt:check to verify only)
```

Run `typecheck`, `lint` and `fmt:check` before finishing a change.

## Skills

`.claude/skills/` (Claude Code) and `.agents/skills/` (Codex) are installed by the skills CLI and pinned in `skills-lock.json`. Don't edit them by hand; update with `bunx skills update`.

Exception: `sync-docs` is this repo's own skill (`.agents/skills/sync-docs/`, run from Claude Code via `.claude/commands/sync-docs.md`). It regenerates `docs/*.md` from studio-distopia/distopia.
