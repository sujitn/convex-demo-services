# convex-demo-services

Cloudflare Workers backing the [convex](https://github.com/sujitn/convex) public demo.

- `data-provider/` — fetches FRED / Treasury / iShares market data, normalizes to the demo's JSON shape. Deployed at `https://convex-demo-data.sujitnair.workers.dev`.
- `quote-provider/` — generates synthetic bond quotes streamed to the pricing API at `https://convex-pricing-api.fly.dev`. Deployed at `https://convex-quote-provider.sujitnair.workers.dev`.

Each is an independent `wrangler` project. See subdirectory `package.json` for dev/deploy commands.

## CI

Push to `main` triggers `.github/workflows/deploy.yml`, which calls `cloudflare/wrangler-action` for each Worker. Required repository secrets:

- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`

## History

Extracted from the main `convex` repo on 2026-05-10 to keep the analytics library focused on Rust crates. The convex frontend at `demo/frontend/` continues to call these Workers via their `*.workers.dev` URLs — no compile-time coupling.
