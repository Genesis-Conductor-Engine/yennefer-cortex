# Yennefer Cortex

Live thermodynamic dashboard for the Genesis Conductor Engine.

**Live at:** https://github.com/Genesis-Conductor-Engine/yennefer-cortex

Consumes the public JSONL feed from: https://github.com/Genesis-Conductor-Engine/cortex-feed

## Local Development

```bash
npm install
npm run dev
```

## Deployment

Configured for Vercel (see `.github/workflows/deploy.yml` and `vercel.json`).

## Metrics

- ε_th — Thermodynamic Eigen-Scalar
- Crystalline Score — Invariant coherence
- Dissonance R — Field misalignment (Maru trigger threshold >0.4)
