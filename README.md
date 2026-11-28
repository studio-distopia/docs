# Distopia Docs

VitePress source for [docs.distopia.top](https://docs.distopia.top). Pages live in `docs/*.md`.

```bash
cp .env.example .env   # set PUBLIC_BOT_ID (required to generate the bot invite link)
bun install
bun run dev            # dev server
bun run docs:build     # production build → docs/.vitepress/dist
```

## Cloudflare Pages

| Setting          | Value                                                 |
| ---------------- | ----------------------------------------------------- |
| Build command    | `bun install --frozen-lockfile && bun run docs:build` |
| Output directory | `docs/.vitepress/dist`                                |
| Env              | `PUBLIC_BOT_ID`, `BUN_VERSION=1.4.4`                  |
