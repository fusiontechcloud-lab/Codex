# TrendPulse 1.0 — source workspace

Original-branded, Pump.fun-inspired token discovery and community application for Solana, Ethereum and BNB Smart Chain.

## Workspace
- `apps/web`: React + TypeScript + Vite responsive web UI, wagmi/viem EVM wallet connector and Solana Wallet Adapter integration.
- `apps/mobile`: Flutter Android/iOS application shell and typed API client.
- `apps/api`: Express + TypeScript API, Prisma/PostgreSQL schema, auth middleware, chain registry, quote and transaction orchestration boundaries.
- `packages/shared`: shared chain and API types.
- `docs`: architecture, security, provider setup and runbook.

## Important implementation status
This is a substantial runnable development baseline, not a security-audited or production-ready exchange. It includes real UI source, wallet connection adapters and backend transaction orchestration interfaces. Live swaps require credentials and a supported quote/transaction provider. The included quote adapters deliberately return `501 PROVIDER_NOT_CONFIGURED` until configured. No private key is stored or handled by the backend.

**Do not use mainnet funds until provider integration, transaction simulation, chain/asset verification, rate limits, monitoring and independent security review are complete.** Testnet/devnet first.

## Quick start
1. Install Node.js 20+, pnpm 9+, Flutter stable, Docker.
2. Copy `.env.example` to `.env` and configure database and RPC URLs.
3. Start PostgreSQL: `docker compose up -d postgres`.
4. API:
   ```bash
   cd apps/api
   pnpm install
   pnpm prisma:generate
   pnpm prisma:migrate
   pnpm dev
   ```
5. Web:
   ```bash
   cd apps/web
   pnpm install
   pnpm dev
   ```
6. Mobile:
   ```bash
   cd apps/mobile
   flutter pub get
   flutter run
   ```

Root workspace commands require pnpm:
```bash
pnpm install
pnpm dev:web
pnpm dev:api
```

## Environment
See `.env.example`. Never commit secrets. The web app uses `VITE_` values only for public configuration. Provider secrets belong in the API environment.

## Main routes
- `GET /health`
- `GET /api/v1/chains`
- `GET /api/v1/tokens/trending`
- `GET /api/v1/tokens/:chain/:address`
- `GET /api/v1/quotes?chain=...&from=...&to=...&amount=...`
- `POST /api/v1/transactions/prepare`
- `POST /api/v1/transactions/submit`
- `GET /api/v1/transactions/:id`

`prepare` returns a provider-prepared unsigned payload. Signing happens in the user's wallet. `submit` accepts a signed transaction and broadcasts it through a configured RPC/provider after validation. Production must add provider-specific transaction decoding and simulation before enabling this route.

## Product modules
The UI shell includes Discover, Following, Rankings, Wallet and Profile. The API includes initial token, social and transaction models. Social write endpoints, indexing, notifications, chart ingestion and moderation still need production data providers and operational policies.


## Live trading integration update
The web workspace now includes a live swap panel and server-side provider proxy routes:
- Solana via Jupiter Swap API V2 order/execute.
- Ethereum and BNB Chain via 0x Swap API v2 AllowanceHolder quotes and wallet-side transaction submission.
Set `JUPITER_API_KEY` and `ZEROX_API_KEY` in the API environment. See `docs/LIVE_TRADING.md`.
This is an untested development integration. Mobile live swaps, transaction history/receipt indexing, production simulation and audit are still outstanding. Do not treat it as production-ready.
