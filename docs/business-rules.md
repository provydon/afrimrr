# AfricanMRR Business Rules

The rules the AfricanMRR platform lives by, written down so a new engineer (or an AI agent) working
on this codebase does not have to rediscover them by reading every model and controller. AfricanMRR
is a **verified-MRR leaderboard, directory and marketplace for African startups** — a TrustMRR-style
product. A founder connects a read-only API key from a payment provider (Paystack, Flutterwave or
Stripe), the platform reads revenue straight from that provider, normalizes it to a monthly USD
figure, and publishes a tamper-proof, always-live number on a public leaderboard, directory,
startup/founder profiles, an embeddable badge, a JSON API and an MCP server.

**How to use this file**

- Read the sections that touch what you are changing — startups, the MRR engine, money, the public
  surfaces, badges/API/MCP, snapshots, roles, tenancy, social, newsletter — before you write code.
- Each rule names **where it lives** in code so you can verify it and find the blast radius. Rules
  are stated the way the code actually behaves, not the way the README describes a feature.
- Where the code is genuinely ambiguous, inconsistent, or diverges from the README, the rule is
  **not** asserted — it is logged under **Open questions** at the end instead.

A note on vocabulary. **"Founder" / "owner"** means the `User` who created a `Startup` (its
`user_id`). **"Admin"** means a `User` with `is_admin = true` — a platform staff member who reaches
the `/admin` back office. **"Connection"** means one `Connection` row: a single provider's encrypted
API key attached to a startup. **"Verified MRR"** is the integer `mrr_usd` (USD cents) that the sync
engine computes and stamps on the startup. There are no teams, no org layer, and no end-customer
accounts — the only logged-in actor is a founder or an admin.

A note on what "MRR" actually measures. The README says the platform reads "active subscriptions
directly from the provider" and normalizes plan intervals. **The running code does not do that.**
Every connector sums **successful transaction volume over the trailing 30 days** and converts it to
USD; nothing reads a subscription object, and the interval-normalization engine is dead code. §3 and
§4 describe the real behaviour; the mismatch is logged under Open questions. Read §3 before trusting
any variable named `active_subscriptions`.

This is **not** a skeleton — it is a working app with a real sync engine, public surfaces, a
scheduler, social announcements and a newsletter. The gaps are specific and are called out below.

---

## 1. Startups & their lifecycle

**1.1 A startup belongs to exactly one founder.** Every `Startup` carries a `user_id`
(`startups.user_id`, `foreignId->constrained()->cascadeOnDelete()`), set to `$request->user()->id`
on create (`StartupController::store`). Deleting the user cascades the startups away. There is no
sharing or co-ownership (§9).

**1.2 A startup is identified publicly by a slug, assigned once at creation.**
`Startup::uniqueSlug` slugs the name and appends `-1, -2, …` until unique (`slug` is
`unique()`); `getRouteKeyName()` returns `slug`, so every public route binds by slug. The slug is set
in `store()` and **never re-derived on rename** — editing the name leaves the old slug in place.

**1.3 Creating a startup immediately routes the founder to connect a provider.**
`StartupController::store` redirects to `startups.connections` with "Connect a payment provider to
verify your MRR." A startup with no connection is unverified and shows whatever MRR (if any) was
entered manually (§1.5).

**1.4 A startup carries category, country, and a set of visibility flags.** `category` and `country`
are validated against `config('mrr.categories')` / `config('mrr.countries')` (`StartupController::validateData`),
default `other` / `NG`. The flags are all booleans: `is_public` (default true), `is_anonymous`
(default false), `is_for_sale` (default false), and `is_demo` (default false, never set by the app —
only by seeders). Each flag gates a different surface — see §5, §6, §7.

**1.5 Manual MRR is a fallback, and only applies while no provider is connected.**
`StartupController::fill`: if the startup has **no** connections and `manual_mrr_amount` is supplied,
it stores `mrr_local` (minor units), `display_currency`, computes `mrr_usd` via `CurrencyConverter`,
sets `verification_source = 'manual'` and **`is_verified = false`**. The moment a provider is
connected, the sync engine owns the numbers and overwrites them (§3); manual input is ignored
(`$hasConnections` guard). Manual MRR is therefore explicitly *unverified* and the badge/labels say
"LISTED", not "VERIFIED" (§6.1).

