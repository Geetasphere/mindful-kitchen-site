# Deploying the "Make" page with a hidden API key

The `api/kitchen-suggest.js` function holds the Anthropic API key server-side. Visitors to the page never see it and never need one of their own.

## One-time setup on Vercel

1. Push this whole `mindful-kitchen-site` folder (including the `api/` folder) to the Vercel project that serves mindfulmundane.com — no other config is needed. Vercel auto-detects any `.js` file under `api/` as a serverless function.
2. In the Vercel dashboard: **Project → Settings → Environment Variables**.
3. Add a variable named `ANTHROPIC_API_KEY`, value = your key from console.anthropic.com (starts with `sk-ant-`). Set it for Production (and Preview if you want previews to work too).
4. Redeploy (env var changes require a new deploy to take effect).

That's it — `make.html` now calls `/api/kitchen-suggest` on your own domain, which calls Anthropic using that key.

## What changed from before

- The API key input box and local-storage key are gone from `make.html`.
- The cooking system prompt now lives only in `api/kitchen-suggest.js`, not in the page source.
- `make.html` sends just the structured request (ingredients, mood, time, preferences) to `/api/kitchen-suggest`; the function attaches the system prompt, calls Anthropic, and returns the response text.

## Cost

Sonnet 5 is $2/million input tokens and $10/million output tokens (through Aug 31, 2026). Each suggestion costs roughly $0.004–0.006 — under half a cent. Even a few thousand uses a month lands around $40–60, all billed to your own Anthropic account. Worth glancing at usage in the Claude Console (platform.claude.com) occasionally, but not something that needs active monitoring at hobby-site traffic levels.

## Optional hardening (not required to launch)

- Rate limiting: right now nothing stops someone from hammering the endpoint. Vercel's free tier has generous limits, but if you want protection, a simple IP-based rate limit (e.g. via Vercel KV or Upstash Redis) caps abuse.
- Restrict where the function can be called from by checking the `Origin` header if you want to be strict about only your own site calling it.

Neither is necessary to get this live safely — they're just cheap insurance if the page ever gets unexpected traffic.
