# SOJOURN — Luxury Hospitality Membership & AI Continuity Ecosystem

**Live Deployment:** [https://sojourn-pro.vercel.app](https://sojourn-pro.vercel.app)

SOJOURN is a full-stack Next.js hospitality membership platform designed around a simple idea: **Explain yourself once. Carry that recognition across every stay.** Guests build a structured, consent-led Hospitality Profile (manually or via AI), discover sanctuaries through natural-language Concept Search, coordinate trips with **Sojo** (the AI Concierge), and unlock curated services and **Five Personal Surprises** across participating properties.

---

## Key Features

- **Unified Hospitality Profile & Consent Controls** (`/onboarding`, `/profile`)
  - **Manual 7-Step Questionnaire** or **AI-Assisted Onboarding** (copy/paste prompt workflow for ChatGPT/Claude or authorised assistant integration).
  - Granular provenance (`confirmed`, `pattern`, `temporary`, `suggestion`), per-preference sharing toggles, sensitive dietary/wellness consent flags, and full audit logging.
- **Sojo AI Concierge** (`/concierge`, `/api/concierge`)
  - Supports **Google Gemini** (`gemini-2.5-flash`), **OpenAI**, and **Anthropic** via environment variables or the Admin Control Plane, with an intelligent database-grounded fallback mode when API keys are unset.
  - Landmark & airport corridor matching (Haversine distance calculations + optional live **Google Places API** enrichment), flight-number tracking, clickable partner hotel cards, and inline preference memory (`"Remember that I prefer..."`).
- **Concept Search & Property Discovery** (`/discover`, `/properties/[slug]`)
  - Natural-language search by intent, atmosphere, or requirement, personalized against confirmed guest preferences.
  - 12 seeded partner properties across Mallorca, Kyoto, Ravello, Menorca, Mumbai, Pune, and Kolkata.
- **Membership & Five Personal Surprises** (`/membership`, `/experiences`, `/member`)
  - Three configurable annual tiers (**Getaway** ₹1.36L, **Wellness** ₹2.04L, **Corporate** ₹2.72L) with instant Proceed activation and sandbox payment flows.
  - Annual allocation of **5 Personal Surprises** redeemed directly against participating properties.
- **Role-Based Portals**
  - **Guest / Member Portal** (`/member`, `/profile`, `/requests`, `/experiences`)
  - **Hotel Staff Continuity Desk** (`/staff`) — property-scoped queue showing only guest preferences with explicit sharing consent.
  - **Sojourn Admin Control Plane** (`/admin`) — manage members, properties, plans, AI provider keys/models, site copy, AI usage logs, and audit trails.

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | Next.js 15 (App Router, `next: ^15.3.3`), React 19, TypeScript 5.8 |
| **Styling** | Tailwind CSS v4 (`@tailwindcss/postcss`), Cormorant Garamond & Inter (`@fontsource`) |
| **Database** | Dual driver (`src/lib/db-driver.ts`): **Neon Serverless PostgreSQL** (`pg`) in production, `node:sqlite` (`DatabaseSync`) locally |
| **Auth & Security** | HMAC-SHA256 signed `sojourn_session` HTTP-only cookies, `scrypt` password hashing, per-route rate limiting |
| **AI & Places** | Google Gemini API, OpenAI API, Anthropic API, Google Places API (New) |
| **Hosting** | Vercel (`bom1` region, Node.js `22.x`) |

---

## Project Structure

```text
sojourn-platform/
├── docs/
│   ├── DEPLOYMENT.md          # Full Vercel + Neon Postgres deployment guide
│   └── DEVELOPMENT.md         # Local dev, database schema, API & E2E testing guide
├── public/images/             # Sanctuary photography assets
├── scripts/
│   └── e2e-verify.mjs         # End-to-end verification suite
├── src/
│   ├── app/
│   │   ├── api/               # 21 REST API route handlers (auth, concierge, admin, staff, etc.)
│   │   ├── admin/             # Sojourn Administration Control Plane
│   │   ├── concierge/         # Sojo AI Concierge workspace
│   │   ├── discover/          # Concept Search & sanctuary discovery
│   │   ├── experiences/       # Five Personal Surprises & curated experiences
│   │   ├── member/            # Active member dashboard
│   │   ├── membership/        # Tiers, Proceed activation & activity history
│   │   ├── onboarding/        # Manual & AI-assisted profile onboarding
│   │   ├── profile/           # Hospitality Profile & consent governance
│   │   ├── properties/[slug]/ # Individual property details & service requests
│   │   ├── requests/          # Live service request tracking
│   │   └── staff/             # Property-scoped Hotel Staff Continuity Desk
│   ├── components/            # AppShell, FloatingMenu, BrandIntro, Wizards, Provider
│   └── lib/                   # db-driver, db (schema + seed), auth, security, ai-engine, places, sojo-concierge
├── .env.example               # Environment variable template (no real secrets)
├── DEPLOYMENT.md              # Quick Vercel deployment reference
├── next.config.ts             # Next.js config (pg externalized, unoptimized images)
├── package.json               # Scripts, dependencies, Node 22.x engine
└── vercel.json                # Vercel region (bom1) & function maxDuration settings
```

---

## Quick Local Setup

### Prerequisites
- **Node.js `22.x`** (required for local `node:sqlite` fallback when `DATABASE_URL` is not set)
- **npm 10+**

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
```bash
cp .env.example .env.local
```
- For **local SQLite mode**: leave `DATABASE_URL` and `POSTGRES_URL` empty in `.env.local` — `./data/sojourn.db` is created and seeded automatically on first request.
- For **Neon Postgres mode**: paste your Neon `DATABASE_URL` into `.env.local`.
- Set `SOJOURN_SESSION_SECRET` to any long random string.

### 3. Run the Development Server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000).

### 4. Verify TypeScript, Production Build & E2E Tests
```bash
npm run typecheck
npm run build
npm run test:e2e   # Run while `npm run dev` or `npm run start` is running on port 3000
```

---

## Seeded Demonstration Accounts

On first startup, the database (`src/lib/db.ts`) automatically initializes all **27 tables** and seeds four role accounts (accessible with one click on `/login`):

| Role | Name | Email | Password |
|---|---|---|---|
| **Active Member** | Elena Vance | `elena.vance@sojourn-demo.com` | `SojournMember!2026` |
| **Registered Non-Member** | Marcus Chen | `marcus.chen@sojourn-demo.com` | `SojournGuest!2026` |
| **Hotel Staff (Mallorca)** | Mateo Ferrer | `staff.mallorca@sojourn-demo.com` | `SojournStaff!2026` |
| **Sojourn Administrator** | Claire Laurent | `admin@sojourn-demo.com` | `SojournAdmin!2026` |

---

## Documentation

- [Deployment Guide (Vercel + Neon Postgres)](./docs/DEPLOYMENT.md)
- [Development, Architecture & API Reference](./docs/DEVELOPMENT.md)
- [Environment Variables Template](./.env.example)