**1.6 Editing and deleting are owner-gated.** `edit`, `update`, `destroy` all call
`authorizeOwner` (`abort_unless($startup->user_id === $request->user()->id, 403)`). Deletion is a
hard delete — `Startup` has no `SoftDeletes`.

**1.7 `asking_price_usd` is stored in USD cents.** The edit form takes dollars and the controller
multiplies by 100 (`(int) round($data['asking_price_usd'] * 100)`); the edit view divides back by
100 for display. It is nullable and only meaningful when `is_for_sale` is true (§7).

---

## 2. Founders, authentication & profiles

**2.1 Authentication is Laravel Fortify with passkeys and 2FA.** `User` implements `PasskeyUser` and
uses `PasskeyAuthenticatable`, `TwoFactorAuthenticatable` (`User` class). Registration runs through
`Actions\Fortify\CreateNewUser`, which validates profile + password rules and creates the user.
Dashboard and admin routes sit behind `auth` + `verified` (`routes/web.php`); the security page is
additionally behind `RequirePassword` (`routes/settings.php`).

**2.2 Every user gets a unique public username at registration.** `CreateNewUser` force-sets
`username = User::uniqueUsername($name)` (slug + `-1, -2, …` until unique). `publicUsername()` falls
back to `'user-'.$id` if the username is ever blank. The username is the key for the public founder
page `/founders/{username}` (§5.4).

**2.3 A founder's public profile fields are optional and self-managed.** `headline`, `bio`,
`avatar_url`, `twitter`, `website` (migration `2026_10_16_100001`) are editable in Settings and
surfaced on founder/startup profiles. `twitter` is also used to read a live follower count (§5.4,
§10).

**2.4 `is_admin` is a plain boolean column.** Defaulted false (`2026_10_16_100001`), cast boolean.
It is the *only* role flag in the system (§8).

---

## 3. The MRR verification engine

This is the heart of the product. The orchestrator is `App\Actions\SyncStartup`; the per-provider
readers are in `app/Services/Mrr`.

**3.1 "Verified MRR" is the trailing-30-day successful transaction volume, summed across all
connected providers and converted to USD.** Each `ProviderConnector::fetch` pulls the last 30 days of
**successful transactions** from the provider and returns an `MrrResult` of USD cents plus per-currency
local minor units (`ProviderConnector` docblock; `MrrResult`). It is **not** a subscription count and
**not** interval-normalized — see §3.6 and Open questions.

**3.2 Each provider is read differently, but all return the same 30-day-volume shape.**
  - **Paystack** (`PaystackConnector`): one call to `/transaction/totals?from=…&to=…`, reads
    `data.total_volume_by_currency[]` (minor units per currency) and `data.total_transactions`. No
    pagination.
  - **Stripe** (`StripeConnector`): paginates `/charges` (`limit=100`, `created[gte]`, cursoring on
    `starting_after`), counting only charges with `status === 'succeeded'` **and** `paid === true`,
    and nets out refunds (`amount − amount_refunded`), skipping non-positive nets.
  - **Flutterwave** (`FlutterwaveConnector`): paginates `/transactions?status=successful`, re-checks
    `status === 'successful'` per row, and converts major-unit amounts to minor by `×100`.
  A `401` from any provider throws a `ConnectorException` with a "rejected the API key" message; any
  other non-2xx throws with the status + body. `ConnectorFactory::make` maps the provider string to
  the class and throws for anything outside `paystack|flutterwave|stripe`.

**3.3 `active_subscriptions` is a misnomer — it holds a transaction count.** Every connector sets
`MrrResult::activeSubscriptions` to the number of transactions counted in the 30-day window
(Paystack's `total_transactions`; Stripe/Flutterwave's loop `$count`), and `add()` always passes
`subs = 0` per currency. `SyncStartup` copies it to `startups.active_subscriptions`, and the social
post correctly labels it "Transactions (30d)" (`StartupAnnouncer::compose`). Treat the column, the
model property, and the profile field named `active_subscriptions` as **transaction count**, not a
subscriber count.

**3.4 Sync aggregates across connections and only the ones that succeed count.** `SyncStartup::handle`
loops the startup's connections, sums `usdCents`, `activeSubscriptions`, and per-currency local minor
units from each successful `fetch`, and marks that connection `status = active` with `last_synced_at`.
A failing connection is caught, recorded `status = error` with `last_error`, logged, and **excluded
from the total**.
  - If **every** connection fails, the sync returns `ok = false` and **leaves the startup's existing
    numbers untouched** (`$verifiedSources === []` guard).
  - If **at least one** succeeds, the startup is overwritten with the sum of *only the successful*
    sources. A provider that errors on a given run therefore silently drops its contribution until it
    recovers (see Open questions).

