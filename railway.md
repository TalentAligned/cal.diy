# Railway Deployment Guide

## 1. Create a Railway Project

Go to [railway.app](https://railway.app) and create a new project.

## 2. Add Postgres

Click **+ New** > **Database** > **PostgreSQL**. This is usage-based (~$1-3/mo for light usage).

Railway auto-provisions `DATABASE_URL` and other connection variables for the Postgres service.

## 3. Deploy from GitHub

Click **+ New** > **GitHub Repo** and select the `cal.diy` repository. Railway will auto-detect the Dockerfile and use `railway.toml` for configuration.

The build takes 10-15 minutes (Next.js monorepo). The `railway.toml` sets a 1200s build timeout to accommodate this.

## 4. Required Environment Variables

Set these on the **calcom** service (Variables tab):

| Variable | Value |
|----------|-------|
| `DATABASE_URL` | `${{Postgres.DATABASE_URL}}` |
| `DATABASE_DIRECT_URL` | `${{Postgres.DATABASE_URL}}` |
| `DATABASE_HOST` | `${{Postgres.PGHOST}}` |
| `POSTGRES_USER` | `${{Postgres.PGUSER}}` |
| `POSTGRES_PASSWORD` | `${{Postgres.PGPASSWORD}}` |
| `POSTGRES_DB` | `${{Postgres.PGDATABASE}}` |
| `NEXTAUTH_SECRET` | Generate with `openssl rand -base64 32` |
| `CALENDSO_ENCRYPTION_KEY` | Generate with `openssl rand -hex 32` |
| `NEXT_PUBLIC_WEBAPP_URL` | `https://your-domain.up.railway.app` (or custom domain) |
| `NEXT_PUBLIC_LICENSE_CONSENT` | `agree` |
| `CALCOM_TELEMETRY_DISABLED` | `1` |
| `NODE_ENV` | `production` |

## 5. Optional: Redis

Only needed if you plan to use Cal.com API v2.

Click **+ New** > **Database** > **Redis**, then add:

| Variable | Value |
|----------|-------|
| `REDIS_URL` | `${{Redis.REDIS_URL}}` |

## 6. Custom Domain

Go to **Settings** > **Networking** > **Custom Domain** and add your domain. Update DNS with the CNAME Railway provides, then update `NEXT_PUBLIC_WEBAPP_URL` to match.

## Notes

- `scripts/start.sh` runs `prisma migrate deploy` automatically on every boot, so the database schema stays up to date with each deploy.
- The healthcheck hits `/` and expects a response within 120 seconds (generous for cold starts).
- Restart policy is set to `on_failure` with max 5 retries.
