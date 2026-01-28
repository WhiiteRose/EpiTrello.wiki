# 🚀 Getting Started

This page explains how to access the live app, clone the project, run it locally, or deploy it using Vercel or Docker.

---

## 1) Live app (Vercel) 🌐

You can use the hosted version here:

```
https://epi-trello-iota.vercel.app/
```

---

## 2) Requirements ✅

- Node.js 20 (recommended, matches the Docker image)
- npm
- A Supabase project (URL + anon key)
- A Clerk project (publishable key)

Optional:
- Clerk JWT template if you use it with Supabase
- Billing URLs if you enable paid plans

---

## 3) Clone the project 📥

```bash
git clone <YOUR_REPO_URL>
cd epitrello
```

---

## 4) Environment variables 🔑

Copy the example file and fill in your values:

```bash
cp .env.example .env
```

Required values:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`

Optional values:
- `NEXT_PUBLIC_CLERK_JWT_TEMPLATE`
- `NEXT_PUBLIC_BILLING_PRO_URL`
- `NEXT_PUBLIC_BILLING_ENTERPRISE_URL`

If you use Clerk server-side features, add `CLERK_SECRET_KEY` in your environment as well.

---

## 5) Run locally (manual) 💻

```bash
npm install
npm run dev
```

Open the app at:
```
http://localhost:3000
```

---

## 6) Run with Docker 🐳

Make sure `.env` is set, then run:

```bash
docker compose up --build
```

Open the app at:
```
http://localhost:3000
```

To stop containers:
```bash
docker compose down
```

---

## 7) Deploy on Vercel 🚀

1. Import the repository in Vercel.
2. Add the environment variables from `.env` in Vercel settings.
3. Use the default Next.js build settings.
4. Deploy.

---

## 8) Troubleshooting 🛠️

- If the app fails to start, check your `.env` values.
- If auth does not work, verify Clerk keys and allowed domains.
- If data does not load, verify Supabase URL/anon key and RLS policies.