**3.5 A successful sync stamps the startup verified and records the source.** `SyncStartup::handle`
`forceFill`s `mrr_usd`, `mrr_local`, `display_currency`, `active_subscriptions`, `is_verified = true`,
`last_synced_at`, and `verification_source = ` the single provider name when exactly one succeeded,
else `'multiple'`. Then it snapshots (§3.8), recomputes growth (§3.9), saves, and may announce (§10).

**3.6 Interval normalization exists but is dead code.** `Mrr\IntervalNormalizer` (daily→annual →
monthly) is referenced only by its own unit test — no connector or action calls it
(`grep` across `app/` finds usages only in `IntervalNormalizer.php` and `IntervalNormalizerTest.php`).
Because MRR is measured as raw 30-day volume, there is nothing to normalize. Do not assume plan
intervals are being converted anywhere in the live path (Open questions).

**3.7 Display currency is the currency with the largest local share.** `MrrResult::displayCurrency`
`arsort`s `localByCurrency` and returns the top key (defaulting `USD` when empty);
`displayLocalMinor()` returns that currency's summed minor units. So `mrr_local` + `display_currency`
represent the single dominant currency, while `mrr_usd` is the true cross-currency total.

**3.8 Snapshots are one-per-day and idempotent.** `SyncStartup::snapshot` upserts an `MrrSnapshot`
keyed by `captured_on = today` (`mrr_snapshots` has `unique(startup_id, captured_on)`), matching with
`whereDate` so repeated same-day syncs update the same row regardless of SQLite-vs-Postgres time
storage. Snapshots are the source of the profile sparkline (§5.3) and growth.

**3.9 Month-over-month growth compares today against the newest snapshot ≥28 days old.**
`SyncStartup::monthOverMonthGrowth`: take the latest snapshot on/before `today − 28 days`; if none,
or its `mrr_usd <= 0`, growth is `null`; else `round((now − then) / then × 100, 2)`. Stored in
`mom_growth` (`decimal(8,2)`, cast float). A startup younger than ~28 days, or one whose month-ago MRR
was zero, has no growth figure.

**3.10 Connections, their keys, and disconnect.** A `Connection` is `unique(startup_id, provider)`;
`ConnectionController::store` `updateOrCreate`s by provider (so re-connecting a provider replaces the
key) with `status = pending`, then runs a synchronous `SyncStartup` so the founder gets instant
success/failure feedback. `credentials` is cast `encrypted` (stored encrypted at rest in a `text`
column). Disconnecting a provider deletes its connection, and when the **last** connection is removed
the startup flips `is_verified = false` and `verification_source = null` — but its **last-synced
`mrr_usd`/`mrr_local` numbers are left in place** (`ConnectionController::destroy`; see Open questions).

---

## 4. Money & currency — principles

**4.1 All money is stored as integers in minor units — there is no float-money bug here.**
`mrr_usd` and `asking_price_usd` are USD **cents**; `mrr_local` is the display currency's **minor
units**; both are `unsignedBigInteger` (migration `2026_10_16_100002`). This is deliberate and is the
opposite of the sibling projects' float problem. Keep it integer; convert to major units only at the
display boundary (`Support\Money`). The one non-integer money-ish column is `mom_growth`
(`decimal(8,2)`), which is a percentage, not an amount.

**4.2 Currency conversion is FX-rate × minor units, assuming 2-decimal currencies.**
`CurrencyConverter::toUsdCents($localMinor, $currency)` = `round(localMinor × rate)`, where `rate` is
USD-per-one-unit. The class assumes every supported currency has 2 decimals, so a minor→minor
conversion uses the same multiplier as major→major (`CurrencyConverter` docblock). (XOF/XAF are
in reality zero-decimal currencies — see Open questions.)

