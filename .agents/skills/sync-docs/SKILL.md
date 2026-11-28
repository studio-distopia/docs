---
name: sync-docs
description: Read the bot source in studio-distopia/distopia and create or update the help pages in docs/*.md to match it. Takes an optional feature name (e.g. "bump", "tts"); without one, checks every feature. Use when the user says "sync docs", "/sync-docs", "$sync-docs", or asks to generate/update docs from the distopia repo.
---

# sync-docs

Make `docs/*.md` match what the bot actually does, using studio-distopia/distopia as the source of truth.

## 1. Get the source

Use `../distopia` if it exists (run `git -C ../distopia pull --ff-only` first). Otherwise shallow-clone into a temp dir outside this repo:

```bash
gh repo clone studio-distopia/distopia "$TMPDIR/distopia" -- --depth 1
```

## 2. Read the features

Each feature lives in `src/application/feature/<name>/src/bot/`:

- `ChatInputCommand/*.ts` — slash commands: names, subcommands, options, descriptions, required permissions
- `Button/`, `Modal/`, `*SelectMenu/`, `Page/` — settings UI reachable from those commands
- `Event/*.ts` — automatic behavior (what happens on join, message, etc.)

With an argument, read only that feature. Without one, list every feature directory and compare against the existing pages.

## 3. Write the pages

- Japanese, for server admins and members — not developers. No file names, class names or internals.
- Follow the existing pages' structure: one-line intro, `##` sections, command tables `| コマンド | 内容 |`. Read `docs/tts.md` and `docs/bump.md` for tone.
- Only document what the code does. If behavior is unclear from the code, leave it out and list it in the final report rather than guessing.
- Update `docs/commands.md` (the full command list) for any added/removed/renamed command.
- A new page goes into `sidebar` in `docs/.vitepress/config.ts`; a new major feature may also go into `features` in `docs/index.md`.
- Don't create pages for internal/staff-only features (e.g. `owner`, `staff`, `acting-owner`) unless asked.

## 4. Verify

```bash
bun run fmt
bun run lint
bun run typecheck
PUBLIC_BOT_ID=0 bun run docs:build
```

## 5. Report

List pages created/updated, commands added/removed, features without a page, and anything left out because the code was unclear. Do not commit (see git-policy).
