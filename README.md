# Drexa — Frontend

Web client for the Drexa crypto spot exchange, built with Next.js 16, React 19 and TypeScript.
It talks to the Go API in `../drexa-backend`.

Developer context (architecture, conventions, known gaps): [`CLAUDE.md`](CLAUDE.md).

---

## Features

- Email/password and Google sign-in, handled by the Go API with HttpOnly cookie sessions
- Multi-step registration with KYC steps (details, ID, face, PIN)
- Markets list and per-asset pages with live candlestick charts
- Spot trading: order form, live order book over WebSocket, open orders and history
- Wallet: Stripe card deposits, per-user crypto deposit addresses, withdrawals
- P2P marketplace: ads, orders, mark paid, release, cancel, disputes
- Portfolio and profile

Spot trading only — no futures, margin or derivatives.

---

## Tech stack

| Category | Technology |
|---|---|
| Framework | Next.js 16 (App Router, React Compiler, standalone output) |
| UI | React 19, TypeScript 5 |
| Styling | Tailwind CSS 4, shadcn/ui, Radix UI |
| Data | `lib/api.ts` fetch wrapper, TanStack Query |
| Forms | React Hook Form + Zod |
| Payments | Stripe.js / React Stripe |
| Google sign-in | `@react-oauth/google` |
| Market data | Go API WebSocket + Binance public data API |
| Animations / icons | Motion, Lucide React |

---

## Project structure

```
app/            thin route files (login, register/*, home, markets, markets/[sym], trade,
                orders, portfolio, wallet, p2p, profile, forgot_password, verify/done)
features/       one folder per feature: domain models + presentation (pages, hooks, components)
components/ui/  shadcn/ui components
lib/            api.ts (Go API client), binance.ts (candles), utils.ts (cn helper)
k8s/            Kubernetes manifests for AKS
public/         static assets
```

`app/**/page.tsx` files only render the matching `features/*/presentation/pages/*` component.

---

## Getting started

**Prerequisites:** Node.js 20.9+, npm, and the Go API running on `http://localhost:8080`.

```bash
npm install
cp .env-example .env      # set the API URL, Stripe publishable key, Google client ID
npm run dev               # http://localhost:3000
```

Other scripts: `npm run build`, `npm run start`, `npm run lint`.

The API sets `Secure; SameSite=None` cookies. Make sure `http://localhost:3000` is in the
backend's `CORS_ALLOWED_ORIGINS`.

---

## Environment variables

All of them are public and **inlined at build time**. Changing one requires a rebuild.

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_API_URL` | Go API base incl. `/api/v1` (the WebSocket URL is derived from it) |
| `NEXT_PUBLIC_API_BASE_URL` | Go API origin, used by the `/api/*` rewrite in `next.config.ts` |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Stripe publishable key |
| `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | Google OAuth client ID |
| `NEXT_PUBLIC_BINANCE_REST_URL` / `_WS_URL` | Optional overrides for candlestick sources |

---

## Docker & deployment

```bash
docker build \
  --build-arg NEXT_PUBLIC_API_URL=https://api.example.com/api/v1 \
  --build-arg NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_... \
  --build-arg NEXT_PUBLIC_GOOGLE_CLIENT_ID=... \
  -t drexa-frontend .
```

`docker compose up --build` reads these from `.env` automatically.

Production runs at https://drexa.tokodoni.com on Azure (AKS, australiaeast):
- `.github/workflows/deploy-aks.yml` runs on every push to `master`. It builds an ARM64 image on
  a GitHub ARM runner, pushes it to Azure Container Registry and applies `k8s/`.
- The ingress (Traefik) and Let's Encrypt certificates are shared with the API and live in
  `../drexa-backend/k8s/edge/`.
- The full setup runbook is in `../drexa-backend/k8s/README.md`.

---

## Design system

CSS custom properties are defined in [app/globals.css](app/globals.css):

| Token | Value | Usage |
|---|---|---|
| `--brand-mint` | `#00FFA3` | Primary accent, gains |
| `--brand-blue` | `#3B82F6` | Secondary accent |
| `--bg-base` | `#0D0F1C` | Page background |
| `--surface` | `#15182B` | Card surfaces |
| `--up` | `#00FFA3` | Price gains |
| `--down` | `#FF4D4D` | Price losses |

---

## Status

Some screens still use mock data: home, asset detail, orders page and the withdraw panel.
Registration OTP, password reset and Didit KYC call API routes that don't exist yet.
See **Known gaps** in `CLAUDE.md`.

---

## License

Proprietary software. All rights reserved. Unauthorized copying, modification, or distribution is not permitted.
