# Distopia Docs

[docs.distopia.top](https://docs.distopia.top) の VitePress ソース。ページは `docs/*.md`。

```bash
cp .env.example .env   # PUBLIC_BOT_ID を設定(Bot 招待リンク生成に必須)
bun install
bun run dev            # 開発サーバー
bun run docs:build     # 本番ビルド → docs/.vitepress/dist
```

## Cloudflare Pages

| 項目 | 値 |
|---|---|
| Build command | `bun install --frozen-lockfile && bun run docs:build` |
| Output directory | `docs/.vitepress/dist` |
| Env | `PUBLIC_BOT_ID`, `BUN_VERSION=1.4.4` |
