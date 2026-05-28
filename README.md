# SendXpress

**Social commerce for cross-border trade, secured by Stellar escrow.**

SendXpress lets importers discover global suppliers, negotiate through in-app chat, and pay through Soroban smart contract escrow on Stellar — funds are only released when goods arrive, and neither side has to trust the other blindly.

---

## Repositories

| Repo | Description |
|---|---|
| [smartcontract](https://github.com/SendXpressProtocol/smartcontract) | Soroban escrow, marketplace, and reputation contracts (Rust) |
| [backend](https://github.com/SendXpressProtocol/backend) | REST API — Node.js + Express + Supabase |
| [frontend](https://github.com/SendXpressProtocol/frontend) | Web app — Next.js + Tailwind + Freighter |
| [mobile](https://github.com/SendXpressProtocol/mobile) | iOS client — SwiftUI + CryptoKit + Stellar |

---

## How It Works

A buyer finds a supplier on the social feed, opens a chat, agrees on price and terms, and locks XLM into a Soroban escrow contract. The seller sees the funds are secured and ships. The buyer confirms receipt, and the contract releases the funds automatically. If either party raises a dispute, an on-chain arbiter resolves it. Settlement happens on Stellar in under 10 seconds.

```
Buyer locks XLM → Seller ships → Buyer confirms → Contract releases funds
                                       ↓
                               Dispute? → Arbiter resolves on-chain
```

---

## Architecture

```
┌─────────────────────┐     ┌─────────────────────┐
│   iOS App (Swift)   │     │  Web App (Next.js)   │
│                     │     │                      │
│  CryptoKit wallet   │     │  Freighter wallet    │
│  Keychain storage   │     │  Soroban bindings    │
└────────┬────────────┘     └──────────┬───────────┘
         │                             │
         ▼                             ▼
┌─────────────────────────────────────────────────┐
│              Backend API (Node.js)              │
│                                                 │
│   Users · Posts · Listings · Chat · Deals       │
│              Supabase (Postgres)                │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│           Stellar Network (Testnet)             │
│                                                 │
│  ┌─────────────────┐  ┌──────────────────────┐  │
│  │ Escrow Contract │  │ Marketplace Contract │  │
│  │                 │  │                      │  │
│  │ create_deal     │  │ list_product         │  │
│  │ mark_shipped    │  │ delist_product       │  │
│  │ confirm_received│  │ verify_seller        │  │
│  │ cancel_deal     │  └──────────────────────┘  │
│  │ raise_dispute   │  ┌──────────────────────┐  │
│  │ resolve_dispute │  │ Reputation Contract  │  │
│  └─────────────────┘  │                      │  │
│                       │ increment_score      │  │
│                       │ get_reputation       │  │
│                       └──────────────────────┘  │
└─────────────────────────────────────────────────┘
```

---

## Smart Contracts

All contracts are written in Rust using the Soroban SDK, deployed on Stellar testnet.

### Escrow Contract

Manages the full deal lifecycle. Funds are locked in the contract, not held by any party.

| Function | Caller | Description |
|---|---|---|
| `initialize(arbiter)` | Deployer | Set the arbiter address — one-time setup |
| `create_deal(buyer, seller, amount, description, deadline)` | Buyer | Lock tokens, create deal with status `Created` |
| `mark_shipped(seller, deal_id)` | Seller | Transition `Created` → `Shipped` |
| `confirm_received(buyer, deal_id)` | Buyer | Transition `Shipped` → `Confirmed`, release funds, +1 reputation |
| `cancel_deal(buyer, deal_id)` | Buyer | Transition `Created` → `Cancelled`, refund buyer |
| `raise_dispute(caller, deal_id)` | Buyer or Seller | Transition to `Disputed` |
| `resolve_dispute(arbiter, deal_id, refund_buyer)` | Arbiter | Transition `Disputed` → `Resolved`, send funds to winner |
| `get_deal(deal_id)` | Anyone | Read full deal struct |
| `get_reputation(user)` | Anyone | Read completed trade count for a user |

**Deal status flow:**

```
Created ──→ Shipped ──→ Confirmed
   │            │
   │            └──→ Disputed ──→ Resolved
   │
   ├──→ Cancelled
   └──→ Disputed ──→ Resolved
```

### Marketplace Contract

On-chain product listing registry. Core metadata lives on-chain; images and long descriptions are stored in the backend and anchored via a `metadata_hash`.

| Function | Description |
|---|---|
| `list_product(seller, name, category, price, token, stock, moq, metadata_hash)` | Create a listing |
| `delist_product(seller, listing_id)` | Mark a listing inactive |
| `verify_seller(admin, seller)` | Grant verified badge to a seller |
| `get_listing(listing_id)` | Read a listing |

### Reputation Contract

Immutable on-chain trust score. Incremented by the escrow contract on every confirmed deal.

| Function | Description |
|---|---|
| `increment(user)` | Add 1 to user's completed trade count (callable by escrow contract only) |
| `get_reputation(user)` | Read completed trade count |

---

## Backend API

Base URL: `http://localhost:3000/api`

### Users

| Method | Route | Description |
|---|---|---|
| `POST` | `/users` | Create or find user by Stellar wallet address |
| `GET` | `/users/:wallet` | Fetch user profile |
| `PATCH` | `/users/:id/role` | Set buyer or seller role |

### Social Feed

| Method | Route | Description |
|---|---|---|
| `GET` | `/posts` | Fetch posts, newest first |
| `POST` | `/posts` | Create a post |
| `POST` | `/posts/:id/like` | Toggle like |

### Marketplace

| Method | Route | Description |
|---|---|---|
| `GET` | `/listings` | Fetch active listings with filters |
| `POST` | `/listings` | Create a listing (seller only) |
| `GET` | `/listings/:id` | Fetch single listing |

### Chat

| Method | Route | Description |
|---|---|---|
| `GET` | `/chat/conversations` | Fetch conversations for a user |
| `POST` | `/chat/conversations` | Start a conversation |
| `GET` | `/chat/messages` | Fetch messages in a conversation |
| `POST` | `/chat/messages` | Send a message |

### Escrow Deals

| Method | Route | Description |
|---|---|---|
| `POST` | `/deals` | Create a deal |
| `GET` | `/deals` | Fetch deals for a user |
| `POST` | `/deals/:id/ship` | Seller marks shipped |
| `POST` | `/deals/:id/confirm` | Buyer confirms receipt |
| `POST` | `/deals/:id/dispute` | Raise a dispute |
| `POST` | `/deals/:id/cancel` | Buyer cancels before shipment |

### Auth

Wallet signature challenge-response. Issue a nonce, sign it with the Stellar private key, verify on the server.

| Method | Route | Description |
|---|---|---|
| `GET` | `/auth/challenge?wallet=` | Issue a nonce for the wallet to sign |
| `POST` | `/auth/verify` | Verify signed nonce, return wallet address |

---

## Mobile (iOS)

Built with SwiftUI, targeting iOS 17.5+. Zero external dependencies — pure SwiftUI and Apple frameworks.

**Wallet generation on first launch:**

1. `Curve25519.Signing.PrivateKey()` generates an Ed25519 keypair via Apple CryptoKit
2. Keys are encoded to Stellar StrKey format (`G...` public, `S...` secret)
3. Keys are stored in iOS Keychain with `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`
4. Account is funded via Friendbot (testnet)

The user never sees a seed phrase. The wallet persists across app launches via Keychain.

**Run locally:**

```bash
git clone https://github.com/SendXpressProtocol/mobile.git
cd mobile
open SendXpress.xcodeproj
# Select iPhone simulator → Cmd+R
```

---

## Getting Started (Local Development)

### 1. Smart Contracts

```bash
git clone https://github.com/SendXpressProtocol/smartcontract.git
cd smartcontract

# Prerequisites: Rust stable + wasm32 target + Soroban CLI
rustup target add wasm32-unknown-unknown

# Build
soroban contract build

# Test
cargo test

# Deploy to testnet
chmod +x scripts/deploy.sh
./scripts/deploy.sh testnet
```

### 2. Backend

```bash
git clone https://github.com/SendXpressProtocol/backend.git
cd backend
npm install
cp .env.example .env
# Fill in SUPABASE_URL, SUPABASE_KEY, STELLAR_HORIZON, ESCROW_SECRET_KEY
npm run dev
```

### 3. Frontend

```bash
git clone https://github.com/SendXpressProtocol/frontend.git
cd frontend
npm install
cp .env.example .env
npm run dev
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Smart contracts | Rust, Soroban SDK 21.7, Stellar testnet |
| Backend | Node.js 20, Express 4, Supabase (Postgres + Realtime) |
| Frontend | Next.js 13, TypeScript, Tailwind CSS, Freighter wallet |
| iOS | Swift 5.9, SwiftUI 5, Apple CryptoKit, iOS Keychain |
| Blockchain | Stellar (Horizon API, Soroban, XLM) |

---

## Contributing

All four repositories are open source and accepting contributions. See the `CONTRIBUTING.md` in each repo for setup instructions.

Areas where help is most needed:

- Completing direct Stellar transaction signing from the iOS client to deployed contracts
- Soroban testnet deployment and contract interaction
- Stellar SDK integration in Swift
- Frontend Soroban contract bindings

---

## License

MIT — all repositories.
