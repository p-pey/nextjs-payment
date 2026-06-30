# Product Plan — Persian Creator Donation & Payment Platform
*(Working codename: **"Hemayat"** / حمایت — "support")*

> A modern, mobile-first, RTL Persian platform for content creators to receive
> fan support (donations) in **Toman + USD**, with a wallet, instant payouts,
> live stream overlays, and analytics. Built to be **better than donofa.com &
> reymit.ir**. Phase 2 expands into a **merchant payment gateway** (ZarinPal-style API).

---

## 1. Executive Summary

| Item | Decision |
|---|---|
| Product type | **Hybrid**: Creator donation platform (Phase 1) → Merchant gateway (Phase 2) |
| Languages / direction | **Persian (fa), RTL-first**, English UI strings extracted for i18n |
| Currencies | **Toman** (domestic, via Iranian PSP on Shaparak) + **USD** (foreign). Crypto later. |
| Revenue model | **Commission per donation** (e.g. 3–5% Toman, flat+interchange USD), optional premium tier later |
| Frontend | Next.js **16.2.7** App Router, React **19**, Tailwind **v4**, Vazirmatn font |
| Backend | Postgres + **Prisma** + **NextAuth (Auth.js)**, Next Route Handlers (API) |
| Realtime | Server-Sent Events for live overlays/notifications (upgrade to WS later) |
| Hosting target | Dockerized; Postgres managed or self-host; Redis for queue/cache |

> ⚠️ **Next.js 16 note**: This repo's `AGENTS.md` warns this is a **non-standard Next.js with breaking changes**. Before writing App Router/Route Handler code, read the bundled guides in `node_modules/next/dist/docs/` and heed any deprecation notices.

---

## 2. Competitive Analysis

### 2.1 donofa.com (دونوفا)
- Patreon-style **creator support + fan relationship** platform.
- Creator gets a donation page, earns income, manages revenues.
- Focus: fan-funding & monetization for Persian creators.

### 2.2 reymit.ir (رِیمیت) — *the stronger reference*
- Built for **streamers/content creators**, acquired by Sourena Games.
- **Toman + Dollar + Crypto** donations (key differentiator).
- **Wallet** lets creators start receiving money in <10 min **without a PSP / tax code**.
- Integrates 6 Iranian PSPs: ZarinPal, IDPay, PayPing, Pay.ir, NextPay, Zibal.
- **Stream tools/overlays**: donation alerts, Aparat alerts, goals, recent/top supporters, leaderboard.
- **Reymit Ads** + **Sponsorship/affiliate missions** + **Reymit Hub** (creator discovery).
- **Subscription pricing** (not per-tx); **built-in exchange** to settle USD→Toman.
- Social proof: ~4.5M Toman supports, ~117K dollar supports processed.
- Stack: Next.js, purple/violet brand (`#703FC4`), trust seals (Samandehi, eNamad).

> ℹ️ The domain **`raymit.ir` is a parked domain-sale page** (rond.ir marketplace). The real
> product is **`reymit.ir`** (رِیمیت, with an "e"). Reference it as `reymit.ir`, never `raymit.ir`.