**4.3 FX rates are live-fetched daily and cached, with config placeholders as the only fallback.**
`FxRates::refresh` hits `config('mrr.fx_source')` (expects `{result:"success", rates:{CUR:per-USD}}`),
inverts each `units-per-USD` into `USD-per-unit`, keeps only the currencies listed in `config('mrr.fx')`,
and caches the map for 25 hours under `FxRates::CACHE_KEY`. `CurrencyConverter::rate` prefers the live
cached rate, then the `config('mrr.fx')` placeholder, then `1.0` for an unknown currency. The
`fx:refresh` command runs daily at 05:30 (`routes/console.php`), before the hourly sync.

**4.4 The set of supported currencies is exactly `config('mrr.fx')`.** That table doubles as the FX
fallback and the allow-list: the manual-MRR form validates `manual_mrr_currency` against its keys,
`FxRates` only keeps those keys, and `CurrencyConverter::isSupported` tests membership. It covers USD,
EUR, GBP and the African currencies (NGN, GHS, KES, ZAR, EGP, XOF, XAF, RWF, UGX, TZS, ZMW, MAD, ETB).

**4.5 Display formatting lives in `Support\Money`.** `format()` renders minor units with the
currency symbol (2 decimals only when the major amount is `< 100` and not whole, else 0 decimals);
`usd()` is `format(..., 'USD')`; `compactUsd()` gives `$12.5K` / `$3.2M` for cards and badges. ARR on
profiles is simply `mrr_usd × 12` (`StartupPresenter::profile`).

---

## 5. Public surfaces — leaderboard, directory, profiles

All read-only public pages render through Inertia and shape their data with `Support\StartupPresenter`.

**5.1 `is_public` is the master switch for every public surface.** The `scopePublic`
(`where is_public = true`) guards the leaderboard, directory, marketplace, startup profile, badge,
public API and MCP. A non-public startup appears only on its owner's dashboard and in the admin back
office.

**5.2 The leaderboard is the top 100 public startups with positive MRR, by MRR desc.**
`LeaderboardController::index`: `public()->where('mrr_usd','>',0)->orderByDesc('mrr_usd')->limit(100)`,
optionally filtered by `category`, each row carrying a 1-based `rank`. It does **not** require
`is_verified` (manually-listed startups with MRR rank too) and does **not** exclude `is_demo` (§11).

**5.3 A startup profile is public-and-not-anonymous only.** `StartupProfileController::show`
`abort_unless($startup->is_public && ! $startup->is_anonymous, 404)`. It renders the full
`StartupPresenter::profile` shape: card fields plus description, website, founded year,
`active_subscriptions`, ARR, and the full snapshot `history` (date + `mrr_usd`) for the sparkline. It
also shares OG meta (title/description/image) for social unfurls and builds the badge embed snippet.

**5.4 The founder page aggregates a founder's public startups.** `FounderProfileController::show`
resolves the `User` by `username` (`firstOrFail`), lists their `is_public` startups as cards, and
sums MRR/ARR + counts total/verified. It also fetches a live X/Twitter follower count via
`TwitterProfile` (§10). Note it includes the founder's **anonymous** startups as "Anonymous Startup"
cards, tying their MRR to a named founder (see Open questions).

**5.5 Anonymous startups rank but hide their identity.** `StartupPresenter::card` replaces
`name` with `'Anonymous Startup'` and nulls `slug`, `tagline`, `logo_url` when `is_anonymous` — the
identity never leaves the server, so there is nothing to un-blur client-side. Anonymous startups
therefore **do** appear on the leaderboard, directory and marketplace (ranked, blinded) but have no
clickable profile (§5.3) and no API/MCP detail (§6.3).

**5.6 The directory is a filtered, paginated browse.** `StartupDirectoryController::index`:
`public()` with optional `q` (name/tagline `LIKE`), `category`, `country`, sorted by `mrr` (default),
`recent` or `growth`, paginated 24. Unlike the leaderboard it does **not** require `mrr_usd > 0`, so
zero-MRR public startups are listed. The `q` name match runs against the real `name` column even for
anonymous startups (see Open questions — an identity-confirmation leak).

---

## 6. Badges, the public JSON API & the MCP server

**6.1 The badge is an always-live SVG, rendered for any public startup.**
`BadgeController::svg` `abort_unless($startup->is_public, 404)` — note it does **not** exclude
anonymous startups. It shows the compact MRR and a label/colour that depends on verification:
`is_verified` → green "VERIFIED MRR" with a check; otherwise grey "LISTED MRR". Cached
`public, max-age=3600`. The embed snippet on the profile wraps the badge image in a link back to the
profile (`StartupProfileController`).

