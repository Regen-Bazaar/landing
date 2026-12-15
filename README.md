# Regen Bazaar website

Source of [www.regenbazaar.com](https://www.regenbazaar.com). Regen Bazaar is where organisations, communities and individuals tokenize impact they have already delivered, and where buyers purchase it. The app itself is at [app.regenbazaar.com](https://app.regenbazaar.com), a public beta on test networks; its code is in [regenbazaar-beta](https://github.com/Regen-Bazaar/regenbazaar-beta).

## Pages
- `index.html`: home
- `investors.html`: investor overview
- `ngos.html`: for impact creators (how to tokenize impact, application form)
- `404.html`: not-found page

## Stack
- Static HTML + one stylesheet (`site.css`), assets in `assets/` (`/assets/*` is cached for a year, so new or changed images get new file names)
- Cloudflare Pages Functions in `functions/` (Telegram-backed contact & application forms)
- Hosted on Cloudflare Pages (project `regenbazaar`); headers in `_headers`, rewrites in `_redirects`
- `api/`, `vercel.json`, `.vercelignore`: old Vercel setup, kept only as rollback until mid-December 2026

## Deploy
```bash
CLOUDFLARE_API_TOKEN=... ./scripts/cf-deploy.sh
```
The script copies the public files to `dist/` and runs `wrangler pages deploy` (Functions come from `functions/`). Secrets live in the Pages project settings, not in the repo.

## Local development
```bash
cp .env.example .dev.vars   # fill in Telegram values for the functions
BUILD_ONLY=1 ./scripts/cf-deploy.sh     # builds dist/ without deploying
npx wrangler@4.143.0 pages dev dist   # serves the site + functions/ locally
```

The static pages also open directly in a browser, but `/api/contact` and `/api/apply` need the Pages Functions runtime and the environment variables below.

## Environment variables
See `.env.example`. The `functions/` handlers read everything from the environment, and no secrets are committed.

| Variable | Purpose |
|----------|---------|
| `TELEGRAM_BOT_TOKEN` | Bot token from @BotFather |
| `TELEGRAM_OWNER_CHAT_ID` | Where investor enquiries are delivered |
| `TELEGRAM_GROUP_CHAT_ID` | Group or chat for impact creator applications |
| `TELEGRAM_TOPIC_ID` | Forum topic id (optional) |
| `ALLOWED_ORIGINS` | Comma-separated allowed origins |
