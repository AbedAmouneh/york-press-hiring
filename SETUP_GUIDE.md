# York Press Hiring — Setup guide

This guide gets the app online on Vercel in about 30 minutes, without writing code. Everything runs in **mock mode** (sample candidates, emails kept in the app) until you add the paid API keys, so you can demo it to Khalil straight away.

You need: a **GitHub** account and a **Vercel** account.

---

## Step 1 — The code on GitHub (done)

The code lives at **https://github.com/AbedAmouneh/york-press-hiring**. The local copy is `~/Development/hiring-platform`. Every push to `main` runs CI and, once Vercel is connected, redeploys the site.

## Step 2 — Create the project on Vercel

1. Go to **vercel.com → Add New… → Project** and import `york-press-hiring` from GitHub.
2. Vercel detects **Vite**. Leave the build settings as they are.
3. Before clicking Deploy, open **Environment Variables** and add these (generate the secrets at https://generate-secret.vercel.app/32 or with `openssl rand -hex 32`):

   | Name | Value |
   |---|---|
   | `SESSION_SECRET` | a long random string |
   | `INTERNAL_SECRET` | another long random string |
   | `SIGNALHIRE_WEBHOOK_SECRET` | another long random string |
   | `CRON_SECRET` | another long random string |
   | `DEMO_MODE` | `true` (creates demo accounts for each role) |
   | `DEMO_PASSWORD` | a private password for the demo accounts (required on a public site; the built-in one only works locally and on previews) |
   | `SETUP_KEY` | a long random string; first-run setup on a production site asks for it, so nobody else can claim a fresh install |
   | `EMAIL_FROM` | `York Press Careers <careers@york-press.com>` |

4. Click **Deploy**. The first deploy will show an error page until the database exists — that's expected.

## Step 3 — Add the database (free)

1. In your Vercel project: **Storage → Create Database → Neon (Postgres)** → Continue → choose the free plan and a region close to you (e.g. Frankfurt).
2. Connect it to the project. Vercel adds `DATABASE_URL` automatically.
3. Go to **Settings → Environment Variables** and add `APP_URL` = your site address, e.g. `https://hiring.yorkfiles.com` (no slash at the end). Live uses this York Press domain because `*.vercel.app` addresses are blocked in Jordan.
4. **Deployments → … → Redeploy.** Each deployment sets up or updates the database tables before the new version goes live, so there's nothing to run by hand.

## Step 4 — First sign-in

1. Open your site. You'll see **First-time setup**.
2. Your name and email are pre-filled. Choose a password, check Khalil's email (`khalil.sayegh@york-press.com`), and optionally list department managers (one per line: `Name, email, Department`).
3. Click **Create account and send invites**. While email is in mock mode, the invite links are shown on screen — send them to Khalil and the managers yourself.
4. **Two-step login (optional, off):** to make admin and CEO accounts enter a code from a phone app as well as the password, add `REQUIRE_TWO_FACTOR=true` in Vercel and redeploy. Each of them then scans a QR code on their next sign-in and saves 8 recovery codes.

**Try the whole flow with the demo accounts** (password `demo-york-2026`, buttons on the sign-in page):
Manager → *New request* → *Submit* · CEO → *Approvals* → *Approve* · Recruiter → *Open roles* → watch ~50 sample candidates get scored → Top 10 contacted. Admin opens Users and Settings; it can only change demo accounts and test addresses (like name@example.com), never real people's accounts.

**Positions and locations:** Settings → **Positions** holds the jobs York Press hires for often, with a suggested job description and requirements; Settings → **Locations** holds the offices and countries York Press hires in, with their work arrangement, hours and currency (London suggests GBP). Managers pick from both on every request and can change anything. Add, edit or hide entries as the company grows.

When you go live, turn demo accounts off: remove `DEMO_MODE` from Production (keep it `true` for Preview) and redeploy. With it off, demo accounts can't sign in at all.

**Adding people:** Users → **Add user**. Either email them an invite link, or choose **Set a password**, type a starting password and give it to them yourself (WhatsApp, in person). They choose their own password the first time they sign in. An invite nobody accepted can be removed with **Cancel invite**.

## Step 5 — Logo

Done: the official York Press logo is in `public/brand/logo.png` and the tab icon in `public/brand/favicon.png`.
To change them later, replace those files with the same names (see `public/brand/README.md`), commit and push.
Vercel redeploys automatically.

---

## Step 6 — Switch on the real services (when purchased)

Add each key under **Vercel → Settings → Environment Variables**, then **Redeploy**. The **Settings → Connections** page in the app shows which ones are live.

| Service | Variable | Where to get it | What changes |
|---|---|---|---|
| Claude | `ANTHROPIC_API_KEY` | console.anthropic.com → API keys (needs prepaid API credit; a Claude Team plan doesn't cover it) | Real search briefs, scoring, personal lines, web research on the Top 10, CV scoring, half-price weekly scoring. Used first whenever it is set. |
| Brave Search | `BRAVE_SEARCH_API_KEY` | api-dashboard.search.brave.com → subscribe to the free plan → API keys | Finds each candidate's LinkedIn profile from real search results, before Gemini is asked. The free plan allows about one search a second, so a role's lookups take about a minute. |
| Google Gemini | `GEMINI_API_KEY` | aistudio.google.com/apikey (needs prepaid credit) | Finds LinkedIn profiles with Google search when Brave has no key or finds nothing. If there is no Claude key, it also does the scoring (`GEMINI_MODEL`, default `gemini-3.8-flash`), without web research or half-price batches. |
| Claude through OpenCode | `OPENCODE_API_KEY` | opencode.ai/console → API keys (starts with `oc_sk_`) | Used only when neither key above is set. No web research or half-price batches. Set `AI_PROVIDER` (`anthropic`, `gemini` or `opencode`) to choose a service explicitly. |
| People Data Labs (optional) | `PDL_API_KEY` | dashboard.peopledatalabs.com → API keys | A second candidate source with fuller profiles (dates, education). Without it, SignalHire alone is searched |
| SignalHire | `SIGNALHIRE_API_KEY` | signalhire.com/apiIntegrations | Real search + contact reveal for the Top 10 |
| Resend (email) | `RESEND_API_KEY` | resend.com → API keys | Emails really send |

### Email: make outreach come from your york-press.com address

Your mailboxes stay on **Rackspace**; Resend only *sends*. Every email comes from `careers@york-press.com` (a Rackspace alias that forwards to Abed). Outreach shows the recruiter's name, for example "Abed Amouneh at York Press", and replies go to that recruiter's normal inbox.

1. In Resend: **Domains → Add domain → york-press.com**.
2. Resend shows a few DNS records (DKIM, plus SPF/MX on a `send.` sub-domain). Add exactly those records where york-press.com's DNS is managed (Rackspace Cloud DNS or your domain registrar). Your IT contact can do this in 5 minutes. They don't change the records your Rackspace mailboxes use.
3. Wait until Resend shows the domain as **Verified**, then add `RESEND_API_KEY` in Vercel and redeploy.

### CV storage (Vercel Blob)

CVs that candidates upload are kept in a **private** Vercel Blob store, not in the database. Only signed-in recruiters and the hiring manager can download them, through the app.

1. In Vercel: **Storage → Create → Blob**, choose **Private** access, and connect it to this project. Vercel adds `BLOB_READ_WRITE_TOKEN` for you.
2. Redeploy.
3. If CVs were uploaded before this, move them once: run `npm run cvs:to-blob` with `DATABASE_URL` and `BLOB_READ_WRITE_TOKEN` set (copy them from Vercel).

Without the token (on your Mac), CVs stay in the local database.

### A test copy of the site for every pull request

Every pull request on GitHub gets its own copy of the site with its own database, so a change can be clicked through before it reaches the real one. Vercel posts the link as a comment on the pull request.

1. **Keep previews private:** Vercel → Settings → Deployment Protection → leave **Vercel Authentication** on for previews. Only your Vercel team can open them.
2. **A database per preview:** Vercel → Storage → your Neon database → Settings → turn on **Preview** branching (the option to create a branch for each preview deployment). Each preview then gets its own copy of the database; the build applies any new migrations to that copy only, and the copy is deleted with the preview.
3. **Environment variables:** set `APP_URL` for **Production** only, and add `DEMO_MODE=true` for **Preview** so you can sign in with the demo buttons.
4. Optional: Settings → Deployment Protection → **Protection Bypass for Automation**, so long sourcing runs can continue themselves inside a preview.
5. **Clean up old preview databases automatically.** Neon's free plan allows 10 database branches, and each pull request makes one. A GitHub workflow deletes a pull request's branch when it's merged or closed, plus a weekly sweep. It needs a Neon API key:
   - In Neon: **Organization settings → API keys → Create new API key**, choose **Project-scoped** and the **york-press-hiring-db** project, then copy the key.
   - In GitHub: **repo → Settings → Secrets and variables → Actions → New repository secret**, name `NEON_API_KEY`, paste the key, **Add secret**.
   - To clean up straight away: **Actions → Clean up preview databases → Run workflow**. It only ever deletes branches starting with `preview/`, never `main`.

Previews show a yellow "Test copy" banner, use sample candidates and keep every email in the mock outbox, even though your API keys are present. Nothing in a preview emails a candidate or spends credits. (To test with the real services, set `PREVIEW_USE_REAL_SERVICES=true` for Preview.) Because a preview database starts as a copy of the live one, keep step 1 on.

### Scoring quality check (optional, a few cents a week)

The repo has a test set of fictional candidates with the scores a good recruiter would expect. To have GitHub check Claude's scoring every Monday and whenever the scoring prompts change, add your Anthropic key as a secret: **GitHub repo → Settings → Secrets and variables → Actions → New repository secret**, name `ANTHROPIC_API_KEY`. Results appear under the **Actions** tab as "Scoring eval".

### Reliable sourcing runs (Upstash QStash, free plan is enough)

A sourcing run takes several minutes and is split into slices. QStash hands each slice to the app and retries automatically if one fails or times out, so a run never silently stops halfway.

1. In Vercel: **Storage → Create → Upstash → QStash** (or **Integrations → Upstash**), and connect it to this project. Vercel adds `QSTASH_TOKEN`, `QSTASH_CURRENT_SIGNING_KEY` and `QSTASH_NEXT_SIGNING_KEY`.
2. Make sure `APP_URL` is your live https address, then redeploy.

Without it, runs still work the old way: each slice starts the next one directly, and the daily job restarts any run that got stuck.

With QStash on, the Monday refresh also scores candidates through Claude's batch service at **half price**. Results arrive within the hour instead of minutes, which is fine for a weekly refresh. First runs and "Refresh now" still score straight away.

### Error alerts (Sentry, free plan is enough)

1. Sign up at sentry.io and create a project of type **React** (it covers the browser; the server uses the same project).
2. Copy the **DSN** from Project Settings → Client Keys.
3. In Vercel add `SENTRY_DSN` and `VITE_SENTRY_DSN`, both set to that DSN, then redeploy.
4. Optional, for readable stack traces: create an auth token under Settings → Auth Tokens and add `SENTRY_AUTH_TOKEN`, `SENTRY_ORG` and `SENTRY_PROJECT`.

Sentry then emails you when a page crashes, an API call fails, or a sourcing run stops. It never receives candidate details, CVs, form contents or cookies.

### SignalHire contact results

SignalHire sends contact results back to the app automatically. This only works once `APP_URL` is your real `https://…vercel.app` address. Nothing else to configure.

**Keep credits in reserve.** Settings → **SignalHire monthly credit limit** sets the most credits the app may spend in a calendar month (each contact found costs 1). Once the limit is reached, runs skip the remaining contacts and the Reveal button says the limit is used up. Leave it empty for no limit. On a small plan, also turn off **Check the top 15 with SignalHire** while testing and reveal single people by hand.

---

## Daily and weekly automation

Vercel runs `/api/cron/daily` every day at 06:00 UTC (08:00–09:00 Beirut). It:

- reminds Khalil about requests waiting more than 48 hours,
- resumes any sourcing run that was interrupted,
- deletes personal data nobody has touched for 24 months (candidates not in an open role, CVs for closed roles, copies of sent emails, old notifications). The do-not-contact list is kept. **Settings** shows what the next run would delete,
- on **Mondays**: re-runs sourcing for every open role (new profiles only, "New contender" flags) and emails Khalil the weekly summary.

## Contacting candidates

Nothing is ever sent automatically. On a role page, press **Contact** next to a candidate (recruiters, admins and the
role's hiring manager can), choose **Email**, **LinkedIn** or **WhatsApp**, edit the drafted message and press the
button:

- **Email** goes out straight away from "Your name at York Press" (careers@york-press.com). Replies go to careers@ and
  to you, and abdulrahman.mansour@york-press.com is copied on every email (change with the `OUTREACH_CC` variable).
- **WhatsApp** opens WhatsApp with the message filled in; you press send there. The person is marked Contacted; if
  you didn't send it, open the candidate and press **Undo: not sent**.
- **LinkedIn** puts the note in **LinkedIn queue** as approved, for Cowork to send (below).

After a first message the person is Contacted and a follow-up reminder appears on Home 5 working days later, with a
**Contact again** button that starts from a short follow-up message.

## Employment type and pay

Every request says whether the job is **Full time**, **Part time**, **Contractor** or **Freelance** (Full time unless
you change it). The pay basis under **Per** follows the type (month for full and part time, day for contractors, hour
for freelancers) and you can change it to hour, day, month, year or project. Amounts can have cents, like 12.50 an hour. Part time asks for hours per week;
contractors and freelancers get contract length, expected workload and a project description. Pay is only for York
Press: it never appears in messages to candidates or on the apply page. Messages do say the kind of work, for example
"a part-time Editor (about 20 hours a week)". For contractor and freelance roles, people who already work freelance or
on contract are ranked a little higher, but nobody is left out. In **Settings → Positions** a position can keep a usual
type and pay basis that new requests start with.

## Searching graduates of chosen universities (optional)

On a request, **Universities (optional)** starts on the location's country. Tick the universities to search; you can
switch country and add others, or type a missing one and press **Add**. When any are ticked, the search only finds
people who studied or are studying there (any graduation year). Leave it empty to search everyone. In **Settings →
Locations** you can give a location a starting list that new requests there begin with. If few people match, the run
log says "Only N people found…" so you can widen the list.

## LinkedIn messages

These are never sent automatically. They wait in **LinkedIn queue**, then in Cowork say:

> Send the approved LinkedIn messages from the York Press Hiring queue.

Claude opens each profile in your Chrome, sends the note at a human pace, and clicks **Mark as sent** in the app.

## Running it on your Mac (optional)

Install Node.js 20+ from nodejs.org, then in Terminal:

```bash
cd ~/Development/hiring-platform
cp .env.example .env
npm install --include=dev
NODE_ENV=development npm run dev
```

Open http://localhost:5173. Data is stored in the `.data` folder.

## If something goes wrong

| You see | Do this |
|---|---|
| "DATABASE_URL is not set" | Step 3: add the Neon database and redeploy |
| A deployment fails with "Migration failed" | The database update didn't apply, so the previous version stays live and nothing is lost. Send me the build log |
| Candidates never appear | Role page → *Runs & cost* shows the error. Check the API key in Settings → Connections |
| "Sending is paused in Settings" when pressing Send | Settings → turn Email sending back on |
| Contacts stay "Waiting for SignalHire" | Check `APP_URL` is the live https address; SignalHire also emails you about failed deliveries |
| Someone forgot their password | They click *Forgot your password?* on the sign-in page and get a link by email (works once, for 1 hour). Someone who never accepted their invite gets a fresh invite instead. |
| Admin or CEO lost their phone (two-step login on) | Sign in with one of the recovery codes in place of the 6-digit code. If those are gone too, another admin opens **Users → Reset 2-step**, and the person sets it up again with a new QR code |
| Everyone's two-step login stopped working after changing `SESSION_SECRET` | The authenticator secrets are encrypted with it. Put the old value back, or reset two-step login for each admin and CEO |