**6.2 The public JSON API is unauthenticated and read-only.** `routes/api.php` exposes
`GET /api/startups` (`index`), `GET /api/leaderboard`, `GET /api/startups/{startup}` (`show`) — all
`public()`-scoped. `index` can filter `verified`/`category`, orders by MRR desc, and paginates
(`per_page` capped at 100). `show` `abort_unless(public && !anonymous, 404)`. The README documents
only `/api/startups` and `/api/startups/{slug}`; `/api/leaderboard` is live but undocumented. JSON
error rendering is enabled for `api/*` (`bootstrap/app.php`).

**6.3 The MCP server is unauthenticated, read-only, JSON-RPC 2.0 over HTTP.** `Mcp\McpController`
handles `POST /mcp` (CSRF-exempt, `bootstrap/app.php`) and `GET /mcp` (info). It implements
`initialize`, `ping`, `tools/list`, `tools/call`, supports batched requests and notifications, and
declares protocol `2024-11-05`. Tools: `search_startups` (name/tagline/category/country, limit ≤100
default 20), `get_startup` (by slug, `public` + `is_anonymous = false` only), and `leaderboard`
(public + `mrr_usd > 0`, limit ≤100 default 20). It exposes the same public data as the web surfaces
and, like the directory, filters search on the real `name` even for anonymous startups.

**6.4 OG images are server-generated per startup.** `OgImageController` backs `/og/startups/{slug}.png`
for the social-unfurl card; the profile shares its URL as `ogImage` (`StartupProfileController`).

---

## 7. The marketplace

**7.1 A listing is a public startup flagged for sale with an asking price.**
`MarketplaceController::index`: `public()->where('is_for_sale', true)->whereNotNull('asking_price_usd')`,
sortable by `recent` (default, `updated_at`), `price`, or `mrr`. There is **no transaction, escrow,
offer or messaging mechanism in the codebase** — the marketplace is a listing board only; buying a
startup happens off-platform.

**7.2 The revenue multiple is asking price over annual run-rate.** `Startup::revenueMultiple` =
`round(asking_price_usd / (mrr_usd × 12), 1)`, returning `null` unless the startup is for sale, has an
asking price, and has positive MRR. It is surfaced on cards (`StartupPresenter::card`).

---

## 8. Roles, permissions & who sees what

**8.1 There are exactly two roles: founder and admin.** A founder is any `User`; they see and act on
**only their own** startups and connections — every owner-scoped controller calls `authorizeOwner`
(`StartupController`, `ConnectionController`) and the dashboard reads `$request->user()->startups()`
(`DashboardController`). An admin is a `User` with `is_admin = true`, enforced by the `admin`
middleware alias → `EnsureUserIsAdmin` (`abort_unless($request->user()?->is_admin === true, 403)`).

**8.2 The admin back office is a thin moderation surface.** Under `/admin` (`auth` + `verified` +
`admin`): an overview of platform stats (`OverviewController` — subscriber/startup/verified/anonymous/
for-sale counts and total verified MRR), a startup list that can toggle `is_public`/`is_anonymous` and
delete (`Admin\StartupController` — it binds by `{startup:id}`, and its list is the **only** query that
sees non-public startups), subscriber listing/export, and a newsletter test send
(`Admin\NewsletterController`). Admins **cannot** edit a startup's MRR, category, or connections — those
stay with the owner and the sync engine.

**8.3 Fees, raw keys and internal numbers are never exposed.** The platform charges nothing and holds
no funds — there is no fee, payout, or billing logic anywhere (it is not a payment processor, it only
*reads* providers). Provider `credentials` are encrypted and never returned to any surface; only
`status`, `last_error` and `last_synced_at` of a connection are shown, and only to the owner.

**8.4 The public, unauthenticated surfaces expose only already-public, blinded data.** Leaderboard,
directory, marketplace, profiles, badge, JSON API and MCP are all reachable without login; their only
gate is `is_public` (plus `!is_anonymous` for detail views). Safety comes from scoping, not auth —
there is no write surface among them except the newsletter subscribe (§11).

---

## 9. Multi-tenancy & ownership

