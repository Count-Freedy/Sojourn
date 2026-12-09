# SOJOURN Development & Architecture Guide

This document covers the internal architecture, database schema, API endpoints, and local development workflow for SOJOURN.

---

## 1. Architecture Summary

### Dual Database Driver ([`src/lib/db-driver.ts`](../src/lib/db-driver.ts))
- Checks `DATABASE_URL`, `POSTGRES_URL`, and `POSTGRES_PRISMA_URL` in order.
- **When a Postgres URL is present**: Creates a pooled `pg` connection (`max: 8`, SSL enabled for remote hosts) and automatically converts SQLite `?` placeholders into PostgreSQL `$1, $2, ...` placeholders.
- **When no Postgres URL is present**: Falls back to Node.js built-in `node:sqlite` (`DatabaseSync`) storing data at `SOJOURN_DB_PATH` or `./data/sojourn.db`.

### Auto-Initialization & Idempotent Seeding ([`src/lib/db.ts`](../src/lib/db.ts))
- `getDbAsync()` initializes all **27 tables** (`CREATE TABLE IF NOT EXISTS`) and runs `seedDatabase()` on first call per server instance.
- Tables:
  - **Identity & Auth:** `users`, `password_resets`
  - **Membership & Billing:** `membership_plans`, `memberships`, `payments`
  - **Guest Profile & Consent:** `guest_profiles`, `guest_preferences`, `guest_memories`, `ai_integrations`, `ai_import_sessions`, `consent_records`
  - **Properties & Stays:** `properties`, `property_services`, `reservations`, `experiences`
  - **Concierge & Requests:** `conversations`, `messages`, `service_requests`, `surprises`, `surprise_redemptions`, `notifications`
  - **Portals & Governance:** `hotel_staff`, `admin_users`, `site_settings`, `server_secrets`, `ai_usage_logs`, `audit_logs`

### Authentication & Session Security ([`src/lib/security.ts`](../src/lib/security.ts), [`src/lib/auth.ts`](../src/lib/auth.ts))
- Passwords hashed with `crypto.scryptSync` + 16-byte random salt (`timingSafeEqual` verification).
- Session cookie `sojourn_session`: HMAC-SHA256 signed payload (`uid`, `iat`, `exp`, `nonce`) valid for 14 days, signed with `SOJOURN_SESSION_SECRET`.
- In-memory per-instance rate limiter ([`src/lib/rate-limit.ts`](../src/lib/rate-limit.ts)) on `/api/auth/login`, `/api/auth/register`, `/api/auth/forgot-password`, and `/api/concierge`.

### AI & Places Engine ([`src/lib/ai-engine.ts`](../src/lib/ai-engine.ts), [`src/lib/places.ts`](../src/lib/places.ts), [`src/lib/sojo-concierge.ts`](../src/lib/sojo-concierge.ts))
- **Sojo Concierge** reads guest profile, preferences, active stay, membership status, and matching partner properties before invoking the configured LLM (`gemini`, `openai`, or `anthropic`).
- If no API key is configured (neither in env vars nor `server_secrets`), Sojo uses its database-grounded fallback logic.
- **Google Places API (New)** (`places.googleapis.com/v1/places:searchText`) runs optionally when `GOOGLE_MAPS_API_KEY` is configured and labels non-partner results clearly.

---

## 2. API Routes Reference

| Endpoint | Methods | Purpose |
|---|---|---|
| `/api/auth/register` | `POST` | Register guest account (`homeCity` optional), initialize profile & non-member status |
| `/api/auth/login` | `POST` | Authenticate with email + password and issue `sojourn_session` cookie |
| `/api/auth/logout` | `POST` | Clear `sojourn_session` cookie |
| `/api/auth/me` | `GET` | Current session, membership status, onboarding status, role flags, unread notifications |
| `/api/auth/forgot-password` | `POST` | Generate or consume password reset tokens |
| `/api/properties` | `GET` | List active properties, services, experiences, site settings (or single `?slug=`) |
| `/api/concept-search` | `GET`, `POST` | Natural-language property search personalized with consented guest preferences |
| `/api/concierge` | `GET`, `POST` | Load chat history / send message to Sojo AI Concierge |
| `/api/membership` | `GET` | List active plans, surprises, user membership, payment & redemption history |
| `/api/membership/proceed` | `POST` | Activate selected plan (`active`) and upgrade guest role to `member` |
| `/api/payments/sandbox` | `POST` | Create, verify, or simulate decline on sandbox membership payments |
| `/api/onboarding/prompt` | `GET` | Generate structured ChatGPT/Claude hospitality onboarding prompt |
| `/api/onboarding/parse` | `POST` | Parse pasted AI response into structured preference candidates |
| `/api/onboarding/confirm-import` | `POST` | Save user-approved preference candidates and consent record |
| `/api/ai-integrations` | `GET`, `POST`, `DELETE` | Connect or revoke AI assistant integrations (optionally deleting imported data) |
| `/api/profile` | `GET`, `PUT` | Read/update profile, `home_city`, preferences, memories, and global sharing consent |
| `/api/reservations` | `POST` | Register a demonstration stay (active members only) |
| `/api/requests` | `GET`, `POST` | List or submit concierge/property service requests (active members only) |
| `/api/surprises/redeem` | `POST` | Redeem one of the annual Five Personal Surprises |
| `/api/staff` | `GET`, `PATCH` | Property-scoped queue, consented guest profiles, and status updates (`hotel_staff` / `admin`) |
| `/api/admin` | `GET`, `PATCH` | Full platform control plane, AI key management, Gemini test, and logs (`admin` only) |

---

## 3. Local Development Commands

```bash
# Start dev server (http://localhost:3000)
npm run dev

# TypeScript type checking
npm run typecheck

# Production build & server
npm run build
npm run start

# End-to-end API verification (run while app is running on port 3000)
npm run test:e2e
```

### Testing Against a Custom URL
You can point the E2E suite at a different port or deployed preview URL via `SOJOURN_BASE_URL`:

```powershell
$env:SOJOURN_BASE_URL="http://127.0.0.1:3000"
npm run test:e2e
```

---

## 4. Local vs. Production Notes
- **Next.js `next lint`:** `eslint` is not bundled in `devDependencies`; use `npm run typecheck` and `npm run build` for pre-push checks.
- **SQLite (`./data/sojourn.db`):** Created automatically when `DATABASE_URL` is unset. Delete `./data/` locally if you want a clean re-seed.
- **Never commit `.env.local`:** Keep `DATABASE_URL`, `SOJOURN_SESSION_SECRET`, and LLM keys in `.env.local` locally and in **Vercel → Settings → Environment Variables** in production.
