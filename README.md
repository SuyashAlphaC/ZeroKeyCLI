<p align="center">
  <img src="https://img.shields.io/badge/ZeroKey-AdShell_Protocol-10b981?style=for-the-badge&logo=ethereum&logoColor=white" alt="ZeroKey" />
</p>

<h1 align="center">ZeroKey — AdShell Protocol</h1>

<p align="center">
  <strong>Trade 5 seconds of attention for unlimited AI. No wallet. No subscription. No friction.</strong>
</p>

<p align="center">
  <a href="https://docs.monad.xyz"><img alt="Monad" src="https://img.shields.io/badge/Chain-Monad_Testnet-7c3aed?style=flat-square" /></a>
  <a href="https://docs.cdp.coinbase.com/x402/welcome"><img alt="x402" src="https://img.shields.io/badge/Payments-x402_Protocol-3b82f6?style=flat-square" /></a>
  <img alt="Solidity" src="https://img.shields.io/badge/Contracts-Solidity_0.8.24-363636?style=flat-square&logo=solidity" />
  <img alt="TypeScript" src="https://img.shields.io/badge/Backend-TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white" />
  <img alt="Next.js" src="https://img.shields.io/badge/Dashboard-Next.js_16-000?style=flat-square&logo=next.js" />
</p>

---

## What Is ZeroKey?

ZeroKey is an **attention-economy protocol** that makes premium AI (GPT-4, Claude) completely free for developers. Users watch a 5-second ASCII ad in their terminal, earn $0.001 USDC on Monad, and that micropayment instantly covers one AI API call — settled on-chain in under a second via the x402 payment protocol.

**This is AdSense for the terminal, rebuilt with Web3 payment rails.**

```
 ADVERTISER                     FREE USER                     AI API
      │                              │                           │
      │  Deposit USDC → AdPool.sol   │                           │
      │──────────────────────────►   │                           │
      │                              │                           │
      │                    ASCII Ad renders in CLI               │
      │               ⚡ +0.001 USDC (Monad, ~0.4s)              │
      │                              │                           │
      │                              │   x402 payment (auto)     │
      │                              │   💸 -0.001 USDC          │
      │                              │──────────────────────────►│
      │                              │                           │
      │                              │◄──────────────────────────│
      │                              │      AI response          │
```

> **One ad view = one free AI call.** Monad's 1-second finality makes this loop feel instant.

---

## Why Monad?

Each AI interaction generates **two on-chain transactions** — an impression claim and an API payment. This is only viable on a chain where gas is negligible and settlement is sub-second.

| Chain | TPS | Finality | Gas / Transfer | Viable? |
|-------|-----|----------|----------------|---------|
| Ethereum L1 | ~15 | ~12s | ~$0.50 | ❌ Gas > payout |
| Arbitrum / Optimism | ~2,000 | ~2s | ~$0.01 | ❌ Gas > payout |
| Base | ~2,000 | ~2s | ~$0.001 | ⚠️ Marginal |
| **Monad** | **10,000** | **~0.4s** | **~$0.0001** | **✅ Perfect** |

---

## Repository Structure

```
ZeroKey/
├── contracts/           # Foundry — 4 Solidity contracts on Monad Testnet
├── adshell-proxy/       # Bun/Hono backend — ad serving, x402 payments, AI proxy
└── ZeroKey_Admin/       # Next.js 16 — admin dashboard with on-chain analytics
```

---

## Smart Contracts (`contracts/`)

Four Solidity contracts deployed on **Monad Testnet** via Foundry.

| Contract | Purpose | Key Functions |
|----------|---------|---------------|
| **AdPool.sol** | USDC escrow + impression payouts | `deposit()`, `withdraw()`, `claimImpression()` |
| **AdRegistry.sol** | On-chain ASCII ad creatives | `submitCreative()`, `approveCreative()`, `getAsciiArt()` |
| **RevenueDistributor.sol** | x402 payment splitting | `distribute()`, `updateSplits()` |
| **ReputationOracle.sol** | Fraud detection + trust scoring | `recordClaim()`, `flagUser()`, `userScore()` |