**9.1 The `User` is the whole tenant; every domain row hangs off a startup, which hangs off a user.**
`User hasMany Startup`; `Startup hasMany Connection` and `hasMany MrrSnapshot`; all three foreign keys
are `constrained()->cascadeOnDelete()` (create migrations), so deleting a user removes their startups,
connections and snapshots cleanly. Foreign keys here **do** carry DB constraints and cascades — the
"Postgres doesn't auto-index FKs" footgun from sibling projects is avoided by using `constrained()`
throughout.

**9.2 Scope every query to the owner on private surfaces, and to `is_public` on public ones.** The
dashboard and connection/startup management always go through `$request->user()->startups()` or
`authorizeOwner`; the public controllers always start from `Startup::public()`. The one query that
deliberately sees everything is the admin startup list (§8.2).

**9.3 Subscribers and FX rates are the only non-tenant data.** `Subscriber` rows are global (unique by
email) and belong to no user (§11). The FX cache is a single global map (§4.3). Everything else is
owned.

---

## 10. Social announcements

**10.1 A startup is announced once, the first time it has verified MRR.** `SyncStartup::maybeAnnounce`
dispatches `AnnounceStartup` only when `config('social.enabled')`, the startup is `is_public`,
`announced_at === null`, and `mrr_usd > 0`. `StartupAnnouncer::announce` re-checks via `shouldAnnounce`
(which additionally requires `is_verified`), posts, and stamps `announced_at` so repeat syncs never
post twice. A post failure is caught and logged and does **not** set `announced_at` (so it can retry on
a later sync).

**10.2 Announcements are off by default and pluggable.** `config('social.enabled')` defaults false
(env `SOCIAL_ANNOUNCE`), and `config('social.driver')` is `log` (safe default, `LogPoster`) or
`twitter` (`TwitterPoster`, X API v2 OAuth 1.0a). `SocialPosterFactory` throws if the twitter driver is
selected without all four OAuth credentials. The composed post states MRR and **"Transactions (30d)"**
— corroborating §3.3 that the count is transactions, not subscribers.

**10.3 Founder follower counts are read app-only.** `TwitterProfile` uses the app-only bearer token to
read public follower counts for the founder page (§5.4); this is independent of the announcement
credentials.

---

## 11. Newsletter & subscribers

**11.1 Anyone can subscribe; it is idempotent and the email is normalized.**
`Public\SubscriberController::store` validates email + optional source and `firstOrCreate`s by
lower-cased, trimmed email (`subscribers.email` is `unique`), defaulting `source = 'popup'`. Signing up
twice is not an error. There is **no** double-opt-in confirmation step.

**11.2 Unsubscribe is a tokened, idempotent GET.** Each subscriber gets a random 48-char
`unsubscribe_token` at creation (`Subscriber::booted`), which is its route key
(`getRouteKeyName`). `UnsubscribeController` stamps `unsubscribed_at` (only if currently subscribed)
and shows a confirmation view. The `subscribed()` scope is `whereNull('unsubscribed_at')`.

**11.3 The weekly report covers only genuine, named, revenue-bearing startups.**
`Newsletter\WeeklyReport::build` sources everything from `base()` = `public()->real()` (non-demo) +
`is_anonymous = false` + `mrr_usd > 0`, producing Top 5, Newcomers (created in the last 7 days),
and fastest-growing (`mom_growth > 0`) lists plus totals. `SendWeeklyNewsletter` skips the send
entirely if there is no content or no subscribers, supports `--dry`, queues `WeeklyReportMail` to each
`subscribed()` address in chunks of 200, and stamps `last_sent_at`. Scheduled Mondays 09:00
(`routes/console.php`).

---

## 12. Scheduling & background work

**12.1 Three scheduled commands drive the platform (`routes/console.php`).**
  - `fx:refresh` — daily 05:30, refreshes the FX cache before syncs (§4.3).
  - `mrr:sync` — **hourly**, the core refresh (§12.2).
  - `newsletter:send-weekly` — Mondays 09:00 (§11.3).
  All three use `withoutOverlapping`.

**12.2 `mrr:sync` fans out one queued job per connected startup.** `SyncMrrCommand` plucks the ids of
startups that `whereHas('connections')` and dispatches a `SyncStartupMrr` job for each (or runs them
synchronously with `--now`). `SyncStartupMrr` (`tries = 2`, `timeout = 120`) loads the startup and
calls `SyncStartup` (§3). Startups with no connection are never synced — their numbers come only from
manual MRR (§1.5).

