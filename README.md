<p align="center">
  <a href="https://github.com/breatheco-de/caxton-cms">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/assets/caxton-logo-dark.png">
      <img src="docs/assets/caxton-logo-light.png" alt="Caxton" width="360">
    </picture>
  </a>
</p>

<h3 align="center">The agentic CMS — own your website in the AI era.</h3>

<p align="center">
  Git-backed content · Schema-validated components · One Node process<br>
  Your team edits in the admin UI. Your agents edit through MCP. Both land as commits.
</p>

<p align="center">
  <a href="https://github.com/breatheco-de/caxton-cms/actions/workflows/ci.yml"><img src="https://github.com/breatheco-de/caxton-cms/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License: MIT"></a>
  <a href="https://nodejs.org"><img src="https://img.shields.io/badge/node-%3E%3D20-brightgreen" alt="Node >= 20"></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-strict-blue" alt="TypeScript strict"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs welcome"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#agent-native-let-ai-run-your-website">MCP for agents</a> ·
  <a href="#deploy">Deploy</a> ·
  <a href="#documentation">Docs</a> ·
  <a href="#contributing">Contributing</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

---

## Table of contents

- [What is Caxton?](#what-is-caxton)
- [Project status](#project-status)
- [Why Caxton?](#why-caxton)
- [Quick start](#quick-start)
- [How it works](#how-it-works)
- [Features](#features)
- [Agent-native: let AI run your website](#agent-native-let-ai-run-your-website)
- [Deploy](#deploy)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [Roadmap](#roadmap)
- [FAQ](#faq)
- [Community and support](#community-and-support)
- [Security](#security)
- [License](#license)

## What is Caxton?

Caxton is a **self-hosted CMS** where your website lives in a Git repo you control, and both humans and AI agents edit it through the same schema-validated pipeline.

- **Content is YAML in Git.** Every edit is a commit you can review, diff and `git revert`.
- **Pages are built from versioned React components**, each with a Zod schema that drives validation, the admin UI and the AI tooling.
- **Staff use a visual admin UI. Agents use MCP.** Both hit the same validation, so an agent can't write anything a human couldn't.
- **It runs as one Node process.** Embedded SQLite, no database server, no platform subscription — a ~$15 VPS is enough.

The name comes from William Caxton, who brought the printing press to England. The idea is the same: **own the means of publishing.**

## Project status

Caxton is in **early access**. The core CMS runs production sites with real traffic; the public API surface is still moving, so pin your version.

| Area | Status |
|---|---|
| YAML content model, Git sync, component registry | ✅ Shipped |
| Visual admin UI, SEO, media gallery, multi-site | ✅ Shipped |
| MCP server for AI agents | ✅ Shipped |
| VPS / generic Node deploy | ✅ Shipped |
| `caxton-cms` CLI (create / resume / `--production`) | ✅ Shipped in the repo — not yet published to npm |
| Clerk authentication (replacing legacy auth) | 🚧 In progress |
| Full decoupling from upstream branding and APIs | 🚧 In progress |
| Hosted demo | 📋 Planned |

## Why Caxton?

| If you use… | You eventually hit… |
|---|---|
| **Wix / Squarespace** | No custom logic, limited SEO control, no programmatic pages, and the bill grows per feature. |
| **WordPress** | Plugin roulette, a database server to babysit, and a security surface you didn't ask for. |
| **Contentful / Sanity** | Content in someone else's cloud and pricing that scales with your success. |
| **Next.js + MDX from scratch** | Total freedom, zero editor. Marketing files GitHub issues to fix a typo. |

Caxton is the fifth option: **own the repo, keep the editor, let agents help.**

| | Caxton | Wix Business | WordPress (managed) | Contentful |
|---|---|---|---|---|
| **Monthly cost** | ~$15 VPS | $36+ | $25–100+ | $300+ at scale |
| **Content in Git** | Yes | No | No | No |
| **Own the code** | Yes | No | Partly | No |
| **Custom components** | First-class | No | Plugin-dependent | Bring your own frontend |
| **AI agent editing** | Native (MCP) | No | No | API only |
| **Migrate away** | It's your repo | Painful | Possible | Export and rebuild |

**Built for:** developers who want a real CMS without a database cluster · vibecoders who want agents to edit through a typed interface instead of guessing at HTML · agencies running many client sites from one deployment · marketing teams whose engineers refuse to install WordPress.

## Quick start

**Requirements:** [Node.js](https://nodejs.org) 20+ and npm 10+. Nothing else — no Docker, no database.

The `caxton-cms` package isn't on npm yet, so for now you install the CLI from source.

**1. Install the Caxton CLI**

```bash
git clone https://github.com/breatheco-de/caxton-cms.git
cd caxton-cms
npm install
npm run build:cli
npm link
```

**2. Create your site in an empty folder**

```bash
mkdir ~/my-site
cd ~/my-site
caxton-cms
```

The CLI asks for a site name, creates a `site_<slug>/` content folder and a `sites.yml`, and starts the server. Open **http://127.0.0.1:5050**. Your content is plain YAML in `~/my-site` — put it in its own Git repo.

Run `caxton-cms` again in the same folder to start the site later. Add `--debug` for full engine logs. See [cli/README.md](cli/README.md) for every flag, including `--agent local` to connect Cursor or Claude Code to your site.

> Once the package is published, step 1 goes away and step 2 becomes `npx caxton-cms`.

### Next steps

- Every environment variable and production setting: **[INSTALL.md](INSTALL.md)**
- Running several domains from one deployment: [docs/multi-site.md](docs/multi-site.md)
- Going to production: [docs/migrate-to-npx-caxton.md](docs/migrate-to-npx-caxton.md) and [docs/vps.md](docs/vps.md)

## How it works

```mermaid
flowchart LR
    contentRepo[Content repo - YAML] -->|pull on boot| server[Caxton server - Express]
    server --> ssr[SSR - React + Vite]
    server --> sqlite[(SQLite - sessions, jobs)]
    staffUI[Admin UI] -->|validated writes| server
    mcpAgents[MCP agents] -->|validated writes| server
    server -->|commit| contentRepo
    ssr --> visitors[Visitors]
```

**1. Content is YAML in Git.** A page is a `meta` block plus a list of `sections`. Content lives in `site_*/` folders, one per site, each synced to its own content repo (see [`sites.yml.example`](sites.yml.example)).

**2. Pages compose from a component registry.** Each component ships a Zod schema, example content, field editors and a screenshot, under `shared/component-registry/` or `site_*/component-registry/`. Define the schema once; the admin UI, validation and agent tools all use it.

**3. Every write is schema-gated.** The admin UI and the MCP server go through the same validation and both produce Git commits. There is no separate content database behind the editor.

```yaml
# site_example-com/pages/home/en.yml
meta:
  title: Learn to build with AI
  description: Hands-on programs for developers.
sections:
  - type: hero
    variant: single_column_image_full
    data:
      heading: Build things that matter
      cta: { label: Start free, url: /signup }
  - type: faq
    variant: default
    data:
      items:
        - { question: Is it free?, answer: The first module is. }
```

## Features

| Area | What you get |
|---|---|
| **Content** | YAML entries, locales, drafts, variants, shared layouts, section binding |
| **Components** | Versioned registry, Zod schemas, live examples, generated field editors |
| **Editing** | Visual admin UI, inline section editing, media picker, diff preview |
| **SEO** | Sitemaps, hreflang, canonical URLs, schema.org, redirect manager with conflict detection |
| **Media** | Local or GCS storage, WebP/AVIF, `srcset`, auto-tagging, usage tracking ([docs](docs/media-storage.md)) |
| **i18n** | Per-locale files, fallbacks, translated slugs, IP-based locale routing |
| **Search** | Vector search via Qdrant with local embeddings |
| **Forms** | Lead capture with Cloudflare Turnstile |
| **AI** | Content adaptation, translation, brand-voice context, any OpenRouter-compatible model |
| **Agents** | Full MCP server with capability-scoped tools |
| **Analytics** | GTM and server-side GTM ([docs](docs/gtm-analytics-setup.md)) |
| **Ops** | Content validation, diagnostics jobs, atomic deploys |
| **Multi-site** | One deployment, many domains, one content repo each ([docs](docs/multi-site.md)) |

## Agent-native: let AI run your website

Caxton ships an **MCP server**, so Claude, Cursor or any MCP client can operate your site as a first-class user:

```bash
npm run mcp
```

Agents get typed tools — `list_entries`, `update_fields`, `add_section`, `translate_entry`, `run_entry_diagnostics`, `test_redirect` and more — with capability-scoped permissions. Every mutating tool returns structured `warnings`, `side_effects` and `next_actions`, so the agent knows what it did *not* do and what to call next.

> "Translate the pricing page to Spanish, then check for redirect conflicts."

One prompt, and the result lands as a reviewable commit in your content repo.

Full tool reference: **[mcp-server/README.md](mcp-server/README.md)** · Local connection tokens: [docs/local-connection-token.md](docs/local-connection-token.md)

## Deploy

Anywhere Node 20+ runs: one process, one port.

```bash
NODE_ENV=production npm run build
NODE_ENV=production npm start
```

| Target | Notes |
|---|---|
| **VPS** | Reference deployment — [docs/vps.md](docs/vps.md) |
| **Docker** | Bring your own image; same `build` + `start` |
| **Any Node host** | Railway, Fly.io, a spare laptop |

Authentication is pluggable. The target default is [Clerk](https://clerk.com) for staff sign-in and MCP OAuth, with your own Clerk project (migration in progress; legacy auth still backs some routes).

## Documentation

| I want to… | Read |
|---|---|
| Install and configure every option | [INSTALL.md](INSTALL.md) |
| Run several sites from one deployment | [docs/multi-site.md](docs/multi-site.md) |
| Deploy to a VPS | [docs/vps.md](docs/vps.md) |
| Move production to the Caxton CLI | [docs/migrate-to-npx-caxton.md](docs/migrate-to-npx-caxton.md) |
| Store media in Google Cloud Storage | [docs/media-storage.md](docs/media-storage.md) |
| Put the site behind a CDN | [docs/cloudflare-cdn-setup.md](docs/cloudflare-cdn-setup.md) |
| Wire up analytics | [docs/gtm-analytics-setup.md](docs/gtm-analytics-setup.md) |
| Build a new section component | [shared/component-registry/README.md](shared/component-registry/README.md) |
| Connect an AI agent | [mcp-server/README.md](mcp-server/README.md) |
| Work on Caxton with a coding agent | [AGENTS.md](AGENTS.md) |

## Contributing

Contributions of every size are welcome — bug reports, docs fixes, new components, storage providers. Start with **[CONTRIBUTING.md](CONTRIBUTING.md)**; it covers setup, where things live and how PRs are reviewed.

Get a working checkout with test content in under a minute:

```bash
git clone https://github.com/breatheco-de/caxton-cms.git
cd caxton-cms
npm install
cp fixtures/ci/sites.fixture.yml sites.yml
cp -a fixtures/ci/content-4geeks-com site_4geeks-com
npm test
```

**Good first contributions**

- New section components in `shared/component-registry/`
- Starter templates (blog, docs, SaaS landing, portfolio)
- Storage providers (S3, Cloudflare R2, Azure Blob)
- Docs, tests, and anything labelled [`good first issue`](https://github.com/breatheco-de/caxton-cms/labels/good%20first%20issue)

Please read our [Code of Conduct](CODE_OF_CONDUCT.md) before participating.

## Roadmap

- [x] YAML content model with Git sync
- [x] Component registry with schema-driven editors
- [x] MCP server with capability grants
- [x] Multi-site from a single deployment
- [x] `caxton-cms` CLI: create / resume / `--production`
- [ ] Publish `caxton-cms` to npm
- [ ] Clerk authentication
- [ ] Full decoupling from legacy upstream integrations
- [ ] Starter templates (blog, docs, SaaS landing, portfolio)
- [ ] Drag-and-drop section reordering in the visual editor
- [ ] Plugin API for third-party components
- [ ] Hosted demo you can click through

Have an idea? [Open a feature request](https://github.com/breatheco-de/caxton-cms/issues/new/choose).

## FAQ

**Do I need a database?**
No database server. Public content is YAML on disk; sessions and background jobs use embedded SQLite ([`server/db.ts`](server/db.ts)), created on first boot.

**Can non-technical people use it?**
Yes, that's what the admin UI is for. Publishing writes the YAML and commits it for them when Git sync is on.

**How do I add my own component?**
Create a folder in the component registry with a `schema.ts`, example YAML and a React component; the editor UI is generated from the schema. See [shared/component-registry/README.md](shared/component-registry/README.md).

**Is it production-ready?**
The core CMS runs production sites. The API surface is still moving — pin your version and read the release notes before upgrading.

## Community and support

- **Bugs and feature requests:** [GitHub Issues](https://github.com/breatheco-de/caxton-cms/issues/new/choose)
- **Questions:** open an issue with the `question` label
- **Contributing:** [CONTRIBUTING.md](CONTRIBUTING.md)

## Security

Please **do not** report security vulnerabilities in public issues. See [SECURITY.md](SECURITY.md) for how to report them privately.

## License

Caxton is open source under the [MIT License](LICENSE).
