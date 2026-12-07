# AGENTS.md — Typing.sucks landing page

The entry point for any AI agent working in this repository. It overrides the
machine-level `~/AGENTS.md` where the two disagree.

Last verified against the tree: **2026-08-14**, `main` and `dev` both at `b4fcff5`.
A security audit on that date fixed the client-bundle beta-URL leak, tightened the
CSP, patched a dependency advisory, and added migration `0008`; the working
reference for day-to-day is **[`CLAUDE.md`](CLAUDE.md)**, which points back here.

---

## 1. What this repository is

The public web surface for Typing.sucks: the marketing site, the download page,
sign-in, pricing, the trust and legal pages, the B2B lead funnel, and the billing
plumbing. It is **not** a waitlist page any more, whatever the git history and the
old README said. Stable downloads are open to everyone. The beta link on
`/download` shows only to users with a Clerk flag, but the beta DMG file is public
on purpose (§4 rule 10).

**Stack:** Next.js 15 App Router · React 19 · TypeScript · Tailwind 4 (theme in `app/globals.css` `@theme`, no JS config) · Clerk ·
Supabase · Polar · Framer Motion · Three.js · pnpm 11 · Cloudflare Workers (OpenNext, `wrangler.jsonc`).

Live at **https://typing.sucks** (Cloudflare Workers, `pnpm cf:deploy`). (`whispermaster.app` is not registered; do not link it.) The Mac app it sells lives at
`../whisper-master/`; shared product and business docs are in `../docs/`.

**The product is named Typing.sucks** (owner decision D1, 2026-11-27). It was called
Whisper Master. Only the words a visitor reads changed. These keep the old name
because renaming one breaks a link, a cookie or an installed app: the R2 object
names in the download URLs (`WhisperMaster-<version>.dmg`), the Worker name
`whisper-master-landing-page` in `wrangler.jsonc`, the package name, the referral
cookie `whisper_master_ref`, the `whisper-master:dashboard` localStorage key, the
Supabase project id, the repo name and the paths into the Mac app repo.

## 2. Routes and what owns them

| Route | What it is |
|---|---|
| `/` | the marketing page, assembled from `components/sections/` |
| `/download` | stable DMG open to all. The beta DMG link shows only with `publicMetadata.betaAccess`, but the file is public (§4.10) |
| `/pricing` | published prices, PPP for India, **no Buy buttons while checkout is dormant** |
| `/for-teams` | the B2B lead form, deliberately with no sign-in gate |
| `/admin` | founder overview: account, beta and product-usage stats. Same gate |
| `/admin/beta` | the beta queue: who is waiting, and the approve/revoke control |
| `/admin/pipeline` | the lead pipeline. All three are gated by `ADMIN_USER_IDS` and fail closed with a 404 |
| `/roadmap` | public roadmap, data in `lib/content.ts` |
| `/trust`, `/privacy`, `/terms` | the disclosure surface, copy in `lib/legal.ts` |
| `/welcome`, `/sign-in`, `/sign-up`, `/sso-callback` | Clerk auth flow |
| `/r/[code]` | referral redirect |
| `/eval`, `/eval/[id]` | the published evaluation history, data in `lib/eval/` on Supabase |
| `/api/checkout`, `/api/portal`, `/api/webhooks/polar` | Polar billing |
| `/api/eval/ingest` | run upload, token-gated on `EVAL_INGEST_TOKEN`, fails closed |
| `/api/usage`, `/api/usage/[userId]`, `/api/notes` | the macOS app's sync, auth in `lib/sync/auth.ts` |

Library layout: `lib/billing/` (plans, entitlements, and `checkout.ts`: the
`server-only` Polar check that `/api/checkout`, `/api/portal`, `/pricing` and
`/welcome` share, so no page links to a billing route that would answer 503), `lib/clerk/` (beta flag),
`lib/beta/` (queue read, admin actions, shared row type), `lib/stats/` (usage
aggregation, pure derivations), `lib/leads/` (schema, scoring, stages, actions,
queries), `lib/waitlist/` (actions, queries, points), `lib/supabase/server.ts`,
plus `config.ts` (public product copy and the stable download URL),
`config.server.ts` (`server-only` values that must never reach the client
bundle — the beta download URL lives here), `content.ts`, `legal.ts`,
`pricing.ts`, `site.ts`, `analytics.ts`, `admin.ts`, `turnstile.ts`.

## 3. Build and gates

```bash
pnpm install
pnpm dev            # http://localhost:3000
pnpm build          # the real gate — it type-checks the whole app
node scripts/shoot.mjs   # Playwright screenshots of the site
```

**`pnpm build` passing is the gate.** There is no test suite. Use pnpm; an
`npm install` here is wrong. `pnpm lint` is *not* a gate: no ESLint config has
ever been added here, so `next lint` drops into its interactive setup prompt and
exits non-zero. Do not report it as a failure, and do not add a config to make
it pass without being asked.

