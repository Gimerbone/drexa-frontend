@AGENTS.md

# Drexa Frontend — Context

> This repo is the Next.js web client. The Go API lives in `../drexa-backend`
> (see its `CLAUDE.md` and `docs/API.md`). Last reviewed against the code: 2026-12-06.

## System overview

```
Browser ── Next.js 16 app (this repo)
   │  REST  → Go API  /api/v1/*        (cookies: credentials: 'include')
   │  WS    → Go API  /api/v1/market/ws (internal order book + 24h tickers)
   │  REST/WS → Binance public data API (candlestick charts, lib/binance.ts)
   │  Stripe.js (card deposits) · Google Identity (@react-oauth/google)
   ▼
Go API (single instance) ── PostgreSQL · Stripe · Tatum · Twilio · Resend/SendGrid · Binance
```

Production: **https://drexa.tokodoni.com** on Azure AKS (australiaeast, ARM64 node), behind
one Traefik ingress shared with the API. That Ingress lives in `../drexa-backend/k8s/edge/`,
not here. Manifests in `k8s/`; CI in `.github/workflows/deploy-aks.yml` (push to `master`,
builds on an ARM runner: the image must be `linux/arm64`); runbook in
`../drexa-backend/k8s/README.md`.

## Tech stack

| Layer | Choice |
|---|---|
| Framework | Next.js 16 App Router, React 19, React Compiler, `output: 'standalone'` (see AGENTS.md) |
| Language | TypeScript 5 |
| UI | shadcn/ui (Radix) + Tailwind CSS v4, lucide-react, Motion |
| Data fetching | `lib/api.ts` fetch wrapper + TanStack Query (`app/providers.tsx`) |
| Forms | react-hook-form + zod |
| Payments | `@stripe/stripe-js` + `@stripe/react-stripe-js` |
| Google sign-in | `@react-oauth/google` |

Firebase is installed and `features/core/store/firebase.ts` exists, but **nothing imports it**.
Auth is fully handled by the Go API.

## Project structure

```
app/                     thin route files → features/*
  login, register/{details,identity,face,pin,complete}, forgot_password, verify/done
  home, markets, markets/[sym], trade, orders, portfolio, wallet, p2p, profile
features/
  auth/presentation/     hooks (backendAuth, useEmailAuth, useGoogleAuth, useRegister,
                         useUser, kycVerification) + pages + auth_guard
  core/                  domain models, mock_data, trading utils, app shell/nav,
                         hooks: use_market_stream (backend WS), use_binance_klines
  trade/                 order model, useOrderBook, useOrders, usePlaceOrder
  wallet/                deposit (Stripe) / withdraw panels, balance + crypto hooks
  p2p/                   P2P model, useP2P, page
  markets/ home/ orders/ portfolio/ profile/
components/ui/           shadcn generated — don't hand-edit (npx shadcn add <c>)
lib/api.ts               all Go API calls go through here
lib/binance.ts           Binance REST/WS for candles
k8s/                     Kubernetes manifests (AKS)
```

## Conventions

- **Pages are thin.** `app/**/page.tsx` only renders a feature component. Logic lives in `features/`.
- **All backend calls go through `lib/api.ts`.** It sends cookies, and on a `401` it calls
  `POST /auth/refresh` once and retries. Don't call `fetch` to the API directly.
- **Forms:** react-hook-form + zod.
- **Styling:** Tailwind utilities, `cn()` from `lib/utils.ts`. Custom CSS only in `app/globals.css`.
- **Amounts:** fiat from the API is integer **cents**.
- **Env vars:** only `NEXT_PUBLIC_*` values (see `.env-example`). They are inlined at **build time**,
  so a new value means a new image build (Docker build args), not a pod restart.
  Server secrets never belong in this repo.

## Auth flow

1. Email/password: `POST /auth/login`. Google: `useGoogleLogin` → `POST /auth/google` with the Google token.
2. The API sets `access_token` and `refresh_token` as `HttpOnly` cookies. JS never reads them.
3. If 2FA is on, login returns `{ requires_2fa, challenge_token }`. Finish with `POST /auth/login/2fa`.
4. `useUser` loads `GET /auth/me`. `auth_guard` protects pages. Logout is `POST /auth/logout`.

Cookies are `Secure; SameSite=None`, so production must be HTTPS on both sides. The frontend
origin must also be in the API's `CORS_ALLOWED_ORIGINS`.

## Integrations

- **Stripe deposits** (`wallet/presentation/components/deposit_panel.tsx`):
  1. `POST /payments/deposit/intent` returns a `client_secret`.
  2. The user pays through Stripe Elements and is redirected back to `/wallet`.
  3. `POST /payments/deposit/verify` confirms the payment.

  The backend webhook credits the wallet; the frontend never calls the webhook.
  Call `loadStripe()` at module level only.
- **Market data:**
  - `use_market_stream` keeps one shared WebSocket to `<API>/market/ws` (order book + ticker).
  - Candlesticks come straight from Binance (`lib/binance.ts`; overridable with
    `NEXT_PUBLIC_BINANCE_REST_URL` / `NEXT_PUBLIC_BINANCE_WS_URL`).
- **Crypto deposits:** `GET /wallet/crypto/address/{currency}` returns a per-user address (Tatum on the backend).

## Known gaps

- **These calls hit backend routes that don't exist (404):**
  - Registration OTP: `/auth/verify-email`, `/auth/resend-otp`.
  - Password reset: `/auth/forgot-password`, `/auth/reset-password`.
  - KYC: `/kyc/details` (error swallowed), `/kyc/didit/session`.

  Registration, OTP, password reset and Didit KYC are therefore not working end to end.
- The register/KYC steps keep details, the face snapshot and the **PIN** in `localStorage`.
  The PIN should not be stored client-side.
- `email_verification_page` writes tokens to `localStorage`. That's a legacy path; the API uses cookies.
- Still on mock data, fully or partly: home, asset detail, orders page, withdraw panel, top nav.
- Stray files at the repo root: `q`, `scratch.html`.