### Key Features

- **Round-robin advertiser queue** — fair rotation across all funded advertisers
- **Daily budget caps** — advertisers control spend per day
- **Auto-depletion** — depleted advertisers removed from queue automatically
- **Emergency pause** — owner can halt all claims instantly
- **Anti-fraud** — ReputationOracle throttles wallets with suspicious claim patterns

### Deploy

```bash
cd contracts

export DEPLOYER_PRIVATE_KEY=0x...
export ADSHELL_CLAIMER_ADDRESS=0x...  # Sponsor wallet address

./deploy.sh
```

All 16 tests pass:

```bash
forge test
```

### Gas Costs (Monad)

| Operation | Gas | Est. Cost |
|-----------|-----|-----------|
| `deposit()` | ~180K | ~$0.0001 |
| `claimImpression()` | ~300K | ~$0.0002 |
| `submitCreative()` | ~300K+ | ~$0.0002 |
| `distribute()` | ~320K | ~$0.0002 |

---

## AdShell Proxy (`adshell-proxy/`)

Standalone **Bun + Hono** service that connects everything: serves ads, validates impressions, handles x402-gated AI payments, and forwards prompts to OpenAI.

### Two Operating Modes

| Mode | When | How |
|------|------|-----|
| **Direct Transfer (MVP)** | `ADSHELL_ADPOOL_ADDRESS` not set | Sponsor wallet sends USDC directly to users |
| **On-Chain (Production)** | `ADSHELL_ADPOOL_ADDRESS` set | Calls `AdPool.claimImpression()` on-chain |

### API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/health` | Service status, balances, pool stats |
| `GET` | `/ad/current` | Fetch ad creative + claim token |
| `POST` | `/ad/claim` | Validate impression + transfer USDC reward |
| `POST` | `/v1/chat/completions` | x402-gated OpenAI-compatible AI endpoint |
| `GET` | `/pool/stats` | On-chain AdPool analytics |
| `GET` | `/reputation/:address` | User/advertiser reputation score |
| `GET` | `/analytics/public` | Aggregate protocol metrics |
| `GET` | `/admin/ads` | List ads with impression/claim counts |
| `POST` | `/admin/ads` | Create an ad |
| `PATCH` | `/admin/ads/:id` | Update or toggle ad |
| `DELETE` | `/admin/ads/:id` | Soft-delete ad |

### Setup

```bash
cd adshell-proxy
cp .env.example .env
# Fill in: ADSHELL_SPONSOR_PRIVATE_KEY, ADSHELL_PAY_TO, OPENAI_API_KEY
bun install
bun run dev
```

### Architecture Flow

```
User (CLI)
    ↓ GET /ad/current
Proxy → AdRegistry.getCreative() [on-chain]
    ↓ ASCII ad + claim token
User watches ad (5s dwell)
    ↓ POST /ad/claim
Proxy → AdPool.claimImpression() [on-chain USDC transfer]
    ↓ tx hash + credit
User sends prompt
    ↓ POST /v1/chat/completions (with x402 payment)
Proxy → Thirdweb x402 Facilitator on Monad [settles payment]
Proxy → OpenAI API [forwards prompt]
    ↓ streamed AI response
User sees response
```

---

## Admin Dashboard (`ZeroKey_Admin/`)

**Next.js 16** web dashboard for managing the ZeroKey protocol. Built with shadcn/ui, Tailwind CSS, Recharts, and wagmi for on-chain reads.

### Pages

| Route | Description |
|-------|-------------|
| `/dashboard` | Real-time metrics — impressions, pool balance, active advertisers, AI calls, charts |
| `/ads` | CRUD management for ad creatives |
| `/advertisers` | View funded advertisers and their balances |
| `/users` | OpenCode installations and claim history |
| `/contracts` | Deployed contract addresses and on-chain state |
| `/feed` | Live event feed (impressions, claims, payments) |

### Features

