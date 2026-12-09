# Deploying SOJOURN to Vercel with Neon Serverless Postgres

**Production URL:** [https://sojourn-pro.vercel.app](https://sojourn-pro.vercel.app)

SOJOURN uses a dual SQLite/PostgreSQL driver ([`src/lib/db-driver.ts`](../src/lib/db-driver.ts)). Locally it can run on SQLite, **but on Vercel Serverless Functions a cloud Postgres database (`DATABASE_URL`) is required** because Vercel's filesystem is read-only.

---

## 1. Push Repository to GitHub

Ensure local secret files (`.env`, `.env.local`, `data/`) are never committed (already excluded in [`.gitignore`](../.gitignore)):

```bash
git status
git add .
git commit -m "Update SOJOURN docs and deployment config"
git push origin main
```

---

## 2. Import Project into Vercel

1. Open [vercel.com/new](https://vercel.com/new) and sign in with GitHub.
2. Click **Install** (if prompted to install the Vercel GitHub App) and grant access to the **`Sojourn`** repository.
3. Click **Import** next to **`Sojourn`**.
4. Keep the default settings:
   - **Framework Preset:** `Next.js`
   - **Root Directory:** `./`
   - **Build Command:** `next build` (default)
   - **Install Command:** `npm install` (default)
5. Click **Deploy**.

---

## 3. Attach Neon Serverless Postgres

1. Open your project in the **Vercel Dashboard** → **Storage** tab.
2. Click **Create Database** → select **Neon** (Serverless Postgres, Free Tier).
3. Choose a region closest to `bom1` (Mumbai) — e.g., **Mumbai (`ap-south-1`)** or **Singapore (`ap-southeast-1`)** — to minimize serverless cold-start latency.
4. Click **Create** and **Connect** to your project (with **Production** and **Preview** checked).
   - Vercel automatically populates `DATABASE_URL` (and `POSTGRES_URL` / `PG*` variables) in **Settings → Environment Variables**.
   - **Important:** Never copy real `DATABASE_URL` values into GitHub; keep them strictly in Vercel Environment Variables or a gitignored `.env.local`.

---

## 4. Configure Environment Variables

Go to **Project → Settings → Environment Variables** and ensure these keys are set for **Production** and **Preview**:

| Variable | Required | Description / Placeholder Format |
|---|---|---|
| `DATABASE_URL` | **Yes** | Auto-added by Neon (`postgresql://<user>:<password>@<host>/<db>?sslmode=require`) |
| `SOJOURN_SESSION_SECRET` | **Yes** | Long random secret (`node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`) |
| `GEMINI_API_KEY` | Optional | Google AI Studio key (`AIza...`) for live Sojo AI replies |
| `GEMINI_MODEL` | Optional | Defaults to `gemini-2.5-flash` |
| `GOOGLE_MAPS_API_KEY` | Optional | Enables live external Google Places hotel search alongside partner hotels |
| `OPENAI_API_KEY` | Optional | Alternative LLM provider key |
| `ANTHROPIC_API_KEY` | Optional | Alternative LLM provider key |

*(AI keys can also be added or rotated later inside the live app at `/admin` → **AI & Settings**.)*

---

## 5. Node.js Version & `vercel.json`

- [`package.json`](../package.json) declares `"engines": { "node": "22.x" }`.
- You can also verify **Settings → Build and Deployment → Node.js Version** is set to **`22.x`**.
- [`vercel.json`](../vercel.json) configures:
  - `"regions": ["bom1"]` (Mumbai)
  - `"maxDuration": 30` on `src/app/api/concierge/route.ts` and `src/app/api/admin/route.ts`

---

## 6. Redeploy & Verify

1. Go to **Deployments** → click **`...`** on the latest deployment → **Redeploy**.
2. Once **Ready**, open your production URL (`https://sojourn-pro.vercel.app`).
3. Verify:
   - Homepage (`/`) renders **Amanecer Sanctuary**, **Kōen Pavilion**, and the 3 membership tiers (confirms Postgres schema auto-initialization & seeding succeeded).
   - Visit `/login` → sign in as **Claire Laurent (Sojourn Administrator)** → open `/admin` and confirm the header displays **`POSTGRES`** (`Sojourn Control Plane · POSTGRES`).

---

## Troubleshooting

- **`The repository couldn't be found` on Vercel**: Click **Adjust GitHub App Permissions** / **Install** on `vercel.com/new` and grant Vercel access to your `Sojourn` repo.
- **`EROFS: read-only file system` or `500` on `/`**: `DATABASE_URL` is missing or not linked to the active environment (Production/Preview). Connect Neon under **Storage** and **Redeploy**.
- **Changes to Environment Variables not taking effect**: Vercel only applies new Environment Variables to **new deployments** — always run **Redeploy** after editing env vars.
