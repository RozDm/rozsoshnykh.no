# Workflows (.github/)

Traps only. What each workflow does, Dependabot, repo settings, the secret
model and the zone: `docs/reference/ci.md` (workflows: `ci.yml`, `deploy.yml`,
`status-watchdog.yml`, `analytics-report.yml`, `reset-metrics.yml`,
`d1-repair.yml`, `d1-bootstrap.yml`, `zone-rules.yml`).

- `check` (`ci.yml`) is the one required status; green only when `build`,
  `e2e`, `actionlint` and `authors` all are. Never merge while it is red or
  pending. A workflow change that actionlint flags is fixed, not silenced.
- shellcheck (`actionlint` job) covers every `run:` block and, by glob,
  every `scripts/*.sh` and `.claude/hooks/*.sh` — a new script there is
  checked automatically; findings get fixed, not silenced.
- Secrets live only in the `production` environment, none at repo level
  (public repo: any branch could read one). A job reading a secret runs in
  `production`, installs with `npm ci --ignore-scripts` and no npm cache; no
  `pull_request_target`, no `workflow_run`, no write scope
  (`tests/repo/workflows.test.ts` enforces). Deploys are gated by `check`,
  the smoke tests and automatic rollback, not by a manual approval.
- Every action is pinned to a full commit SHA plus a release comment (test).
- Jobs install through `.github/actions/setup` (after checkout): setup-node
  from `.nvmrc` + `npm ci`. Its defaults (no cache, `--ignore-scripts`) are
  the secret-job rule; only a job without secrets passes `cache: 'true'` /
  `ignore-scripts: 'false'` (test). A new workflow uses it too.
- The Playwright image tag in `ci.yml` equals `@playwright/test`'s version
  (test): bump tag and digest with the package.
- `deploy.yml`: the `build` job has no secrets; an empty `TURNSTILE_SITE_KEY`
  fails it (the secret would 403 every form POST); `OWNER_INBOX` empty fails
  before anything is pushed. A red smoke runs `wrangler rollback` (code and
  pages, not D1/KV); a zone-caused failure fails the old version too: fix,
  re-run Deploy.
- D1 schema goes only through `wrangler d1 migrations apply METRICS --remote`
  (by binding: after `d1 create --binding METRICS` it reaches the new id),
  never `d1 execute --file`, which records nothing in `d1_migrations`.
  `deploy.yml` only lists pending ones (a warning) and never applies them:
  `wrangler rollback` can't undo a migration.
- `d1-repair.yml` `sql` refuses any statement naming `contact` (public logs):
  contact rows are the dashboard's D1 console, never a workflow.
- `reset-metrics.yml` is followed by a `METRICS_EPOCH` bump (`worker/CLAUDE.md`).
- The zone: `zone-rules.yml` applies what is code (the WAF rule in
  `.github/waf/scanner-block.expr`, guarded by `scripts/check-waf.mjs`; the
  header transform, bot and zone settings, the www redirect; what and why in
  its comments); the rest is dashboard-managed. It never writes the
  deprecated `ai_bots_protection`, and fails if a bot setting would block
  search engines or CI. A `403` carrying `X-Frame-Options: SAMEORIGIN` is
  Cloudflare's (the site sends `DENY`); a `429` is the zone's rate limit or,
  on `/api/*`, the spent Worker quota. Bot Fight Mode stays off (it
  challenges GitHub runners), and so does anything that makes the edge inject
  a script.
- `status-watchdog.yml` runs outside Cloudflare on `7,22,37,52 * * * *`.
  GitHub disables schedules after 60 days idle: re-enable in the Actions tab.
- One author in `main`'s history: `authors` (`ci.yml`) fails a PR with a
  commit not authored and committed by the repository owner, or carrying a
  `Co-authored-by` line (a squash credits every other author as a co-author),
  so a Dependabot PR is never merged. The bump is redone on its own branch
  from `main` (`npm install`, never a cherry-pick, merge or rebase of
  Dependabot's commit) so the lockfile, the regenerated types
  (`npm run cf-typegen`) and the `ci.yml` image tag and digest (the Playwright
  bump) change together in one commit; Dependabot closes its PR itself. Every
  npm semver-major is ignored. PR bodies carry no footer of your own; one the
  platform appends is left as it is (no PATCH loops).
- Repo settings (squash-only auto-merge, delete head branches, the `main`
  ruleset, no Wikis/Projects, CodeQL, push protection, the About box) live in
  the GitHub UI; a session can't switch them.
- A workflow, skill or hook change updates `docs/reference/ci.md` in the PR.
