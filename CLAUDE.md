# CLAUDE.md

Personal site and blog, https://rozsoshnykh.no: Next.js 16 static export (App
Router, `output: 'export'`) on Cloudflare Workers static assets, plus a Worker
for `/api/*`. React 19, TS 6, Tailwind v4. Norwegian (nb-NO) at the root,
English twin under `/en/`. Code, comments and docs: English.

## Where the rules live

`ARCHITECTURE.md` — one page: how the pieces fit, what each directory owns.
Each of the rest loads only when a task touches its area:
- `app/CLAUDE.md` — pages, routes, i18n, metadata, SEO, fonts (`app/`, `lib/`, `data/`);
- `components/CLAUDE.md` — widgets, counters, contact form, theme, UI, e2e;
- `worker/CLAUDE.md` — the Worker, `/api/*`, CSP, worker tests;
- `.github/CLAUDE.md` — CI/deploy, ops workflows, the Cloudflare zone;
- `content/CLAUDE.md` — the blog (also before changing blog code);
- `docs/reference/{worker,frontend,ci,app}.md` — the detail behind the four
  lists above (surface, bindings, workflows, widgets); when a list isn't enough;
- `docs/gotchas.md` — before touching a root config file (`package.json`,
  `next.config.mjs`, ESLint/TS, `wrangler.jsonc`, tsconfigs);
- skills `.claude/skills/`: `browser-check`, `new-post`, `audit`, `ship`
  (model pick, child sessions, verify and report), `pr-flow` (the routine
  around a PR and the deploy — load when opening/watching a PR or checking a
  deploy).

A PR that changes the `/api/*` surface, a workflow, a skill or a hook updates
the matching doc in the same PR. Every file in `worker/`, `lib/`, `scripts/` and
each `app/` page/route opens with a one-line purpose comment;
`node scripts/check-docs.mjs --map` prints the module map from them.
`scripts/check-docs.mjs` (via `tests/repo/docs.test.ts`, so CI blocks; Stop hook
`.claude/hooks/stop-docs.mjs` too) fails on a doc naming a missing path, on an
API route, workflow, skill or hook in no doc, or on a file without that header.

## Working efficiently

- Grep first, read only the part you need (`offset`/`limit`); batch independent
  calls; don't re-run what answered; short output and replies. One task — one
  session.
- Generated files (`worker-configuration.d.ts`, `package-lock.json`,
  `public/world.svg`) are denied to Read/Grep/Glob and shell reads
  (`.claude/settings.json`, `.ignore`, `guard-bash.mjs`); regenerate with
  `npm run cf-typegen` / `prebuild`; `git diff --stat` says if they changed.
  `public/world.svg` is gitignored (built by `predev`/`prebuild`), the other two are committed.
- Model and effort: the smallest model that does the task well, delegated
  through `ship` (Haiku: an exact mechanical edit; Sonnet `high`: posts,
  translations, bumps, copy, docs, small UI; Opus `high`: Worker, CSP, WAF,
  counters, deploy pipeline, `/audit`; a hard bug: Opus `xhigh`, `max` only on
  explicit instruction). The reply opens with one line naming the pick; a
  child skips it.
- PRs: open ready with squash auto-merge (to hold, a draft without it); look
  at the deploy run once after the merge; report merge + deploy once, or a red
  check. Recipes and details: `pr-flow`.
- One author: every commit is the maintainer's and carries no attribution
  trailer (`Co-authored-by`, `Claude-Session` or the like), whatever a tool's
  default says; `ci.yml`'s `authors` job fails a PR otherwise. In cloud
  sessions `.claude/hooks/session-start.sh` sets the maintainer's git
  identity. Commits: subject + a few lines; PR bodies: What / Why in short
  bullets, no footer of your own. Replies: in the user's language, outcome
  first, then only what needs a decision.

## Commands

- `npm run check` (format + lint + typecheck + tests; quiet when green, `-s`
  drops npm's banner) must pass before a PR; `npm run format` fixes formatting.
- `npm run build` (exports to `out/`, finalizes it) only when the change
  touches pages, metadata, the export or `scripts/`; CI/deploy then run
  `check:waf`, `check:csp`, `check:dict`, `wrangler deploy --dry-run`.
- `npm run test:e2e` needs a build with
  `NEXT_PUBLIC_TURNSTILE_SITE_KEY=1x00000000000000000000AA`.
- Deploy: PR → `check` → squash auto-merge → `deploy.yml` (build, secrets,
  `wrangler deploy`, `scripts/smoke.sh`, `wrangler rollback` on red smoke).
- One `claude/*` branch per session, reset onto `origin/main` before new work;
  push only with a new commit (a bare reset re-creates the deleted branch).
- Remote sessions use a proxy: curl to `https://rozsoshnykh.no/...` works for
  diagnosis (the gate is smoke); probe TLS with `curl --tls-max`.

## Hard rules

- Never deploy from a sandbox; `npm run deploy` is for a machine with `wrangler login`.
- Never merge past a red or pending `check` (the one required status on `main`).
- `robots.index: false` flips only on explicit instruction; tag pages join
  `INDEXED_TAGS` only on explicit instruction (`app/CLAUDE.md`).
- `workers_dev: false` and `preview_urls: false` stay in `wrangler.jsonc`.
- The 2001: A Space Odyssey theme is load-bearing; `%USERNAME%` is a literal
  joke, not a template var; `HISTORY_LIMIT = 149` (1:4:9) is intentional.
