# Deploy runbook — afrimrr (AfricanMRR)

How afrimrr gets to production, and how you ship safely on your own.

---

## 1. TL;DR — how you deploy

**Deploying = merging a green, reviewed PR into `main`.** There is no separate deploy step —
Render watches `main` and auto-deploys on every push.

1. Open your PR (see CONTRIBUTING.md).
2. CI green (`ci` job) + Claude review resolved.
3. Merge to `main`.
4. Render builds and deploys **both** the web and worker services automatically. Watch it (§3).

`main` is branch-protected, so you can't merge something red — that's the net that lets you
deploy without a gatekeeper.

---

## 2. What's running in production

Defined in [`render.yaml`](../render.yaml) — Render, branch `main`:

| Service | Type | Notes |
|---------|------|-------|
| `afrimrr-web` | web | The app — runs **Octane (FrankenPHP)**, **migrates on boot** |
| `afrimrr-worker` | worker | Queue worker (MRR syncs and other jobs run here) |
| `afrimrr-db` | database | Render-managed **PostgreSQL** (prod DB; local dev + tests use SQLite) |
| `afrimrr-env` | env group | Shared env vars / secrets (provider keys) wired into both services |

**On each deploy** the web service **runs migrations on boot** — so your migrations apply
automatically. The worker service also redeploys on every push to `main`; after a job-contract
change, confirm the worker picked up the new code.

---

## 3. Watching a deploy

- **Render dashboard** → `afrimrr-web` (and `afrimrr-worker`) → **Events** (deploy status) and
  **Logs**.
- Done when both services show **Live** on your commit SHA.
- After deploy, sanity-check the public leaderboard loads and a sync enqueues.

---

## 4. Safety — read before shipping

- **Never push directly to `main`** — always via a PR (it's protected anyway).
- **Never merge red CI** to get something out.
- **The public MRR number is the product.** A change to the sync engine or the metric can make
  the public figure wrong-but-trusted (partial-sync, demo-row leakage, anonymity leaks). Treat
  those paths as high-risk — see `docs/business-rules.md`.
- **Migrations run on live data** — reversible `down()`, no destructive changes without a
  backfill plan.
- **Secrets/config** (Paystack/Stripe/Flutterwave keys) live in the **`afrimrr-env` group** on
  Render, never in the repo.

---

## 5. Rolling back

1. **Fastest:** Render dashboard → `afrimrr-web` → **Manual Deploy → Rollback** to the last
   known-good commit. Roll back the worker too if the bad change touched a job.
2. **Via git:** `git revert` the bad PR, merge — Render auto-deploys the revert.

A rollback of the image does **not** undo a bad migration — you may need its `down()` or a
fix-forward. Don't guess on the production database; ask a maintainer.

---

## 6. First-time access checklist

- [ ] You can merge to `main` (write access + protection lets you self-merge when green).
- [ ] You can see the Render dashboard for `afrimrr-web`, `afrimrr-worker`, `afrimrr-db`.
- [ ] You know where the `afrimrr-env` group is (provider keys).
- [ ] You've shipped one tiny safe change end-to-end and watched both services go Live.
