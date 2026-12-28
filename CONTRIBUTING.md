# Contributing to afrimrr (AfricanMRR)

From a fresh machine to a merged pull request. Read it once end to end. The workflow is built
so you can ship on your own — CI and an automated review check your work before anything merges.

---

## 1. One-time setup

**You'll need:** PHP 8.5, Composer, Node 22, and Git. Local dev and tests use **SQLite** — no
database server needed.

**Secrets you get from the maintainer** (not in the repo): Paystack / Stripe / Flutterwave
**test** credentials, for the MRR-verification connectors.

```bash
git clone https://github.com/provydon/afrimrr.git
cd afrimrr

composer setup     # install + .env + key:generate + migrate + npm install + build
# Edit .env: add the payment-provider test keys the maintainer gives you.

php artisan serve  # http://localhost:8000
npm run dev        # Vite assets, hot reload
```

For queued work locally (the MRR sync runs via jobs): `php artisan queue:work`.

---

## 2. Before you write code

- Read **CLAUDE.md** (stack, commands, gotchas) and **REVIEW.md** (the bar your PR must meet).
- Read **docs/business-rules.md** before touching the sync engine, the public metric, or any
  public surface — the "MRR = 30-day volume", partial-sync, and **anonymity** rules there are
  load-bearing.

---

## 3. The workflow (branch → PR → self-merge)

```bash
git checkout main && git pull
git checkout -b <yourname>/<short-description>

# ... make the change ...

composer ci:check      # run EXACTLY what CI runs (lint + types + tests) before pushing
git add -p
git commit -m "fix(leaderboard): exclude demo startups from the public API"
git push -u origin HEAD
gh pr create --fill --base main
```

Commit messages: `type(scope): summary` (`feat`, `fix`, `chore`, `perf`, `refactor`, `test`,
`docs`). Keep PRs small and single-purpose.

---

## 4. What "done" means — and how deploy works

A PR is ready when **all three** hold:

1. ✅ **CI is green** — the `ci` job (`composer ci:check`: lint, type-check, Pint, tests).
2. ✅ **The automated Claude review is resolved** — address each inline comment or reply why
   it's fine. Don't merge over unaddressed findings.
3. ✅ **You've self-checked against REVIEW.md** — especially §2 (schema/money) and, for any
   change to the metric or a public surface, the anonymity + partial-sync rules.

When those hold, **you merge your own PR.** `main` is protected so you can't merge red.

**Deploying = merging to `main`.** Render auto-deploys on push to `main`; the web service runs
Octane (FrankenPHP) and migrates on boot. See **docs/deploy.md** for watching a deploy,
rollback, and the worker/queue.

> Never disable a test to go green. The published MRR number is the product — don't ship a
> change that can make it wrong-but-trusted.

---

## 5. Getting unblocked

- Re-run the review on a PR by commenting **`@claude review`**.
- Setup trouble (provider test keys, a failing connector) is a maintainer question — ask early.
- Found a bug outside your ticket? Open a Linear issue in the **afrimrr** project rather than
  fixing it inline.
