# rozsoshnykh.no

[![Deploy](https://github.com/RozDm/rozsoshnykh.no/actions/workflows/deploy.yml/badge.svg)](https://github.com/RozDm/rozsoshnykh.no/actions/workflows/deploy.yml)

Source of [rozsoshnykh.no](https://rozsoshnykh.no), the personal site and blog
of Dmytro Rozsoshnykh, systems administrator and DevOps engineer in Norway.
Norwegian at the root, English under [`/en/`](https://rozsoshnykh.no/en/).

## Stack

- **Site:** Next.js 16 static export (App Router, React 19, TypeScript),
  Tailwind CSS v4, a Markdown blog with build-time code highlighting.
- **Hosting:** Cloudflare Workers static assets; a small Worker serves
  `/api/*` only (D1, KV, Analytics Engine, Email Routing, Turnstile). Free plan.
- **Security:** a hash-based CSP per page, HSTS preload, the WAF rule and zone
  settings as code, DNSSEC, DMARC `p=reject`, MTA-STS.
- **Delivery:** GitHub Actions: lint, type-check, unit and browser tests, CSP
  and WAF checks on every pull request; deploys with smoke tests and automatic
  rollback; an uptime watchdog outside Cloudflare.

## Development

Node.js as pinned in `.nvmrc`.

```bash
npm ci
npm run dev        # dev server (pages only; /api/* is not served)
npm run check      # format, lint, type-check, tests
npm run build      # static export to out/
npm start          # serve out/ locally (after a build)
npm run test:e2e   # Playwright, against a build made with
                   # NEXT_PUBLIC_TURNSTILE_SITE_KEY=1x00000000000000000000AA
```

## How it is built

The site is developed with AI coding agents (Claude Code). I set the direction,
the architecture and the rules, and I am responsible for every change; the
agents write most of the code within those rules, and nothing stays in
production without passing CI, the smoke tests and automatic rollback. Their
instructions are part of the repository: `CLAUDE.md` (one per area) and
`.claude/` (skills, hooks, permissions).

## Documentation

- [`ARCHITECTURE.md`](ARCHITECTURE.md): how the pieces fit, what each directory
  owns.
- [`docs/`](docs): root-config gotchas and per-area reference (Worker, front
  end, CI, app).
- [`.github/SECURITY.md`](.github/SECURITY.md): reporting a vulnerability.

## Licence

The code is [MIT](LICENSE). The posts under `content/`, the images and the
personal texts (name, bio, privacy notices) are © Dmytro Rozsoshnykh, all
rights reserved.
