# afrimrr (AfricanMRR) — project guide

A **verified-MRR leaderboard, directory and marketplace for African startups**. A founder
connects a payment provider (Paystack / Stripe / Flutterwave); the app pulls their recent
revenue, publishes a verified metric on a public leaderboard and directory, and exposes it via
badges, a public JSON API, and an MCP server.

**Stack:** Laravel 13 · PHP 8.5 · Inertia + Vue · SQLite (tests) · Postgres in prod (Render,
Octane/FrankenPHP). Public domain: africanmrr.com.

## Everyday commands

```bash
composer setup          # install + .env + key:generate + migrate + npm install + build
php artisan serve       # http://localhost:8000
npm run dev             # Vite assets

composer ci:check       # exactly what CI runs: lint/format + type-check + tests (+ Pint)
php artisan test        # tests only (SQLite :memory:)
vendor/bin/pint         # PHP formatting
```

New here? Read **CONTRIBUTING.md** for full setup and the PR workflow.

## Key docs
- **CONTRIBUTING.md** — setup + branch→PR→self-merge workflow + definition of done
- **REVIEW.md** — the bar every PR must meet (the automated review enforces it)
- **docs/business-rules.md** — how the product actually works (MRR verification, leaderboard,
  directory, badges/API/MCP, marketplace, anonymity) — read before touching the sync engine
- **docs/deploy.md** — deploy runbook (merge to `main` → Render auto-deploys)

## Review bar
Every PR must meet **REVIEW.md**; the automated review enforces it. A PR is mergeable only when
CI is green and you've resolved the review. Merging to `main` deploys to prod (see deploy doc).

## Conventions & gotchas (grounded in the code)
- **"MRR" today = trailing-30-day successful *transaction volume*, not recurring revenue.** All
  three connectors sum 30-day volume; the interval-normalizer is dead code and
  `active_subscriptions` actually holds a transaction count. Know this before you touch the sync
  engine or the public metric (see `docs/business-rules.md` open questions).
- **A provider erroring mid-sync silently lowers public MRR** while `is_verified` stays true —
  partial syncs must not publish a wrong-but-trusted number.
- **Anonymity is load-bearing.** Anonymous startups must not leak their real `name` through
  search, the directory, the JSON API, the MCP `search_startups` tool, or founder pages.
- **`is_demo` (seeded fictional) rows must be filtered consistently** across every public
  surface — today only the homepage and newsletter exclude them.
- Money is stored as **integer minor units** (`unsignedBigInteger`) — keep it that way, never
  float; mind zero-decimal currencies (XOF/XAF).
- FKs use `constrained()->cascadeOnDelete()` — keep them indexed.
- Migrations must have a working `down()`.

## Where things live
- Models: `app/Models` · Controllers: `app/Http/Controllers` (+ `Api`) · Jobs: `app/Jobs`
  (e.g. `SyncStartup`) · MRR connectors: `app/Mrr` · MCP: the MCP server surface
- Migrations: `database/migrations` · Tests: `tests/Feature`, `tests/Unit`
