# AI Decipher Landing

Landing page for the Infanodes newsletter. Form submits to Beehiiv via a Netlify serverless function.

## Live site

https://dynamic-croissant-1257e4.netlify.app/

## Local dev

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Serve with functions
netlify dev
```

## Deploy

Pushes to `main` auto-deploy via Netlify's GitHub integration.

## Required env vars (set in Netlify UI)

| Key | Value |
|---|---|
| `BEEHIIV_API_KEY` | Beehiiv v2 API key (workspace-level) |
| `BEEHIIV_PUBLICATION_ID` | `pub_c598aeaf-e789-4070-9c1d-6d963dd530a2` |

Both should be set with **All scopes** (builds, functions, post_processing, runtime).

## Architecture

- `index.html` — single-page landing with hero, about, sample, and email capture form
- `netlify/functions/subscribe.js` — proxies form submissions to Beehiiv v2 API
- `netlify.toml` — minimal config (functions directory declaration)

The function uses Node 18+ native `fetch` (no external dependencies).
