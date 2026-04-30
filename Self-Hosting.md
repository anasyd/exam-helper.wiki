# Self-Hosting Guide

Run the entire exam-helper stack on your own server using Coolify and Docker Compose.

**What you'll have:**
- Backend API at `https://api.yourdomain.com`
- Web frontend at `https://yourdomain.com`
- Auth, email, and OAuth all wired up

---

## Prerequisites

| Requirement | Notes |
|---|---|
| A server running [Coolify](https://coolify.io) | Any VPS — 1 vCPU / 1 GB RAM minimum |
| A domain you control | Two subdomains needed: root + `api.` |
| [Google Cloud](https://console.cloud.google.com) project | For Google OAuth — free |
| [Resend](https://resend.com) account | Transactional email — free tier is 3,000 emails/month |

> **MongoDB is bundled.** The Docker Compose file includes a MongoDB container — you do not need MongoDB Atlas. Atlas is only needed if you want a managed, externally hosted database instead of running MongoDB on your own server.

---

## Step 1 — MongoDB (bundled or Atlas)

Docker Compose includes a MongoDB container. **No external database is needed by default** — just run the compose file and MongoDB starts automatically alongside the app.

If you prefer a managed database (e.g. for a multi-user deployment or to avoid managing storage yourself), you can use [MongoDB Atlas](https://cloud.mongodb.com) (free M0 tier):

1. Create a free **M0** cluster at [cloud.mongodb.com](https://cloud.mongodb.com)
2. Under **Database Access**, create a user with **Read and Write** permissions
3. Under **Network Access → Add IP Address**, add your server's IP
4. Click **Connect → Drivers**, copy the connection string, replace `<password>`:
   ```
   mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/?appName=Cluster0
   ```
5. Set this as `MONGODB_URI` in your environment variables

If using the bundled MongoDB container, leave `MONGODB_URI` unset — it is configured automatically.

---

## Step 2 — Google OAuth

1. Go to [console.cloud.google.com](https://console.cloud.google.com) → **APIs & Services → Credentials**
2. Click **Create Credentials → OAuth 2.0 Client ID** → Web application
3. Under **Authorized redirect URIs**, add:
   ```
   https://api.yourdomain.com/api/auth/callback/google
   ```
4. Copy the **Client ID** and **Client Secret**

---

## Step 3 — Resend (email)

1. Create an account at [resend.com](https://resend.com)
2. Go to **Domains → Add Domain** and verify your domain
3. Go to **API Keys → Create API Key** — copy it (starts with `re_`)

---

## Step 4 — Deploy on Coolify

### DNS records

| Type | Name | Value |
|---|---|---|
| A | `@` | Your Coolify server IP |
| A | `api` | Your Coolify server IP |

### Create the resource

1. Coolify → **New Resource → Docker Compose**
2. Connect your repo (or use `anasyd/exam-helper`)
3. Set **Compose file path** to `docker-compose.coolify.yml`

### Assign domains

- `web` service → `https://yourdomain.com`
- `server` service → `https://api.yourdomain.com`

Coolify provisions SSL automatically via Let's Encrypt.

### Environment variables

| Variable | Auto-generated? | Value |
|---|---|---|
| `BETTER_AUTH_SECRET` | Yes (Coolify) | — |
| `BETTER_AUTH_URL` | Yes (from domain) | — |
| `FRONTEND_URL` | Yes (from domain) | — |
| `MONGODB_URI` | No | Atlas connection string |
| `GOOGLE_CLIENT_ID` | No | From Step 2 |
| `GOOGLE_CLIENT_SECRET` | No | From Step 2 |
| `RESEND_API_KEY` | No | From Step 3 |
| `RESEND_FROM_EMAIL` | No | e.g. `noreply@yourdomain.com` |

### Deploy and verify

Click **Deploy**, then check:

```
https://api.yourdomain.com/api/health  → {"ok":true}
https://yourdomain.com                 → landing page loads
```

---

## Smoke Test Checklist

- [ ] `/api/health` returns `{"ok":true}`
- [ ] Sign up with email + password → verification email arrives
- [ ] Click verification link → land on `/app`
- [ ] Sign out → sign back in
- [ ] Google OAuth → consent → redirected to `/app`
- [ ] `/forgot-password` → reset email arrives → new password accepted

---

## Troubleshooting

See the [Troubleshooting](Troubleshooting) page for common errors.