**Verify visually before claiming a UI change.** Run the dev server and look, or
use the screenshot script. "It compiles" is not done.

**Seeing `/admin` locally takes two steps**, because it is gated and the local
database starts empty:

```bash
supabase start                              # needs OrbStack running
python3 scripts/seed-dev-admin.py seed      # fixture accounts + 30 days of usage
#   then put the printed user id in ADMIN_USER_IDS in .env.local, restart dev
node scripts/shoot-admin.mjs                # signs in and captures admin-shots/
python3 scripts/seed-dev-admin.py clean     # removes every +clerk_test fixture
```

Both scripts refuse to run against anything but an `sk_test` Clerk key and a
`127.0.0.1` Supabase URL. Sign-in uses Clerk's development-instance convention:
any `+clerk_test@` address accepts `424242` as its email code.

## 4. Hard rules

1. **Everything exported from a `"use server"` module is a public HTTP endpoint.**
   `lib/waitlist/actions.ts` says so in its own header. Every function there must
   establish identity itself with `auth()` / `currentUser()` and derive every
   security-relevant value from that session, never from its arguments. Helpers
   that must not be browser-callable — webhook handlers, entitlement grants,
   internal mutations — go in `queries.ts`, guarded by `server-only`.
2. **The Polar webhook verifies the signature before granting anything.** An
   unverified webhook endpoint is a "give me Pro for free" button.
3. **Clerk `publicMetadata` is the authority on entitlement; Supabase mirrors it.**
   Do not create a second source of truth.
4. **`subscription.canceled` does not revoke access — only `subscription.revoked`
   does.** Cancel means auto-renew is off; the customer keeps the period they paid
   for.
5. **Grants never downgrade.** `grantEntitlement` compares tier rank before
   writing, because Polar delivers at-least-once and unordered.
   The same unordered delivery shapes the rest of the webhook: `order.paid`
   and `order.refunded` ignore orders that carry a `subscriptionId` (the
   `subscription.*` events own that access), a subscription grant requires
   status `active` or `trialing`, and a refund only downgrades when it is a
   full refund of the order recorded as `publicMetadata.polarOrderId` for the
   user's current one-time tier. Any other refund keeps access and is logged.
6. **Checkout resolves the product id server-side** against the allow-list in
   `lib/billing/plans.ts`. Do not switch to `Checkout()` from `@polar-sh/nextjs`:
   it takes the product id from a query parameter, which would make the browser
   the authority on what is being sold, including the tiers that must not be
   self-serve.
7. **Never claim payments are live.** Checkout is complete and deliberately
   dormant — `selfServeCheckoutReady()` reads whether `POLAR_PRODUCT_*` is set.
   "Free during beta" is the public position.
8. **Never describe analytics as anonymous or opt-in.** They are account-linked
   and opt-out. This copy moves together with the Mac app's Settings string; the
   two must agree.
9. **Never quote 3.4% word error rate without its condition.** Clean human speech
   is 3.4%, a Bluetooth HFP mic is 16.3%, a noisy room is 23.5%. The three are
   quoted together or not at all.
10. **Link a versioned DMG, never an overwriteable alias.** `WhisperMaster.dmg`
    kept serving stale bytes from the CDN; `lib/config.ts` points stable at
    `dl.typing.sucks/WhisperMaster-1.4.0.dmg` on purpose, with the reasoning
    written above the constant. Update it deliberately when a release lands.
    The **beta** URL is not there — it is in `lib/config.server.ts` behind
    `server-only`, because a `"use client"` file that imports one field off an
    exported object ships the whole object in the public JS. That keeps the link
    off the homepage and shows it only to flagged users. Do not move
    `betaDownloadUrl` back into a client-importable module.
    **The beta DMG is public on purpose (COR-75, decided 2026-11-25), so hiding
    the link is display, not access control.** The flag only picks the Sparkle
    update track in the Mac app (`BetaAccess.allowedChannels`). It gates no
    feature. The Sparkle beta archive is public in the same R2 bucket, and R2 sets
    public access per bucket, so gating only the DMG link would protect nothing.
    The app source is public too (AGPL-3.0). Do not write that the beta download
    is private, gated or invite-only. Known gap: the public
    `WhisperMaster-beta.dmg` is stale (1.2.0-beta.1, cannot sign in). Replacing it
    is an R2 upload and needs the owner.
11. **Never weaken an auth gate**, and never commit a secret. `.env.local` is
    git-ignored; document a new variable in `.env.local.example` by name only.
12. **The middleware's retired-cookie guard is load-bearing.** An unverifiable
    Clerk token is treated as no session rather than allowed to throw — an
    unhandled throw in `clerkMiddleware()` is a 500 on every route in the matcher.
    Read the comment at the top of `middleware.ts` before changing it.
