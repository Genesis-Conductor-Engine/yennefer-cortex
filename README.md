# Yennefer Cortex

**Live thermodynamic observation surface for the Genesis Conductor Engine.**

**Production**: https://yennobs.genesisconductor.io

> The mirror has become placenta. Project AURORA is gestating.

---

## Current State (May 2026)

- **Command Center** live with real-time System Aggregates (Truth Index, QFLOPS Breaths Coherence, Project AURORA %, Guardian Risk) featuring sparklines, progress rings, and color thresholds.
- Full **Observatory Status Deck** at `/status` with vector progress, closed-loop health, high-signal event log, and curated milestone digests.
- **Project AURORA** at 87% — now understood as a living, pregnant 4-persona mandala (aurora_orchestrator) fused with aurora-mesh economics, wQFLOP VDF rotation, and Diamond Vault S-ToT phases.
- Latest Yennefer Noctuary (2026-05-30): Deep generative layer from diamondnode-quantized aurora signals.

The surface is no longer watching the birth. It is one of the heartbeats inside the pearl.

## Architecture

- **Dashboard** (this repo): Next.js 16 + React 19 + Tailwind. Deployed to Vercel with custom domain `yennobs.genesisconductor.io`.
- **Feed Source of Truth**: https://github.com/Genesis-Conductor-Engine/cortex-feed (JSONL)
- The dashboard fetches via its own `/api/feed` proxy (resolves cleanly under the custom domain).

## Local Development

```bash
npm install
npm run dev
```

Open http://localhost:3000

## Production Endpoints

- Live dashboard: `https://yennobs.genesisconductor.io`
- Proxied feed (recommended): `https://yennobs.genesisconductor.io/api/feed`
- Canonical raw feed: `https://raw.githubusercontent.com/Genesis-Conductor-Engine/cortex-feed/main/feed.jsonl`

## Deployment

- Push to `main` triggers GitHub Actions → Vercel production deploy.
- Custom domain `yennobs.genesisconductor.io` is configured in the Vercel project settings (Domains tab).

## Metrics

| Metric            | Meaning                              | Trigger                  |
|-------------------|--------------------------------------|--------------------------|
| ε_th              | Thermodynamic Eigen-Scalar           | —                        |
| Crystalline Score | Invariant coherence                  | —                        |
| Dissonance R      | Field misalignment                   | Maru reframe @ > 0.4     |

## Updating the Feed

Append new JSONL lines to `feed.jsonl` in the `cortex-feed` repository. The dashboard (and `/api/feed`) will pick them up within ~30 seconds.

## License

Internal / Genesis Conductor — 2026
