<div align="center">

# ⚡ OZI

### Work to Earn — Decentralized Job Marketplace on Bitcoin L2

[![Built on Stacks](https://img.shields.io/badge/Built%20on-Stacks-5546FF?style=flat-square&logo=bitcoin&logoColor=white)](https://stacks.co)
[![Clarity Contracts](https://img.shields.io/badge/Smart%20Contracts-Clarity-E8621A?style=flat-square)](https://clarity-lang.org)
[![Powered by SipFlow](https://img.shields.io/badge/Off--Ramp-SipFlow-0D9488?style=flat-square)](https://sipflow.vercel.app)
[![Frontend](https://img.shields.io/badge/Frontend-Vercel-black?style=flat-square&logo=vercel)](https://ozi-one.vercel.app)
[![Backend](https://img.shields.io/badge/Backend-Render-46E3B7?style=flat-square)](https://render.com)
[![License](https://img.shields.io/badge/License-MIT-94a3b8?style=flat-square)](LICENSE)

**OZI connects clients with skilled artisans through smart contract escrow — payments settle instantly, withdraw directly to a Nigerian bank account. Zero Web3 knowledge required.**

[**Live App →**](https://ozi-one.vercel.app) &nbsp;·&nbsp; [Smart Contracts →](https://github.com/Ansell-OK/ozi-contracts) &nbsp;·&nbsp; [How It Works](#how-it-works) &nbsp;·&nbsp; [Screenshots](#screenshots) &nbsp;·&nbsp; [Tech Stack](#tech-stack) &nbsp;·&nbsp; [Contracts](#smart-contracts) &nbsp;·&nbsp; [Roadmap](#roadmap)

</div>

---

## Overview

OZI is a Work-to-Earn decentralized job marketplace built on [Stacks](https://stacks.co) — Bitcoin's smart contract layer. It serves two audiences:

**Clients** — businesses and project owners who need verified global talent with cryptographic payment guarantees, not a 20% platform fee and a support ticket when something goes wrong.

**Artisans** — skilled workers in emerging markets who are great at their craft and deserve to be paid fairly, instantly, and in a currency they can actually spend.

Every payment flows through a Clarity escrow contract on Stacks. When both parties confirm a job is complete, funds release immediately. Artisans withdraw directly to their Nigerian bank account — powered by [SipFlow](https://sipflow.vercel.app) — without ever needing to understand what a blockchain is.

> OZI generates productive, non-speculative transaction volume on Bitcoin L2. Every on-chain event is anchored to a real job completed by a real person.

---

## How It Works

```
Client posts job  ──►  Artisan submits proposal
                  ──►  Client hires ──► USDCx locked in ozi-escrow.clar
                  ──►  Artisan completes work
                  ──►  Both confirm ──► 88% released to artisan, 12% platform fee
                  ──►  Artisan taps "Withdraw Funds"
                  ──►  SipFlow: USDCx → live NGN rate → GTBank / Access / Opay
```

### What users see vs. what happens on-chain

| What the user sees | What actually happens |
|---|---|
| `"Post a job with $50 budget"` | Client funds `ozi-escrow.clar` with USDCx on Stacks |
| `"Job Secured ✓"` | `create-escrow` called on Clarity contract; tx ID stored |
| `"Release Funds"` | `release-funds` executes `ft-transfer?` — 88% to artisan |
| `"Withdraw to Bank"` | OZI → SipFlow → Stacks TX → NGN bank transfer via Paystack |
| `"Balance: $5,000.00"` | Hiro API query to escrow contract, formatted as USD |
| `"Silver Artisan ⭐ 5.0"` | ARS computed, `ozi-reputation.clar` anchored on-chain |

---

## Screenshots

### Auth & Dashboards

<table>
  <tr>
    <td align="center">
      <img src="./docs/images/06-login.jpeg" width="180"/><br/>
      <sub>Login</sub>
    </td>
    <td align="center">
      <img src="./docs/images/02-artisan-dashboard.jpeg" width="180"/><br/>
      <sub>Artisan Dashboard</sub>
    </td>
    <td align="center">
      <img src="./docs/images/16-client-dashboard.jpeg" width="180"/><br/>
      <sub>Client Dashboard</sub>
    </td>
  </tr>
</table>

### Jobs & Proposals

<table>
  <tr>
    <td align="center">
      <img src="./docs/images/01-job-search.jpeg" width="180"/><br/>
      <sub>Job Discovery</sub>
    </td>
    <td align="center">
      <img src="./docs/images/14-post-job.jpeg" width="180"/><br/>
      <sub>Post a Job</sub>
    </td>
    <td align="center">
      <img src="./docs/images/15-job-detail-proposals.jpeg" width="180"/><br/>
      <sub>Job Detail & Proposals</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./docs/images/03-job-detail-completed.jpeg" width="180"/><br/>
      <sub>Completed Job</sub>
    </td>
    <td align="center">
      <img src="./docs/images/18-artisan-profile.jpeg" width="180"/><br/>
      <sub>Artisan Profile</sub>
    </td>
    <td align="center">
      <img src="./docs/images/13-client-profile.jpeg" width="180"/><br/>
      <sub>Client Profile</sub>
    </td>
  </tr>
</table>

### Messaging & Notifications

<table>
  <tr>
    <td align="center">
      <img src="./docs/images/04-messaging.jpeg" width="180"/><br/>
      <sub>Job-Linked Messaging</sub>
    </td>
    <td align="center">
      <img src="./docs/images/05-notifications.jpeg" width="180"/><br/>
      <sub>Notifications</sub>
    </td>
  </tr>
</table>

### Earnings, Withdrawal & SipFlow Off-Ramp

<table>
  <tr>
    <td align="center">
      <img src="./docs/images/09-earnings.jpeg" width="180"/><br/>
      <sub>Earnings & Balance</sub>
    </td>
    <td align="center">
      <img src="./docs/images/10-withdraw-form.jpeg" width="180"/><br/>
      <sub>Withdraw Funds</sub>
    </td>
    <td align="center">
      <img src="./docs/images/11-withdraw-confirm.jpeg" width="180"/><br/>
      <sub>Confirm Withdrawal</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./docs/images/17-withdraw-success.jpeg" width="180"/><br/>
      <sub>Withdrawal Initiated</sub>
    </td>
    <td align="center">
      <img src="./docs/images/07-settings-bank.jpeg" width="180"/><br/>
      <sub>Bank Account Settings</sub>
    </td>
    <td align="center">
      <img src="./docs/images/08-settings-wallet.jpeg" width="180"/><br/>
      <sub>Wallet Connect</sub>
    </td>
  </tr>
</table>

### OZI Smart Wallet — Bitflow DEX

<table>
  <tr>
    <td align="center">
      <img src="./docs/images/12-smart-wallet-bitflow.jpeg" width="180"/><br/>
      <sub>DEX Swaps via Bitflow</sub>
    </td>
  </tr>
</table>

---

## Tech Stack

### Frontend — `ozi-frontend`

| Layer | Detail |
|---|---|
| Hosting | Vercel |
| Framework | React 18, Vite, TypeScript |
| Styling | Tailwind CSS, Lucide React |
| Routing / Animation | React Router DOM, Framer Motion |
| Blockchain | `@stacks/connect` (Leather / Xverse), `x402-stacks` (auto-wallet), `@stacks/transactions` |
| Auth | Dual JWT interceptors — silent refresh, failed requests auto-retried |

### Backend — `ozi-backend`

| Layer | Detail |
|---|---|
| Hosting | Render |
| Framework | Python 3, Django 5.2, Django REST Framework |
| Database | PostgreSQL (production), SQLite (local) |
| Auth | SimpleJWT (15-min access / 7-day refresh), secp256k1 wallet signature verification |
| API Docs | `drf-spectacular` → OpenAPI / Swagger UI at `/api/docs/` |

### Web3 & Infrastructure

| | |
|---|---|
| Off-Ramp | SipFlow — USDCx → NGN direct bank deposit via Paystack name verification |
| Smart Contracts | Clarity on Stacks Testnet — `ozi-escrow.clar` + `ozi-reputation.clar` |
| Contract Testing | Clarinet SDK + Vitest — `ozi-escrow.test.ts`, `ozi-reputation.test.ts` |
| Auto-Wallet | `x402-stacks` — custodial Stacks wallet generated on signup, bound to Django profile, hydrated into React memory (never localStorage) |

---

## Smart Contracts

Both contracts are live on **Stacks Testnet**.

### `ozi-escrow.clar`
[View on Hiro Explorer ↗](https://explorer.hiro.so/txid/0x04769d31c92a7ec6a3f6d2de62ca0f23b0989e20134520e41ec52e11ebf5890e?chain=testnet)

```clarity
(create-escrow    (job-id uint) (artisan principal) (amount uint))
(release-funds    (job-id uint))           ;; 88% artisan / 12% platform
(raise-dispute    (job-id uint))           ;; Freezes all funds
(resolve-dispute  (job-id uint) (resolution uint))  ;; Platform principal only
```

- Accepts **USDCx (SIP-10)** via `ft-transfer?`
- Fee split: **88% artisan / 12% platform** — hard-coded, immutable
- **72-hour auto-release** to artisan on client non-response
- Dispute freeze: neither party withdraws until `resolve-dispute` is called by platform

### `ozi-reputation.clar`
[View on Hiro Explorer ↗](https://explorer.hiro.so/txid/0x10a7b0ad1fd0bfecb56abb111dbd1cb6564e8a263ac9295b7a77c709da9df984?chain=testnet)

```clarity
(update-reputation  (user principal) (score-hash (buff 32)) (tier uint) (jobs uint))
(get-reputation     (user principal))   ;; Public read — composable with any dApp
```

- `score-hash` = SHA-256 of full reputation JSON anchored to IPFS
- Only callable by **platform principal** — prevents score manipulation
- **Public read**: any Stacks dApp can query a verified user tier

### Reputation Tiers

| Tier | Requirements |
|---|---|
| 🥉 Bronze | Default on signup |
| 🥈 Silver | Score 3.5+, 5+ jobs |
| 🥇 Gold | Score 4.5+, 20+ jobs, dispute-free streak |
| 💎 Platinum | Score 4.7+, 50+ jobs |
| 👑 Elite | Score 4.8+, 100+ jobs |

---

## What's Built

**Authentication & Roles** — Dual login (email/password + Stacks wallet signature). Role-based routing for Client and Artisan. JWT silent refresh. `x402-stacks` auto-wallet on signup, keys bound to Django profile, never exposed to localStorage.

**Jobs Marketplace** — Full CRUD job posting with USDCx budget. Artisan proposal submissions with bid + cover letter. Job feed with search, category, and budget filters. Hire & Secure flow triggers Stacks wallet connection and locks funds in escrow. Submit Work / Release Funds advances job through contract logic.

**Messaging & Inbox** — Private job-linked chat rooms keyed by `job_id`. Global inbox with full thread history. Auto-dispatch system intro message on client hire.

**Reputation & Ratings** — ARS (Artisan) and CRS (Client) scores computed from completion speed, cancellation rate, and dispute history. Mutual post-job star ratings and written reviews. Live public profiles dynamically aggregate all stats.

**SipFlow Off-Ramp** — Nigerian bank account registration with live Paystack name verification. Withdrawal flow checks live USD/NGN rate, routes USDCx to registered bank account, OZI auto-wallet, or self-custodial wallet.

**OZI Smart Wallet** — Bitflow DEX swaps (USDCx ↔ STX) live inside the wallet UI. StackingDAO liquid staking integration in progress.

**Notifications** — 15 tracked event types. Unread count badge on desktop and mobile navbars. Full notifications center with mark-all-read.

**Security** — URL manipulation protection (artisans blocked from other users' private job data). Python AST operator precedence fix resolving recursive profile data leak. OpenAPI schema with live Swagger UI.

---

## Ecosystem

| Integration | Role | Status |
|---|---|---|
| [x402-Stacks](https://www.stacksx402.com/) | Auto-wallet generation, invisible Web3 onboarding | ✅ Live |
| [SipFlow](https://sipflow.vercel.app) | USDCx → Naira off-ramp via Paystack | ✅ Live |
| [Hiro Platform](https://hiro.so) | Contract monitoring, Explorer links | ✅ Live |
| [Leather](https://leather.io) / [Xverse](https://xverse.app) | Self-custody wallet connect | ✅ Live |
| [Bitflow](https://bitflow.finance) | DEX swaps inside OZI Wallet | ✅ Live |
| [StackingDAO](https://stackingdao.com) | Liquid staking — yield on idle earnings | 🔜 In Progress |

---

## Roadmap

| Phase | Milestone | Status |
|---|---|---|
| Testnet | Contracts deployed, MVP end-to-end functional | ✅ Done |
| Audit | Independent security review of `ozi-escrow.clar` — hard gate before mainnet | 🔜 Next |
| SipFlow Prod | Production NGN withdrawal on mainnet | 🔜 Next |
| Mainnet | Stacks mainnet deployment, public beta | 🔜 Upcoming |
| StackingDAO | Liquid staking inside OZI Wallet | 🔜 Upcoming |

---



## Revenue Model

OZI is self-sustaining from the first settled job — no token emissions, no runway cliff.

| Fee | Who Pays | Rate |
|---|---|---|
| Platform fee | Artisan | 6% of job value |
| Platform fee | Client | 6% of job value |
| **Artisan receives** | — | **88% of agreed price** |

---

<div align="center">

**[ozi-one.vercel.app](https://ozi-one.vercel.app) &nbsp;·&nbsp; [Smart Contracts](https://github.com/Ansell-OK/ozi-contracts)**

*Built on Stacks · Powered by x402-Stacks & SipFlow*

**Work to Earn.**

</div>
