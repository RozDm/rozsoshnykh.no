# The owner's standing decisions

One line per decision, newest first: decision — reason — date (and where the
detail lives). Read it before proposing a change in these areas (the `audit`
skill reads it first). A *settled* decision is one that sessions and the
audit don't propose reversing — not in an audit, a PR or a reply; reopening
one needs the owner. A new decision goes here and gets a one-line pointer
in the doc it concerns.

- **The public repository describes the site, not the owner** — `README.md` says openly how the site is built (Claude Code sessions, the owner answers for every change); docs carry no personal details beyond what the site's own pages show and no legal self-assessments — 2026-11-22 (`README.md`, `.claude/skills/audit/SKILL.md`)
- **The site targets employers and clients alike, positioned on Bergen with all of Norway in reach** — the title says Bergen, the description says Askøy near Bergen and jobs/projects across Norway; the JSON-LD address stays Askøy, Vestland (the real address); the audit doesn't re-ask — 2026-11-22 (`lib/shared/site.ts`, `.claude/skills/audit/SKILL.md`)
- **The intro plays for every first-time visitor, search-engine referrals included** — the theme is load-bearing; skipping it for any group is settled — 2026-11-22 (`components/CLAUDE.md`)
- **An experience/CV section and a case-study post about how the site is run are planned by the owner** — sessions and the audit don't add or propose them — 2026-11-22 (`.claude/skills/audit/SKILL.md`)
- **The session picks the model and delegates** — the cheapest model that does the task (`ship`'s table; Haiku joins for exact mechanical edits); a PR for another model goes to a child session, which the parent waits for and verifies (merge, `check`, diff, deploy), then reports as "can be deleted" or "keep" — the owner deletes children, the parent never archives them (2026-11-20); no more stopping for a manual model switch — 2026-11-20 (`.claude/skills/ship/SKILL.md`)
- **Only the owner in `main`'s history: no Dependabot or Claude as author or co-author** — one accountable author for every change (`README.md` states that the code is written in Claude Code sessions: how the site is built is said once, there), and a squash adds a co-author line for any other author; Dependabot PRs are never merged: a session redoes the bump from `main` so the lockfile, the regenerated types (`npm run cf-typegen`) and the CI image tag/digest change together in one commit; `ci.yml`'s `authors` keeps every other PR red — 2026-11-16 (`.github/CLAUDE.md`)
- **D1 migrations are applied by hand (`d1-bootstrap.yml`), never by `deploy.yml`** — `wrangler rollback` restores code, not the schema, and a destructive migration would land on an ordinary push; schema changes are rare. `deploy.yml` only warns on pending ones (`d1 migrations list`) — 2026-11-16 (`.github/CLAUDE.md`, `docs/reference/ci.md`)
- **`lib/shared/` may import `worker/api-types.ts` as a type, nothing else from `worker/`** — the shared files (timeseries fill, status, contact) take the `/api/*` shapes; the alternatives, duplicating the types or moving `api-types.ts` into `lib/shared/`, give two sources of truth or undo the `lib/shared/` / `worker/` layering; settled — 2026-11-16 (`docs/gotchas.md`, `eslint.config.mjs`)
- **The repository is RozDm/rozsoshnykh.no; never create one named RozDm** — a repository named after the account becomes the profile README — 2026-11-16 (root `CLAUDE.md`)
- **Cloudflare API in sessions: read-only, on demand** — a read-only token (no D1, R2, KV or Turnstile) as a network secret of the `rozsoshnykh.no` cloud environment (not Default, shared by other repositories), called through `scripts/mcp.mjs` like Webhuset; not a claude.ai connector, not GitHub secrets (a public repo's Actions logs are public); changes still go through PRs and workflows — 2026-11-16 (`docs/cloudflare-security.md`)
- **Repository settings: Wikis and Projects off, head branches deleted on merge, auto-merge on** — 2026-11-16 (`.github/CLAUDE.md`)
- **No Claude attribution on commits or PRs** (no `Co-Authored-By`, `Claude-Session` or "Generated with Claude Code"; overrides the harness default) — the use of Claude Code is stated openly in `README.md`; commits are authored as the owner (`git -c user.name='RozDm' -c user.email='187502949+RozDm@users.noreply.github.com' commit`) because a squash merge adds `Co-authored-by: Claude` whenever a PR commit's author differs from the owner; since 2026-12-04 `ci.yml`'s `authors` also fails a PR whose body carries a Claude footer or session link (a PR opened through REST gets none) — 2026-11-15
- **Posts stay in this public repository** — the owner drafts and edits locally and commits when ready; a private content repository was considered and declined; settled — 2026-11-15 (`content/CLAUDE.md`)
- **Web storage for visit/view dedupe stays as is** (`visit-day`, `viewed:<slug>`) — disclosed in the privacy notice («Informasjonskapsler og lokal lagring»); no consent banner, no storage-free counting; settled — 2026-11-13 (`components/CLAUDE.md`, Live widgets and counters)
- **Norwegian is the site's language; the NO/EN switch is the only way across** — no redirect by browser language and no "read this in English" hint (one shipped for an hour and was taken out); settled — 2026-11-11
- **The uptime caption stays quiet** («Siste 149 sjekker») — no visible count of failed checks, no «1:4:9» aside; settled — 2026-11-11 (`components/CLAUDE.md`)
- **The Trends chart stays dots and the skill chips keep their hover highlight** — columns were shown and declined; the highlight was removed and asked back; settled — 2026-11-10 (`components/CLAUDE.md`)
- **Forgeable visit/view counters are an accepted risk, and `METRICS_EPOCH` stays a hand edit** — no server-side dedupe or daily cap per address (it would break the privacy notice's «ingen IP-adresser lagres i statistikken»); no automation of the epoch (`reset-metrics.yml` already prints the value to set); settled — 2026-11-10 (`worker/CLAUDE.md`, `.github/SECURITY.md`)
- **`robots.index` stays false until the owner explicitly says so** — not with the first post; steps and the three places to flip: `app/CLAUDE.md` (Metadata and SEO), `/new-post` — 2026-11-09
- **Dependabot runs monthly** (the 1st, 06:00 Europe/Oslo; was weekly) — 2026-11-09 (`.github/CLAUDE.md`)
- **No unattended scheduled task fixing Dependabot PRs** — tried and declined; a session redoes a Dependabot PR on request, with no unattended scheduled task; settled — 2026-11-09 (`.github/CLAUDE.md`)
- **SSL/TLS mode Full (strict)** (was Full) — 2026-10-26 (`docs/cloudflare-security.md`)
- **No external uptime monitor** — the watchdog's few-hours lag is accepted; settled — 2026-10-23 (`.github/CLAUDE.md`, `status-watchdog.yml`)
- **`workers_dev` and `preview_urls` stay `false` in `wrangler.jsonc`**, explicitly — the site lives on `rozsoshnykh.no` only; don't propose bringing the workers.dev twin back — 2026-10-22 (`docs/gotchas.md`, `docs/history.md`)
- **No "Required reviewers" on the `production` environment** — deploys are gated by `check`, the smoke tests and automatic rollback instead of a manual approval, so sessions merge and deploy unattended; settled — 2026-10-22 (`.github/CLAUDE.md`, Secrets)

Undated, standing:

- Tag pages join the sitemap (`INDEXED_TAGS`, `data/tags.ts`) ONLY on the owner's explicit instruction — (`app/CLAUDE.md`)
- `/kontakt`, `/personvern` and utility pages stay noindex for good — (`app/CLAUDE.md`)
- Worker traces stay off (`"traces": {}`) — (`worker/CLAUDE.md`)
- `CF_ACCOUNT_ID` stays a secret, not a `vars` entry — declined, no gain — (`worker/CLAUDE.md`)
- The Cloudflare notification set is the owner's; no Universal SSL Alert — (`docs/cloudflare-security.md`)
- Models are Haiku, Sonnet and Opus (`ship`'s table): a hard bug goes to Opus `xhigh`, `max` only on the owner's explicit instruction — (root `CLAUDE.md`, `.claude/skills/ship/SKILL.md`)