### 2.3 Their weaknesses (our opportunities)
| Pain point | Our edge |
|---|---|
| Cluttered, dated Persian UI/UX | Clean, modern, conversion-optimized design system |
| Slow mobile checkout | Mobile-first sub-3-step donation flow |
| Weak creator analytics | Real-time dashboard + cohort insights |
| Rigid donation pages | Themeable pages + embeddable widgets |
| Opaque pricing | Transparent commission shown upfront |
| Friction to first donation | Wallet-first onboarding, no tax code needed (copy reymit's win) |

---

## 3. How We Win — Differentiation Strategy

1. **Conversion-first donation flow** — fan pays in ≤2 taps with saved amount presets + one-tap repeat donation.
2. **Unified multi-currency page** — Toman + USD (+ crypto later) on a single creator page; auto-settlement via internal exchange.
3. **Wallet-first onboarding** — receive money in <5 min without PSP/tax-code; upgrade to real-time payouts later.
4. **Beautiful, themeable creator pages** — pick theme, banner, goal widget, supporter wall.
5. **Real-time everything** — instant overlay events, push/SMS to creator, live leaderboard.
6. **Pro-grade analytics** — revenue trends, top supporters, peak times, currency split, exportable.
7. **Instant payout to card** — withdraw net balance to any Iranian bank card, fast settlement tiers.
8. **Transparent, low commission** — clearly displayed; volume discounts.
9. **Mobile app-grade PWA** — installable, fast, works on low-end devices on 3G.
10. **Phase-2 merchant gateway** — turn the same core into a developer API (API keys, webhooks, plugins) → TAM expansion beyond creators.

---

## 4. Architecture & Tech Stack

```
┌─ Client (Next.js 16 App Router, RSC + client islands, Tailwind v4, Vazirmatn)
│   ├─ Public:  landing, /docs, creator pages (/u/:slug)
│   ├─ Checkout: donation payment (Toman PSP redirect / USD hosted)
│   ├─ Dashboard (auth): overview, transactions, widgets, payouts, settings
│   └─ Admin: users, KYC, payouts, tx monitoring, support
│
├─ API (Next Route Handlers + Server Actions)
│   ├─ /api/auth/*        NextAuth (credentials + OTP/SMS + OAuth later)
│   ├─ /api/payment/*     create → PSP request → callback verify → settle
│   ├─ /api/webhooks/*    PSP verify callbacks (idempotent, signed)
│   ├─ /api/overlays/*    SSE stream of live events per creator
│   ├─ /api/v1/*          Phase-2 merchant gateway API (API-key auth)
│   └─ /api/payouts/*     withdraw requests + settlement jobs
│
├─ Domain services (lib/)
│   ├─ payments/  provider adapters (ZarinPal, IDPay, Stripe/PayPal-foreign, ...)
│   ├─ wallet/    ledger, balance, commission calc
│   ├─ payouts/   settlement to bank card
│   └─ notify/    SMS (Kavenegar/Farapayamak), push, email
│
├─ Data:  Postgres (Prisma) + Redis (queue, cache, rate-limit, SSE fan-out)
└─ Jobs:  Background worker (payout settlement, exchange, retries) — BullMQ or cron
```

**Decisions locked**: Postgres + Prisma + NextAuth; commission model; Toman + USD.

---

## 5. Feature Breakdown

### 5.1 Core (MVP — Phase 1)
- **Auth**: register/login (email/phone + password), NextAuth sessions, OTP later.
- **Creator profile & donation page** `/u/:slug`: avatar, bio, banner, social links, goal widget, supporter wall, multi-currency amounts.
- **Public donation checkout**: amount presets + custom, optional name/message, pay in Toman (PSP) or USD (foreign).
- **Wallet & ledger**: per-user Toman + USD balances, commission-split transactions.
- **Transactions list**: filters (status, currency, date), export CSV.
- **Payouts**: request withdrawal to bank card; admin approval; settlement states.
- **Notifications**: in-app + SMS/email on new donation/payout status.
- **Admin**: basic user/transaction/payout moderation.
- **Landing page + pricing** (transparent commission).

### 5.2 Growth (Phase 1.x)
- **Stream overlays/widgets** (browser-source URLs for OBS): donation alert, goal bar, recent/top supporters, leaderboard.
- **Realtime events** via SSE; optional Aparat/Twitch alert integration.
- **Analytics dashboard**: revenue trends, top supporters, peak hours, currency split, conversion.
- **Themeable pages + custom domain** (later).
- **Recurring/support tiers** (creator-defined monthly support).
- **Discovery hub** (browse creators).

### 5.3 Merchant Gateway (Phase 2)
- API keys, signed webhooks, SDKs (JS), WordPress/WooCommerce plugin.
- Merchant KYC, settlement reports, reconciliation.
- Hosted checkout + invoice links.

### 5.4 Future (Phase 3)
- Crypto donations (USDT), internal exchange USD↔Toman, ads/sponsorship, mobile apps.

---

## 6. Data Model (Prisma — key entities)

```
User          id, role(creator|merchant|admin), phone, email, passwordHash, status, createdAt
Profile/Page  userId, slug(unique), displayName, bio, banner, theme, socialLinks, goal{amount, label}
Wallet        userId, tomanBalance, usdBalance (mutable; source of truth = ledger)
LedgerEntry   id, walletId, type(credit|debit), currency, amount, txId, ref, createdAt (append-only)
Gateway       userId, provider, credentials(encrypted), isActive    // creator's PSP connection
Transaction   id, payerName, payerEmail/phone, message, amount, currency, gross, commission, net,
              provider, providerRef, status(pending|success|failed|refunded), creatorId, createdAt
Payout        id, userId, amount, currency, cardNumber, status(requested|approved|settled|rejected), createdAt
WebhookLog    id, provider, raw, signature, status, processedAt
Notification  id, userId, type, payload, readAt, createdAt
ApiKey        (Phase 2) userId, keyHash, scopes, lastUsedAt
OverlayConfig userId, type(alert|goal|leaderboard), settings(json), browserSourceUrl
```
Append-only ledger → audit trail; wallet balance derived from ledger (double-entry option later).

---

## 7. Key User Flows

**Donation (critical path):**
1. Fan → `/u/:slug` → sees trust signals, goal, recent supporters.
2. Picks amount (presets/custom) + optional name/message.
3. Pays: Toman → redirect to PSP → callback → verify → success page; USD → hosted checkout → webhook.
4. On success: commission computed, net credited wallet, creator notified (SMS/push/in-app), overlay event fired (SSE).
5. Creator withdraws → payout request → admin approves → settled to card.

**Creator onboarding:** register → set slug + page → (wallet-first) ready to receive in <5 min → optionally connect PSP for direct settlement → KYC for payouts.

---

## 8. UX / UI Principles (senior product-designer lens)

- **RTL & Persian-first**; `lang="fa"`, `dir="rtl"`, Vazirmatn font, Persian digits/number formatting.
- **Mobile-first**; large tap targets, bottom-sheet modals, sticky pay button.
- **Conversion design**: minimal steps, amount presets, social proof, trust seals (eNamad/Samandehi), transparent fee shown before pay.
- **Design system**: tokens (color, spacing, radius, shadow, type scale), dark mode, accessible (WCAG AA), reusable components (Button, Input, Card, Modal, Table, Stat, Badge, Toast).
- **Calm, modern aesthetic** — beat competitors' cluttered look; generous whitespace, clear hierarchy, subtle motion.
- **Dashboard** — glanceable stat cards, live counters, clean tables, empty/loading/error states everywhere.

---

## 9. Implementation Steps (phased roadmap)

### Step 0 — Foundation & Design System (week 1)
- Read `node_modules/next/dist/docs/*` (Next 16 breaking changes) before coding.
- Configure RTL/Persian: `lang="fa"` in root layout, Vazirmatn via `next/font`, `dir="rtl"`, Persian date/number utils.
- Tailwind v4 design tokens + base components (Button, Input, Card, etc.).
- Prisma schema (entities above) + Postgres connection + migrate.
- NextAuth setup (credentials provider, session, RBAC roles).
- App shell: marketing layout vs. dashboard layout vs. auth layout.
- ESLint/Prettier, env loading, `.env.example`, error handling.

### Step 1 — Auth & Creator Profile (week 1–2)
- Register/login (email/phone + password), protected dashboard.
- Creator page CRUD: slug, display name, bio, banner, social, theme.
- Public `/u/:slug` render (SSG/ISR for speed, revalidate on edit).
- Image upload (avatar/banner) — local or S3-compatible.

### Step 2 — Payments Core: Toman (week 2–3)
- Provider adapter interface + ZarinPal implementation (request → verify).
- Donation checkout flow + PSP redirect + callback verify (idempotent, signed webhooks).
- Transaction model, status state machine, success/fail pages.

### Step 3 — Wallet, Commission, Settlement (week 3)
- Append-only ledger; balance calc; commission rule engine.
- Credit net to creator wallet on success; refund handling on fail.
- Payouts: request → admin approve → mark settled; bank-card validation.

### Step 4 — USD / Foreign Donations (week 3–4)
- Foreign processor (Stripe-style via intermediary) hosted checkout + webhook.
- Multi-currency display on creator page + checkout.
- FX note / internal exchange stub (real exchange in Phase 3).

### Step 5 — Notifications & Realtime (week 4)
- In-app notifications + SMS (Kavenegar/Farapayamak) + email on key events.
- SSE endpoint for live donation events.

### Step 6 — Overlays/Widgets (week 5)
- Browser-source overlay pages: alert, goal bar, recent/top supporters, leaderboard.
- Widget config UI + copy-paste OBS URLs.

### Step 7 — Analytics Dashboard (week 5–6)
- Revenue trends, top supporters, peak times, currency split, conversion funnel, CSV export.

### Step 8 — Landing, Pricing, Discovery (week 6)
- Marketing site (hero, features, transparent commission, FAQ, trust seals).
- Creator discovery hub.

### Step 9 — Admin & Hardening (week 7)
- Admin: user/KYC/payout/transaction moderation, support tickets.
- Security: rate limiting, input validation (zod), encryption of PSP creds, audit logs, idempotency keys, PCI-conscious handling (no raw card storage).

### Step 10 — Phase 2: Merchant Gateway (week 8+)
- API keys + signed webhooks + `/api/v1/*`, JS SDK, WP plugin, merchant KYC + reconciliation.

### Step 11 — Phase 3: Crypto + Exchange + Apps (later)
- USDT donations, internal FX, native mobile/PWA.

---

## 10. Success Metrics (KPIs)
- **Donation conversion rate** (visit → paid), time-to-first-donation for new creators.
- **Checkout success rate** per provider/currency; payout settlement time.
- **Creator activation** (% signed up who receive first donation within 7 days).
- **Commission revenue (take-rate × GMV)**, monthly active creators, NPS/CSAT.

---

## 11. Risks & Mitigations
| Risk | Mitigation |
|---|---|
| Iran sanctions block USD rail | Use licensed foreign intermediary/exchange; keep USD as opt-in, geo-gated. |
| PSP credential security | Encrypt at rest (KMS), never log secrets, per-provider secrets. |
| Double-credit on webhook retry | Idempotency keys + append-only ledger + status state machine. |
| Next.js 16 breaking changes | Read bundled docs each Step; small verified increments. |
| Fraud/chargebacks | Velocity rules, risk scoring, manual payout review, KYC before withdrawal. |
| Compliance (eNamad/Samandehi, AML) | KYC, transaction limits, audit logs, legal review before launch. |

---

## 12. Repository State (starting point)

The repo is a **bare Next.js 16.2.7 + React 19 + Tailwind v4 starter**. Nothing domain-specific exists yet:

- `app/layout.tsx`, `app/page.tsx`, `app/globals.css` — default `create-next-app` content.
- `app/favicon.ico`; `public/{file,globe,next,vercel,window}.svg`.
- `lib/trpc/index.ts` — **empty placeholder** (0 lines of content).
- `package.json`: only `next`, `react`, `react-dom`; dev deps: tailwind v4, eslint, typescript.
- `pnpm-workspace.yaml` + `pnpm-lock.yaml` (untracked, per git status).
- **No** Prisma, no NextAuth, no DB, no API routes, no auth, no components, no `.env*`.

→ **Everything in this plan is greenfield.** Implementation begins at **Step 0**.