13. **`/admin/beta` writes the beta gate, so its actions are the highest-value
    endpoints on the site.** `lib/beta/admin-actions.ts` is the only
    browser-callable module that can set `publicMetadata.betaAccess`, and every
    export in it calls `requireAdmin()` first. The reads and the Clerk writes
    live in `lib/beta/queue.ts` behind `server-only`. Keep that split: an
    approval helper exported from a `"use server"` file without an admin check
    is a public "give me the beta build" endpoint.

## 5. Configuration

**The Mac app talks to this deployment.** `/api/usage` and `/api/notes` are the
sync endpoints for notes, reminders and usage rollups; they moved here from a
separate SvelteKit deploy so that deploy could be deleted. Per-user attribution
comes from the Clerk session token's verified `sub` and never from the request
body, so `CLERK_SECRET_KEY` being set is what keeps them non-spoofable. Breaking
or removing these routes breaks sync for every installed copy of the app. Their
write caps live in `lib/sync/limits.ts` and are deliberately loose: the app sends
every dirty item in one request and retries a rejected batch forever, so a cap a
real user can reach stalls their sync for good. Check the app's sync clients
before you tighten one.

Required: `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`,
`NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL`, `NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL`,
`NEXT_PUBLIC_SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_DB_SCHEMA`,
`NEXT_PUBLIC_SITE_URL`.

Optional, and each one switches a whole feature on: `ADMIN_USER_IDS` (every
`/admin` route 404s until it is set), `LEAD_NOTIFY_WEBHOOK_URL` /
`LEAD_NOTIFY_TELEGRAM_*`, `NEXT_PUBLIC_TURNSTILE_SITE_KEY` +
`TURNSTILE_SECRET_KEY` (or `TURNSTILE_DISABLED=true`),
`NEXT_PUBLIC_GA_MEASUREMENT_ID`, and the `POLAR_*` set that turns checkout on.
Full annotations in `.env.local.example`.

Migrations are `supabase/migrations/0001` through `0010`. `0006_leads.sql` backs
the lead funnel; `0007_entitlements.sql` is only needed when charging starts;
`0008_lead_upsert_hardening.sql` redefines `upsert_lead` to stop a resubmission
overwriting an existing Clerk linkage and to bound the appended notes;
`0009_lead_events_ip_hash.sql` lets the IP rate cap count resubmissions;
`0010_eval_runs.sql` backs `/eval`. `CLAUDE.md` records 0008 and 0009 as
applied to prod on 2026-08-14. **Whether any of these have
been run against the live project is not knowable from the repo — verify with the
Supabase CLI, do not assume.**

Read live configuration through the CLIs (`pnpm exec wrangler secret list`, `supabase`, `gh`).
Never ask the user to click through a dashboard, and never print a secret value —
print the command that sets it.

## 5b. Agent skills

Skills are vendored into `.agents/skills/` and symlinked into `.claude/skills/`.
`skills-lock.json` pins each one, so add and update them with
`npx skills add <repo> --skill <name>`. Do not hand-edit a vendored skill; the
next lock-driven install overwrites it.

Installed: the `clerk/skills` set, and `brag` (`latent-spaces/brag`) which builds
a launch video from the site. `/brag` needs Node 22+, FFmpeg, and the Hyperframes
CLI, and it writes to `brag-output/`, which is git-ignored. Its 18 MB of bundled
music and sound effects is the bulk of `.agents/skills/`.

## 6. Branch and deploy

- Branch `feature/<kebab-slug>` or `fix/<kebab-slug>` off `dev`, with no ticket id
  in the name. Link the Linear ticket (team **Corkkam**) with `Fixes COR-<n>` in
  the PR body.
- Never commit directly to `dev` or `main`. Push the feature branch and open a PR.
- **`main` is what production serves.** A route that only exists on `dev` 404s in
  production.
- `vercel --prod` and promoting a deployment need explicit confirmation each time.

## 7. Copy and design rules

- Information-dense, minimal copy. No decorative card or pill chrome, no light-
  grey subtitle lines above sections, no em dashes in UI text, no continuously
  repainting CSS animation.
- **Non-trivial UI work stops for a mock.** Publish distinct mocks, report the
  URL, and implement only the one that gets picked. A wrong label, a spacing fix,
  or a bug in an existing component does not need one.
- Never name a model or provider in user-facing copy or errors.
- Never fabricate a screenshot, a demo video, a metric, or a user count. The
  "2,400+ waitlist members" line was real copy on this site once, and pulling it
  is the standard the site is held to now.

## 8. Ask before you act

Confirm first, naming the exact command, for: a production deploy, writing to
`main` or `dev`, any destructive database work, production configuration, a
domain or DNS change, anything a real person receives, and any spend. A question
is read-only.
