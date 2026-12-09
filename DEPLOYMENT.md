# Deploying SOJOURN to Vercel

> For the complete step-by-step guide (including Neon Postgres setup, environment variables, and troubleshooting), see [`docs/DEPLOYMENT.md`](./docs/DEPLOYMENT.md).

## Quick Checklist
1. **Import Repository:** Connect `https://github.com/Count-Freedy/Sojourn` on [vercel.com/new](https://vercel.com/new) (Framework: **Next.js**, Build Command: `next build`).
2. **Connect Neon Postgres:** In **Vercel Project → Storage → Create Database**, attach **Neon Serverless Postgres** (recommended region: Mumbai `ap-south-1` or Singapore `ap-southeast-1` to match `bom1` in `vercel.json`). This sets `DATABASE_URL`.
3. **Add Environment Variables:** In **Project → Settings → Environment Variables**, set:
   - `SOJOURN_SESSION_SECRET` (required — random 32+ character secret)
   - `GEMINI_API_KEY` *(optional — enables live Sojo AI)*
   - `GEMINI_MODEL` = `gemini-2.5-flash` *(optional)*
   - `GOOGLE_MAPS_API_KEY` *(optional — live Google Places lookup)*
4. **Node.js Version:** Set to `22.x` (declared in `package.json` `engines.node`).
5. **Deploy / Redeploy:** Trigger a redeploy after saving environment variables.

Live Production URL: [https://sojourn-pro.vercel.app](https://sojourn-pro.vercel.app)
