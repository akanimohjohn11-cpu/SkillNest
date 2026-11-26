# SkillNest — Deployment, Security & Operations Guide

## 1. Architecture Summary
- **Framework**: Next.js 15 App Router (TypeScript, Tailwind CSS v4, Server & Client Components)
- **Database**: Managed PostgreSQL (Cloud SQL Developer Edition in AI Studio / Supabase-compatible SQL migrations in `supabase/migrations/`)
- **ORM**: Drizzle ORM (`src/db/schema.ts`, `src/db/index.ts`, `src/db/drizzle.config.ts`)
- **Authentication**: Firebase Authentication (Google Sign-In) with server-side ID token verification (`src/lib/firebase-admin.ts`) and PostgreSQL RBAC synchronization (`src/lib/auth-server.ts`)

---

## 2. Environment Variables
Configure in `.env` locally or Vercel Project Settings -> Environment Variables:
- `SQL_HOST` — PostgreSQL host or Cloud SQL Auth Proxy socket path
- `SQL_USER` — App database user (read/write)
- `SQL_PASSWORD` — App database password
- `SQL_DB_NAME` — PostgreSQL database name
- `SQL_ADMIN_USER` — Admin migration user (Drizzle Kit only)
- `SQL_ADMIN_PASSWORD` — Admin migration password
- `APP_URL` / `NEXT_PUBLIC_APP_URL` — Production site URL (e.g. `https://skillnest.ng`)
- `SKILLNEST_INITIAL_ADMIN_EMAIL` — Initial administrator email for server-side admin promotion

---

## 3. Security Checklist
- [x] **No Secrets in Client Code**: Database credentials and Firebase Admin SDK remain strictly server-side.
- [x] **Server-Side Authentication**: Protected `/api/*` routes verify `Authorization: Bearer <token>` via `adminAuth.verifyIdToken()`.
- [x] **Role-Based Access Control (RBAC)**: Admin and Provider privileges are verified in PostgreSQL on every request; users cannot self-promote to Admin.
- [x] **Resource Ownership Checks**: Service requests, conversations, messages, services, and portfolio items validate ownership/participation server-side.
- [x] **Zod Input Validation**: All mutations parse inputs via Zod schemas (`src/lib/validation.ts`).
- [x] **URL & XSS Safety**: Safe URL scheme validator (`isSafeAssetUrl`) blocks `javascript:` and `data:` payloads; React escapes all rendered text.
- [x] **Verification Evidence Isolation**: `verification_requests` documents are excluded from public profile queries and exposed only to the owning provider and administrators.
- [x] **Immutable Audit Logs**: Sensitive admin actions record entries in `admin_audit_logs`.

---

## 4. Vercel Deployment Instructions
1. Push the repository to GitHub (ensure `.env` and local secrets are excluded via `.gitignore`).
2. Log in to **Vercel** -> **Add New Project** -> select the SkillNest GitHub repository.
3. Keep framework preset as **Next.js** (`npm run build`).
4. Add all production environment variables (`SQL_HOST`, `SQL_USER`, `SQL_PASSWORD`, `SQL_DB_NAME`, `APP_URL`, `NEXT_PUBLIC_APP_URL`, `SKILLNEST_INITIAL_ADMIN_EMAIL`).
5. Deploy and verify `/api/health` returns `{"ok":true,"database":"connected"}`.
6. Update **Firebase Console -> Authentication -> Settings -> Authorized domains** with your Vercel domain (and custom domain).

---

## 5. Namecheap Custom Domain Configuration
1. In your Vercel project, open **Settings -> Domains** and add your Namecheap domain (e.g. `skillnest.ng` and `www.skillnest.ng`).
2. Copy the exact `A` and `CNAME` DNS records displayed in the Vercel Domains panel.
3. Open **Namecheap -> Domain List -> Manage -> Advanced DNS** and add those exact records provided by Vercel.
4. Wait for DNS propagation and click **Verify** in Vercel; Vercel automatically provisions Let's Encrypt HTTPS certificates.
5. Update `APP_URL` and `NEXT_PUBLIC_APP_URL` in Vercel to `https://yourdomain.com`, redeploy, and add the domain to Firebase Authorized Domains.

---

## 6. Running Automated Tests
```bash
npm test
npm run lint
npm run build
```