**12.3 Side effects are queued, not inline.** The announcement (`AnnounceStartup`, `tries = 2`) and the
newsletter sends are queued; provider HTTP reads happen inside the sync job, not in a web request
(except the synchronous feedback sync on connect, §3.10). Deploy runs a web + worker + Postgres stack
(`render.yaml`, README).

---

## Open questions

These are places where the code is genuinely ambiguous, inconsistent, or diverges from the README.
They are **not** asserted as rules above.

- **The product measures transaction volume, not MRR/subscriptions — and says otherwise.** The
  README promises "active subscriptions directly from the provider," interval normalization
  (daily→annual), and "no vanity metrics," but every connector sums the **trailing-30-day successful
  transaction volume** (`PaystackConnector`, `StripeConnector`, `FlutterwaveConnector`) and
  `IntervalNormalizer` is never called (dead code). A startup with lumpy one-off charges, a refund
  spike, or a big invoice in the window will show a "MRR" that is neither monthly nor recurring. Is
  the volume proxy the intended definition, or is subscription-reading unfinished? This is the single
  most load-bearing unsettled decision in the codebase.

- **`active_subscriptions` is a transaction count under a subscriber name.** The column, model
  property and public profile field all suggest subscribers; the value is a 30-day transaction count
  (§3.3). Rename, or compute real subscriber counts?

- **A provider that errors mid-sync silently lowers a startup's MRR.** When one of several connections
  fails, `SyncStartup` overwrites the startup with the sum of only the *successful* sources and keeps
  `is_verified = true` (§3.4). A transient Stripe 500 therefore drops the Stripe slice from the public
  number until the next good run. Intended, or should a partial failure preserve the last-good total
  for the failed source?

- **Disconnecting the last provider leaves stale MRR on display.** `ConnectionController::destroy`
  clears `is_verified`/`verification_source` but not `mrr_usd`/`mrr_local` (§3.10), so the badge flips
  to "LISTED" while still showing the last verified figure indefinitely. Should disconnect zero the
  numbers, or is persisting the last-known value deliberate?

- **`is_demo` is excluded inconsistently.** Only the homepage (`HomeController`) and the weekly report
  (`WeeklyReport`) apply `->real()`. The leaderboard, directory, marketplace, public JSON API and MCP
  all include demo startups (§5, §6). Either the public ranking is meant to show seeded fictional
  startups, or those surfaces are missing a `->real()` scope.

- **Anonymous identity can be confirmed via name search.** `StartupDirectoryController` and the MCP
  `search_startups` filter on the real `name`/`tagline` columns even for anonymous startups, so a
  `?q=<real name>` that returns an "Anonymous Startup" card confirms that startup is listed and
  reveals its MRR, country and category (§5.6, §6.3). The founder page also lists a founder's anonymous
  startups by MRR under their real name (§5.4). Is this acceptable, or should anonymous startups be
  excluded from name search and founder aggregation?

- **The badge renders for anonymous startups.** `BadgeController` gates only on `is_public`, not
  `is_anonymous` (§6.1) — but the badge is keyed by slug, and an anonymous startup's slug is nulled in
  every public card, so the URL is only reachable by someone who already knows the slug. Harmless, or a
  gap to close for consistency with the profile/API 404s?

- **Zero-decimal currencies are converted as if 2-decimal.** `CurrencyConverter` assumes every
  supported currency has 2 decimals (§4.2), but XOF and XAF (CFA francs) are zero-decimal in reality.
  If a provider reports CFA amounts in true minor units, the conversion is off by 100×. Which minor-unit
  convention do Paystack/Flutterwave actually return for XOF/XAF?

- **The slug never follows a rename.** `uniqueSlug` runs once at creation and `update()` never
  re-slugs (§1.2), so a renamed startup keeps a stale slug in its public URL, badge and embed. Intended
  permalink stability, or a missed update?

- **`/api/leaderboard` is undocumented.** It is live and public (`routes/api.php`, §6.2) but absent
  from the README's API list. Document it, or was it meant to be internal?

- **No marketplace transaction path.** `is_for_sale` + `asking_price_usd` produce a listing only;
  there is no offer, escrow, contact or sale-completion mechanism in code (§7.1). Is buying entirely
  off-platform by design?

- **MCP protocol version is pinned to `2024-11-05`** (`McpController::PROTOCOL`) while sibling projects
  speak newer revisions. Fine for the read-only tool set, but worth a deliberate bump decision.
