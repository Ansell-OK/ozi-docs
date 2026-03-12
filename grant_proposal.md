# OZI — Grant Proposal
## Stacks Ecosystem Fund · Decentralized Work-to-Earn on Bitcoin L2

[![Built on Stacks](https://img.shields.io/badge/Built%20on-Stacks-5546FF?style=flat-square&logo=bitcoin&logoColor=white)](https://stacks.co)
[![Live App](https://img.shields.io/badge/Live%20App-ozi--one.vercel.app-E8621A?style=flat-square)](https://ozi-one.vercel.app)
[![Smart Contracts](https://img.shields.io/badge/Contracts-Testnet%20Live-16a34a?style=flat-square)](https://github.com/Ansell-OK/ozi-contracts)
[![Category](https://img.shields.io/badge/Category-Wallets%20%2F%20Payments%20%2F%20On--Off%20Ramps-0D9488?style=flat-square)]()

---

| | |
|---|---|
| **Requested Amount** | $4,500 |
| **Grant Period** | 6 months |
| **Category** | Wallets, Payments, On/Off Ramps |
| **Target Users (Year 1)** | 500+ |
| **Platform Fee** | 12% total (6% artisan + 6% client) |
| **Live App** | [ozi-one.vercel.app](https://ozi-one.vercel.app) |
| **Smart Contracts** | [github.com/Ansell-OK/ozi-contracts](https://github.com/Ansell-OK/ozi-contracts) |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [The Problem](#2-the-problem)
3. [The Solution](#3-the-solution)
4. [Product — How It Works](#4-product--how-it-works)
5. [Smart Contracts](#5-smart-contracts)
6. [x402-Stacks: Invisible Web3 Onboarding](#6-x402-stacks-invisible-web3-onboarding)
7. [SipFlow: The Naira Off-Ramp](#7-sipflow-the-naira-off-ramp)
8. [Dual Reputation System](#8-dual-reputation-system)
9. [Why Stacks](#9-why-stacks)
10. [Current MVP Status](#10-current-mvp-status)
11. [Stacks Ecosystem Integrations](#11-stacks-ecosystem-integrations)
12. [Revenue Model](#12-revenue-model)
13. [Dispute Resolution](#13-dispute-resolution)
14. [Compliance & Risk](#14-compliance--risk)
15. [Development Timeline](#15-development-timeline)
16. [Budget](#16-budget)
17. [Post-Grant Goals](#17-post-grant-goals)
18. [Sustainability](#18-sustainability)

---

## 1. Executive Summary

The global freelance economy is worth over $1.5 trillion, yet the skilled workers driving it — artisans, developers, designers, and tradespeople in emerging markets — are systematically underserved. They pay 20%+ in platform fees to Upwork and Fiverr, receive payments weeks late, and watch their earnings erode against volatile local currencies with no reliable access to global financial rails.

**OZI is the answer.**

OZI is a decentralized Work-to-Earn marketplace built on Stacks — Bitcoin's smart contract layer — that connects global clients with skilled artisans through cryptographically enforced escrow contracts, a dual reputation system anchored on-chain, and a seamless fiat off-ramp that settles earnings directly to a Nigerian bank account in Naira. No crypto exchange required. No seed phrase required. Zero Web3 knowledge required.

> **This is not speculative DeFi. This is infrastructure for real work, real people, and real economic impact — built on Bitcoin.**

OZI brings non-speculative, productive utility to Bitcoin L2. Every transaction is anchored to a completed job. Every reputation score is earned through work, not tokens.

---

## 2. The Problem

| Pain Point | Detail |
|---|---|
| **High fees** | Upwork charges 20%. Fiverr charges 20%. Artisans in emerging markets absorb the full cost. |
| **Slow payments** | 7–14 day settlement windows destroy cash flow for workers living paycheck to paycheck. |
| **No trustless dispute mechanism** | Platforms are judge, jury, and executioner. Artisans rarely win. |
| **Crypto is inaccessible** | Wallet setup, seed phrases, gas fees, and exchange accounts are dealbreakers for most. |
| **The last mile problem** | Workers earn in tokens they cannot spend. Crypto has no fiat exit for emerging markets. |
| **No portable reputation** | A 5-star track record on one platform is worth nothing on another. |

---

## 3. The Solution

| OZI | vs. Status Quo |
|---|---|
| **12% total fee** (6% artisan + 6% client) | 20%+ on Upwork / Fiverr |
| **Instant settlement** on job completion | 7–14 day holds |
| **Clarity escrow** — funds locked by code, not trust | Platform holds all funds and decides disputes |
| **Work to Earn** — reputation earned through jobs | Airdrop farming, speculation |
| **SipFlow off-ramp** — Naira to GTBank in 1–2 days | No fiat exit for emerging market workers |
| **x402-Stacks** — Web2 onboarding, Web3 rails | Seed phrases and wallet extensions |

---

## 4. Product — How It Works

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

### Screenshots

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
      <img src="./docs/images/04-messaging.jpeg" width="180"/><br/>
      <sub>Job-Linked Messaging</sub>
    </td>
  </tr>
</table>

### Full Job Flow (Both Sides)

| Step | Client Flow | Artisan Flow |
|---|---|---|
| 1 | Posts job with title, budget (USDCx), location, scope | Browses open jobs filtered by category + location |
| 2 | OZI matches artisans by ARS tier + proximity | Submits proposal with bid price and cover letter |
| 3 | Reviews proposals, selects artisan | Receives hire notification, job begins |
| 4 | Funds escrow — USDCx locked in `ozi-escrow.clar` | Completes job, submits deliverables in-app |
| 5 | Reviews deliverables, releases funds | 88% USDCx lands in artisan wallet instantly |
| 6 | Rates artisan (1–5 stars + review) | Rates client, taps "Withdraw to Bank" |
| 7 | CRS score updated on-chain | Naira arrives in bank account via SipFlow |

---

## 5. Smart Contracts

Both contracts are live on **Stacks Testnet**.

### `ozi-escrow.clar`
> [View on Hiro Explorer ↗](https://explorer.hiro.so/txid/0x04769d31c92a7ec6a3f6d2de62ca0f23b0989e20134520e41ec52e11ebf5890e?chain=testnet)

```clarity
(create-escrow    (job-id uint) (artisan principal) (amount uint))
(release-funds    (job-id uint))           ;; 88% artisan / 12% platform
(raise-dispute    (job-id uint))           ;; Freezes all funds
(resolve-dispute  (job-id uint) (resolution uint))  ;; Platform principal only
```

- Accepts **USDCx (SIP-10)** via `ft-transfer?`
- Fee split: **88% artisan / 12% platform** — hard-coded, immutable
- **72-hour auto-release** to artisan on client non-response
- Dispute freeze: neither party withdraws until `resolve-dispute` is called by platform principal
- Tested with full Clarinet + Vitest suite: `ozi-escrow.test.ts`

### `ozi-reputation.clar`
> [View on Hiro Explorer ↗](https://explorer.hiro.so/txid/0x10a7b0ad1fd0bfecb56abb111dbd1cb6564e8a263ac9295b7a77c709da9df984?chain=testnet)

```clarity
(update-reputation  (user principal) (score-hash (buff 32)) (tier uint) (jobs uint))
(get-reputation     (user principal))   ;; Public read — composable with any dApp
```

- `score-hash` = SHA-256 of full reputation JSON anchored to IPFS
- Only callable by **platform principal** — prevents score manipulation
- **Public read**: any Stacks dApp can query a verified user tier
- Anti-sybil: scores only update on escrow settlement events — not self-reported

> **Security Note:** A full independent security audit of `ozi-escrow.clar` is the **first deliverable** of the grant period and a hard gate before mainnet deployment.

---

## 6. x402-Stacks: Invisible Web3 Onboarding

The single biggest barrier to Web3 freelance adoption is not regulation or liquidity — it is the onboarding experience. Seed phrases, wallet extensions, faucets, gas fees: these are dealbreakers for the graphic designer in Ibadan who just wants to get paid for their work.

OZI solves this entirely through its integration with **x402-Stacks**.

| Layer | What Users See | What x402-Stacks Does |
|---|---|---|
| Sign Up | Email address + password | Silently generates a custodial Stacks wallet and keypair |
| Job Funded | "Job secured for $50" | Calls `create-escrow` from user's custodial wallet |
| Payment Released | "Payment of $44 sent!" | Executes `ft-transfer?` for USDCx to artisan wallet |
| Withdraw | "Naira sent to GTBank" | Signs wallet sweep, routes USDCx to SipFlow |
| Power Users | "Connect Wallet" in Settings | Leather / Xverse self-custody replaces custodial wallet |

<table>
  <tr>
    <td align="center">
      <img src="./docs/images/08-settings-wallet.jpeg" width="200"/><br/>
      <sub>Wallet Connect — Web3 is optional, not required</sub>
    </td>
  </tr>
</table>

OZI can onboard a non-crypto user in under 60 seconds with zero Web3 knowledge — while guaranteeing full on-chain infrastructure, USDCx receipt capability, and a path to self-custody at any time. **The Web3 rails are real; they are simply invisible.**

---

## 7. SipFlow: The Naira Off-Ramp

The "last mile" problem has killed every previous attempt at a crypto gig economy: workers earn in tokens they cannot spend. OZI solves this permanently through a deep integration with **SipFlow** — a fiat ramp purpose-built for Stacks SIP-10 tokens.

### Off-Ramp Flow

| Step | Action | Layer |
|---|---|---|
| 1 | Artisan taps "Withdraw to Bank" | OZI React frontend |
| 2 | OZI displays live USDCx → NGN rate | SipFlow Rate Oracle (Binance P2P + CBN weighted avg) |
| 3 | Artisan confirms amount and bank account | OZI Django backend → SipFlow API |
| 4 | USDCx swept from artisan wallet to SipFlow | x402-Stacks signs tx on Stacks mainnet |
| 5 | SipFlow confirms 6-block Stacks finality | Hiro API + SipFlow blockchain listener |
| 6 | SipFlow initiates Naira bank transfer | Paystack Transfers (primary) / Flutterwave (fallback) |
| 7 | Artisan receives Naira | Nigerian interbank NIP system |
| 8 | OZI pushes settlement notification | SipFlow webhook → OZI → push notification |

**Target settlement: 1–2 business days (MVP). v2 target: under 30 minutes via pre-funded liquidity pools.**

Supported destinations: GTBank, Access, UBA, Zenith, Opay, PalmPay, Kuda, Moniepoint.

### Screenshots

<table>
  <tr>
    <td align="center">
      <img src="./docs/images/09-earnings.jpeg" width="180"/><br/>
      <sub>Earnings & Balance</sub>
    </td>
    <td align="center">
      <img src="./docs/images/10-withdraw-form.jpeg" width="180"/><br/>
      <sub>Withdraw — Select Destination</sub>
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
  </tr>
</table>

---

## 8. Dual Reputation System

OZI's reputation architecture is one of its most strategically significant features. By anchoring reputation to Stacks via `ozi-reputation.clar`, artisan track records become portable, immutable, and composable — usable by any future dApp in the ecosystem that chooses to read the contract.

### Artisan Reputation Score (ARS)

```
ARS = rating_avg (40%) + completion_rate (30%) + dispute_record (20%) + volume (10%)
```

### Client Reliability Score (CRS)

```
CRS = escrow_funding_speed (35%) + cancellation_rate (30%) + dispute_abuse (25%) + confirmation_timeliness (10%)
```

### Reputation Tiers

| Tier | Requirements | Privileges |
|---|---|---|
| 🥉 Bronze | Default on signup | Access to all open jobs |
| 🥈 Silver | Score 3.5+, 5+ jobs | Boosted placement in search |
| 🥇 Gold | Score 4.5+, 20+ jobs, dispute-free streak | Priority proposal visibility, fee rebate |
| 💎 Platinum | Score 4.7+, 50+ jobs, <2% dispute loss | Featured profiles, enterprise client access |
| 👑 Elite | Score 4.8+, 100+ jobs, near-zero disputes | Seasonal revenue share, governance credits (future) |

> **Composability:** Because tier data lives in `ozi-reputation.clar` on Stacks mainnet, any future protocol — a lending dApp, an insurance pool, a DAO — can read an OZI user's verified work history. **Reputation becomes a financial primitive.**

<table>
  <tr>
    <td align="center">
      <img src="./docs/images/18-artisan-profile.jpeg" width="200"/><br/>
      <sub>Artisan Profile — Silver Tier, 5.0 rating, 1 job completed</sub>
    </td>
    <td align="center">
      <img src="./docs/images/05-notifications.jpeg" width="200"/><br/>
      <sub>Notifications — Job Completed, Proposal Approved</sub>
    </td>
  </tr>
</table>

---

## 9. Why Stacks

Stacks is Bitcoin's smart contract layer — which means every escrow OZI settles is ultimately anchored to the most secure, most trusted financial network ever built.

**Clarity** — Stacks' native contract language — is decidable by design. There are no hidden execution paths, no reentrancy attacks, no surprises. This is exactly what you need when real people's wages are sitting in a contract.

**USDCx** (SIP-10 stablecoin on Stacks) gives OZI a stable payment rail that protects artisans from crypto volatility without requiring them to touch Bitcoin directly.

OZI doesn't need speculation — it needs trust, stability, and finality. Stacks provides all three.

| Property | Why It Matters for OZI |
|---|---|
| Clarity decidability | No reentrancy attacks, fully auditable escrow logic |
| Bitcoin finality | Every settled job anchored to Bitcoin via Proof-of-Transfer |
| USDCx (SIP-10) | Stable payment rail — artisan earnings don't lose value overnight |
| x402-Stacks | Invisible Web3 onboarding for non-crypto users |
| Growing ecosystem | Hiro, Leather, Xverse, Bitflow, StackingDAO — composable from day one |

---

## 10. Current MVP Status

> **OZI is not a whitepaper.** The core MVP is functional end-to-end on testnet. The grant period is for auditing, production hardening, SipFlow finalization, and launch — not greenfield development.

| Component | Status | Details |
|---|---|---|
| Django REST API | ✅ Complete | Users, jobs, proposals, escrow management, reputation, dispute endpoints |
| React Frontend | ✅ Complete | Job posting, artisan discovery, proposal flow, earnings dashboard, withdrawal UI |
| `ozi-escrow.clar` | ✅ Complete | Clarinet tested — create, fund, release, dispute, resolve — testnet deployed |
| `ozi-reputation.clar` | ✅ Complete | On-chain anchoring live on testnet, IPFS hash integration complete |
| x402-Stacks Auth | ✅ Complete | Email/password signup silently generates custodial Stacks wallet |
| Dual Auth (Wallet) | ✅ Complete | Leather / Xverse wallet signature login working |
| Messaging | ✅ Complete | Job-linked private chat rooms, global inbox, auto-dispatch on hire |
| Notifications | ✅ Complete | 15 event types tracked, unread badges on desktop + mobile |
| SipFlow Integration | 🔄 In Progress | Rate oracle connected — full off-ramp flow pending production API finalization |
| Bitflow Swaps | ✅ Live | DEX swap UI in OZI Smart Wallet (USDCx ↔ STX) |
| Mainnet Deployment | ⏳ Pending | Awaiting audit sign-off — hard gate before mainnet |
| Security Audit | ⏳ Pending | First and highest priority grant deliverable |

---

## 11. Stacks Ecosystem Integrations

OZI is a participant in the Stacks ecosystem — generating real transaction volume and a growing base of users who hold Stacks wallets and earn USDCx through legitimate work.

### Current (Grant Period)

| Integration | Role | Status |
|---|---|---|
| [x402-Stacks](https://www.stacksx402.com/) | Auto-wallet generation, invisible Web3 onboarding | ✅ Live |
| [SipFlow](https://sipflow.vercel.app) | USDCx → Naira off-ramp via Paystack | ✅ Live |
| [Hiro Platform](https://hiro.so) | Contract monitoring, Explorer links, API backbone | ✅ Live |
| [Leather](https://leather.io) / [Xverse](https://xverse.app) | Self-custody wallet connect | ✅ Live |
| [Bitflow](https://bitflow.finance) | DEX swaps (USDCx ↔ STX) inside OZI Wallet | ✅ Live |

### Long-Term Wallet Roadmap

| Protocol | Integration | What OZI Users Gain | Timeline |
|---|---|---|---|
| [StackingDAO](https://stackingdao.com) | Liquid Stacking | Stake idle USDCx earnings for Bitcoin yield via stSTX | Phase 2 (Month 8–10) |
| [ALEX Lab](https://alexgo.io) | DeFi / Yield | Auto-deploy job earnings into ALEX yield vaults | Phase 3 (Month 10–13) |
| [Zest Protocol](https://zestprotocol.com) | Lending / Credit | OZI ARS tier as on-chain credit score → undercollateralized micro-loans | Phase 3 (Month 12–15) |
| [Velar](https://velar.co) | Perp DEX | NGN/USD hedging for artisans managing currency risk | Phase 4 (Month 15+) |
| Bitcoin Ordinals | Digital Credentials | Elite-tier permanent proof-of-work inscription on Bitcoin | Phase 4 (Month 15+) |

> **The Vision:** A Lagos electrician earns USDCx through work, stacks STX yield via StackingDAO, and builds an on-chain credit history that unlocks micro-lending via Zest — all starting from a job completed through OZI. This is the Bitcoin economy working for everyday people.

<table>
  <tr>
    <td align="center">
      <img src="./docs/images/12-smart-wallet-bitflow.jpeg" width="200"/><br/>
      <sub>OZI Smart Wallet — Bitflow DEX Swaps live today</sub>
    </td>
  </tr>
</table>

---

## 12. Revenue Model

OZI is self-sustaining by design. The 12% transaction fee generates revenue from the first settled job — no token emissions, no external funding dependency, no runway cliff.

### Fee Structure

| | |
|---|---|
| **Artisan fee** | 6% of job value |
| **Client fee** | 6% of job value |
| **Artisan receives** | **88% of agreed price** |
| **Platform revenue** | 12% total per settled job |

OZI charges less than Upwork (20%) and Fiverr (20%) while funding dispute resolution, platform operations, and ecosystem incentives. Both parties see full transparency — gross amount, fee, and net payout — before confirming any action.

### Seasonal Performance Cycles

OZI rejects passive token distribution and airdrop farming. A portion of platform revenue is redistributed each 90-day season to users who demonstrably earned it — through completed jobs, strong ratings, and dispute-free track records.

| Reward Category | Criteria | Reward Types |
|---|---|---|
| Top Artisans | Highest volume + ARS score in season | USDCx bonus, fee discount, search boost |
| High-Reliability Clients | On-time escrow funding, no dispute abuse | CRS badge upgrade, priority matching |
| Dispute-Free Streak | 10+ consecutive jobs, zero disputes | Reputation multiplier, early feature access |
| Volume Milestone | First to reach $1K / $5K / $10K lifetime | Elite badge, ambassador status, revenue share pilot |

### Future Revenue Streams

**Near-term:** Boosted job listings, premium verification badge, enterprise bulk posting API.

**Long-term:** OZI governance token (fee discounts, arbitration staking), job completion insurance pool, ecosystem API referral revenue from Bitflow, StackingDAO, and ALEX integrations.

---

## 13. Dispute Resolution

Disputes are inevitable in any marketplace. OZI's architecture resolves the vast majority programmatically, escalates complex cases to trained moderators, and anchors all outcomes in an on-chain contract call.

| Layer | Mechanism | Resolves | Outcome |
|---|---|---|---|
| Layer 1 | Automated rule engine | ~70% of cases — delivery proof checks, timeout detection, mismatch flags | Instant: release or refund per rules |
| Layer 2 | Human moderation queue (48hr SLA) | Complex cases: conflicting evidence, high-value transactions | Partial / full refund / release / penalty |
| Layer 3 *(Future)* | Arbitration pool — token stakers | Cases requiring independent judgment; stakers randomly assigned, slashed for malicious rulings | On-chain majority vote via smart contract |

> **Dispute Fund:** OZI allocates **$2,000** of the requested grant as a Dispute Resolution Reserve — covering manual dispute payouts during the MVP phase before platform fee revenue scales.

---

## 14. Compliance & Risk

**None known.**

Three areas flagged proactively in the spirit of full transparency:

**Regulatory (Fiat Off-Ramp):** Nigeria's crypto-to-fiat landscape is actively evolving under CBN oversight. SipFlow is architected to navigate this, but regulatory shifts affecting P2P crypto settlement in Nigeria remain an operational variable.

**KYC/AML:** Basic KYC verification is in place before any user can post a job or withdraw earnings. A full AML monitoring layer is planned post-grant as volume scales.

**Smart Contract Risk:** `ozi-escrow.clar` has not yet had an independent audit. That audit is the first grant deliverable and a hard gate before mainnet deployment. OZI will not go to mainnet before the audit is complete.

No security incidents, exploits, or hacks have occurred. No sanctioned jurisdictions are being targeted. No complex entity structures.

---

## 15. Development Timeline

| # | Period | Deliverables |
|---|---|---|
| M1 | Month 1 | **Audit & Harden** — Full security audit of `ozi-escrow.clar`. Fix all findings. Load test Django backend for 500 concurrent users with Locust. |
| M2 | Month 2 | **SipFlow Production + Mainnet** — Finalize SipFlow production API. Deploy both contracts to Stacks mainnet. Verify on Stacks Explorer. End-to-end withdrawal test: USDCx → Naira → bank. |
| M3 | Month 3 | **Beta Launch** — Gated access for first 50 vetted artisans + select clients across Nigeria, Ghana, US, Zimbabwe, Kenya. A/B test onboarding UX. Live dispute resolution with real transactions. |
| M4–5 | Months 4–5 | **Growth Sprint** — Public launch. Targeted campaigns in Nigerian and Ghanaian tech communities. Target: 100 artisans onboarded, $10,000+ in escrow volume. |
| M6 | Month 6 | **Iterate + Scale** — Reputation algorithm tuning from empirical data. Scale infrastructure per real load. Publish open-source x402-Stacks UX routing case study. Begin Bitflow wallet integration scoping. |

---

## 16. Budget

**Total Requested: $4,500**

| Category | Amount | Breakdown |
|---|---|---|
| Infrastructure & DevOps | $1,500 | Render / Vercel scaling ($400), PostgreSQL production DB ($200), contract audit tooling ($300), Hiro Platform API ($100), Pinata IPFS ($100), misc dev tools ($400) |
| SipFlow / Ramp Buffers | $1,000 | API integration overhead ($200), transaction fees during beta ($300), initial liquidity buffer for instant payouts ($500) |
| Growth & Marketing | $2,000 | User acquisition — Nigerian + Ghanaian freelance communities ($800), artisan bounty incentives for first 100 verified artisans ($700), demo video production ($300), community moderators and support ($200) |
| **Total** | **$4,500** | Full bootstrap to production-grade mainnet launch with 100+ active users |

> Note: $2,000 of the growth budget doubles as the Dispute Resolution Reserve (see Section 13) — funds not consumed by disputes roll directly into user acquisition.

---

## 17. Post-Grant Goals

| KPI | Target | How We Measure |
|---|---|---|
| Active Users | 500+ registered users (artisans + clients) | Monthly active users in Django admin |
| Escrow Volume | Consistent monthly on-chain volume | Contract events on Stacks Explorer |
| Dispute Rate | < 5% of all jobs end in dispute | Dispute records in OZI analytics |
| Off-Ramp Success Rate | > 98% of withdrawals settled within 2 business days | SipFlow webhook confirmations |
| Open Source Case Study | Published x402-Stacks UX routing case study | GitHub + Stacks blog post with real metrics |
| Ecosystem Integration | Bitflow wallet integration live | OZI Wallet swap feature in production |

---

## 18. Sustainability

OZI is self-sustaining by design. The 12% transaction fee generates revenue from the first settled job — no token emissions, no external funding dependency, no runway cliff. As volume grows, platform fees cover infrastructure, moderation, and development. The grant gets OZI to mainnet with real users; the marketplace funds everything after.

The economic flywheel is simple and self-reinforcing:

**Work → Escrow → Completion → Reputation → Higher Visibility → More Jobs → Platform Revenue → Seasonal Rewards → Ecosystem Retention → Ecosystem Growth**

---

## Links

| | |
|---|---|
| **Live App** | [ozi-one.vercel.app](https://ozi-one.vercel.app) |
| **Smart Contracts Repo** | [github.com/Ansell-OK/ozi-contracts](https://github.com/Ansell-OK/ozi-contracts) |
| **Escrow Contract (Testnet)** | [View on Hiro Explorer](https://explorer.hiro.so/txid/0x04769d31c92a7ec6a3f6d2de62ca0f23b0989e20134520e41ec52e11ebf5890e?chain=testnet) |
| **Reputation Contract (Testnet)** | [View on Hiro Explorer](https://explorer.hiro.so/txid/0x10a7b0ad1fd0bfecb56abb111dbd1cb6564e8a263ac9295b7a77c709da9df984?chain=testnet) |

---

*OZI — Work to Earn — Built on Stacks — Bitcoin's Layer for the Future of Work*