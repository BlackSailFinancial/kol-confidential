# kol-confidential
KOL CONFIDENTIAL // Matrix-style terminal for pump.fun KOL intelligence. Top 20 board, top 5 highlighted in pink, 3 free Confidential File looks.

**Status: PROVISIONAL.** Automated risk flags for consumer protection — not accusations and not trading signals.

## Layout
- `index.html` — Matrix terminal UI. Reads only the sanitized `data/board.json` (or `/api/board` when served by the Node server). Contains no scoring logic.
- `data/board.json` — sanitized public board: rank, handle, cents kept (null until holder records exist), Trust Score (UNRANKED until holder records exist), and four risk-flag badges per row (Cabal Pre-Screen, Rug Rate, Identity, Disclosure).
- `src/server/` — server-side pipeline (kept out of this public repo; see below):
  - `cabalPreScreen.mjs` — Stage 1 forward cabal pre-screen (repeat-mint concentration, coordinated cross-KOL timing, wallet-cluster overlap via the existing `/workspace/qfi/pfun/wallets` map and a subprocess bridge to `cluster_map.py` / `intel.py`).
  - `kcGate.mjs` — Stage 2 audited Trust Engine plus rug-rate, identity-consistency, and position-disclosure risk flags.
  - `buildBoard.mjs` — pulls live public data, runs Stage 1 then Stage 2, writes sanitized `data/board.json`.
  - `server.mjs` — zero-dependency Node server: `/`, `/api/board`, `POST /api/refresh`.

## Live data source
DexScreener public API (`token-boosts/top/v1`, `token-profiles/latest/v1`, `tokens/v1/solana/...`) is the live feed: all returned HTTP 200 JSON. `frontend-api.pump.fun` returned HTTP 530 (Cloudflare error 1016). `frontend-api-v3.pump.fun/coins/currently-live` returned 200 and is used as a secondary tape; `callout/list/{wallet}` returned 403, so per-KOL call histories are not available yet and history-based checks stay UNSCREENED.

## Run locally (server files present)
```
node src/server/buildBoard.mjs
PORT=8787 node src/server/server.mjs
```
