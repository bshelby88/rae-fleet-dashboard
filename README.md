# RAE Fleet Dashboard

Static status snapshot of the Royal Agentic Enterprises x402 fleet (data as of 2026-09-26). **This is not a live dashboard.**

**Public URL:** https://bshelby88.github.io/rae-fleet-dashboard/

**Fleet status (2026-12-29):** The RAEN fleet was wound down on 2026-12-16 and restored on 2026-12-28/29. As of 2026-12-29, 54 Fly apps have started machines and 15 x402 endpoints answered HTTP 402 with the canonical `payTo`, including `shipgate402` (RAEN Core): https://shipgate402.fly.dev

**Historical snapshot contents:** 9 x402 microservices on Base USDC, 14 endpoints, $0.01–$0.75 per call. These service entries are historical and are not live.

**Canonical treasury / payTo:** `0x9B8a27e03CEbA490953cDa8AB1291c0E13bAf72f`
The retired treasury `0x7861db4efc14a1ed5dd8c96c528a3796560f1393` is not a valid payTo.

**Canonical money truth:** `eth_call balanceOf` on Base USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` across ≥2 RPCs. Balances and revenue on the snapshot page are historical (2026-09-26); current verified figures are maintained in RAEN's audit reports.

## Deployment
- The live site is served by GitHub Pages.
- `.github/workflows/deploy.yml` can optionally publish to Cloudflare Pages when `CF_ACCOUNT_ID` and `CF_API_TOKEN` repository secrets are configured; without them the deploy step is skipped.

## Links
- [awesome-x402 PR #1631](https://github.com/xpaysh/awesome-x402/pull/1631)