- **On-chain reads** via wagmi/viem — reads directly from AdPool, AdRegistry, ReputationOracle
- **Supabase telemetry** — off-chain analytics via Prisma + PostgreSQL
- **RainbowKit** wallet connect for admin actions
- **Dark mode** by default with Geist font
- **Recharts** for impression/hour and USDC flow visualizations

### Setup

```bash
cd ZeroKey_Admin
cp env.example .env
# Fill in: DATABASE_URL, NEXT_PUBLIC_ADPOOL_ADDRESS, etc.
bun install
bun run dev
```

---

## The Economic Loop

```
1. Advertiser deposits 100 USDC → AdPool.sol (Monad)

2. User types prompt in CLI
     → CLI fetches ASCII ad from proxy
     → Ad renders in terminal (5s countdown)

3. After 5s: CLI claims impression
     → Proxy calls AdPool.claimImpression(user)
     → Monad settles in ~0.4s
     → User wallet: +$0.001 USDC

4. CLI auto-pays for AI via x402
     → Signs EIP-712 payment authorization
     → Proxy verifies via Thirdweb Facilitator
     → User wallet: -$0.001 USDC

5. Proxy forwards prompt → OpenAI → streams response

NET RESULT:
  Advertiser: -$0.001 (budget consumed)
  User:        $0.000 (earned $0.001, spent $0.001)
  Protocol:   +$0.001 (covers AI API cost)
  Two Monad txns settled, total time ~3.5s
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Smart Contracts | Solidity 0.8.24, OpenZeppelin, Foundry |
| Backend Proxy | Bun, Hono, Viem, Thirdweb SDK, Prisma |
| Admin Dashboard | Next.js 16, React 19, wagmi, RainbowKit, Recharts, shadcn/ui |
| Database | PostgreSQL (Supabase) via Prisma ORM |
| Blockchain | Monad Testnet (Chain ID: 10143) |
| Payments | x402 protocol via Thirdweb Facilitator |
| Stablecoin | USDC on Monad (`0x534b...43A3`) |

---

## Environment Variables

### `adshell-proxy/.env`

```env
ADSHELL_PROXY_PORT=4021
ADSHELL_RPC_URL=https://testnet-rpc.monad.xyz
ADSHELL_USDC_ADDRESS=0x534b2f3A21130d7a60830c2Df862319e593943A3
ADSHELL_X402_NETWORK=eip155:10143
ADSHELL_FACILITATOR_URL=https://x402-facilitator.molandak.org
ADSHELL_SPONSOR_PRIVATE_KEY=          # Sponsor wallet private key
ADSHELL_PAY_TO=                       # Thirdweb server wallet address
ADSHELL_REWARD_USDC=0.001
OPENAI_API_KEY=                       # OpenAI API key
ADSHELL_UPSTREAM_MODEL=gpt-4.1-mini
THIRDWEB_SECRET_KEY=                  # Thirdweb secret key

# On-chain contracts (leave empty for direct-transfer MVP mode)
ADSHELL_ADPOOL_ADDRESS=
ADSHELL_REGISTRY_ADDRESS=
ADSHELL_REPUTATION_ADDRESS=

# Supabase PostgreSQL
DATABASE_URL=
DIRECT_URL=
```

### `contracts/.env`

```env
DEPLOYER_PRIVATE_KEY=0x...
ADSHELL_CLAIMER_ADDRESS=0x...
```

---

## Quick Start

```bash
# 1. Deploy contracts
cd contracts
export DEPLOYER_PRIVATE_KEY=0x...
export ADSHELL_CLAIMER_ADDRESS=0x...
./deploy.sh

# 2. Start the proxy
cd ../adshell-proxy
cp .env.example .env
# Fill in deployed addresses + keys
bun install && bun run dev

# 3. Start the admin dashboard
cd ../ZeroKey_Admin
cp env.example .env
# Fill in database + contract addresses
bun install && bun run dev

# 4. Test
curl http://localhost:4021/health
curl "http://localhost:4021/ad/current?wallet=0x1234&session=test"
```

---

## License

MIT
