# My Mehngai Index — Netlify pilot

Static frontend (`public/`) + Netlify Functions (`/api/*`, `/health`) +
Netlify Database (managed Postgres). Conversion of
`~/workspace/mehngai-index` (original app untouched and still runnable).
Personal baskets stay in browser localStorage — never sent to the server.

## Rules baked in

- **Computed source label:** "PBS SPI, week ended DD-MM-YYYY" is derived
  from the latest week row on every response — never hardcoded.
- **Freshness honesty:** age/stale computed per response; the homepage shows
  a visible banner when data is >10 days old ("This data is N days old…").
  The seed week (2026-10-29) is already stale, and the site says so itself
  until the admin posts a new PBS week.
- **Update flow:** admin posts a week at `/admin.html`; re-posting replaces,
  never duplicates; a skipped week returns a gap warning; blank changes
  stay NULL (unknown), never 0.00%.
- **Fail-closed admin:** `ADMIN_CODE` unset or <16 chars → admin 503,
  public site keeps working. No default code. Safe to deploy before the
  code is set.
- **DB-backed admin throttling:** 10 failures/15 min per IP-hash,
  100/15 min global; only a salted HMAC IP hash stored, pruned after 24h.
  Timing-safe comparison, security headers, 413 on oversize bodies.

## Environment variables (names only)

| Name | Who sets it | Notes |
|---|---|---|
| `ADMIN_CODE` | **Hashir only**, in Netlify site settings | ≥16 chars. Until set, admin = 503. |
| `THROTTLE_SALT` | Optional | If unset, derived from `ADMIN_CODE`. |
| `NETLIFY_DB_URL` | Netlify automatically | Do not set manually. `@netlify/database` in package.json triggers provisioning. |

## Local test

```
npm install
npm test        # handler flows + real migration/seed/store on pg-mem
npm run build   # file/syntax/secret verification
```

## Deploy — credit discipline first

Free plan: **300 credits/month shared team-wide**. Production deploy =
**15 credits**; previews free. Never auto-deploy on push; batch changes;
preview first, then ONE production deploy. Weekly PBS updates go through
the admin page (a function call), **not** a redeploy — that is the point
of the database.

```
cd mehngai-index-netlify
npm install && npm test
netlify sites:create --name mehngai-index   # or: netlify link
# Hashir sets ADMIN_CODE in dashboard > Site configuration >
# Environment variables (his own long random code, 16+ chars).
netlify deploy --build          # FREE preview; test draft URL:
#   /            stale banner visible (seed week is old) + basket works
#   /health      latest_week_ended 2026-10-29, freshness.is_stale true
#   /api/spi     51 items, source "PBS SPI, week ended 29-10-2026"
#   /admin.html  wrong code 403 (or 503 if ADMIN_CODE unset)
netlify deploy --build --prod   # ONE production deploy = 15 credits
```

Dashboard-only route: import from Git (needs Hashir's approval to push) or
CLI above; build `npm run build`, publish `public`; then turn OFF automatic
production deploys and deploy manually only.

## Database / rollback

- Migrations in `netlify/database/migrations/`, applied on deploy; never
  edit an applied migration — add a new timestamped one.
- Preview DB branches fork production data — treat as real data.
- Rollback: dashboard → Deploys → previous deploy → Publish deploy.
  Data changes are forward-only via corrective migrations.
- After go-live, first real task: post the current PBS week in admin so
  the stale banner clears.

## Unproven until first preview deploy

Real Netlify Database provisioning/credit burn and platform routing are
only proven by the preview deploy. Local tests prove handler logic, SQL,
migration and seed (10 weeks, 5 quintiles, 51 items × 3 prices).

## Updates

Current version: **1.1.0** (2026-12-12). The app checks `public/version.json`
on load and every 30 minutes (`public/update.js`); when a newer version is
published, visitors see a "New version available" banner and a footer chip
(`v1.1.0 · Check for updates`) for a manual check. "Update now" clears Cache
Storage, unregisters any service worker and reloads with `?v=<new version>`.

On **every push**, bump all three together: `version` in
`public/version.json`, `APP_VERSION` in `public/update.js`, and `version` in
`package.json` (plus `buildDate`/`notes` in `version.json`). If they drift,
visitors either never see the banner or see it forever.

Netlify credit freeze: this code is pushed to GitHub only — **no Netlify
deploy was made for v1.1.0**. The update feature goes live on the site after
the Vercel move / Netlify credit reset, whichever publishes this code first;
until then the live site does not have it yet.
