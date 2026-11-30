# Contributing to Caxton

Thanks for helping build Caxton, the agentic CMS. Every contribution counts: bug reports, docs fixes, tests, new components, storage providers, and reviews of other people's PRs.

By participating you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to contribute

- **Report a bug:** [open a bug report](https://github.com/breatheco-de/caxton-cms/issues/new?template=bug_report.yml). Include steps to reproduce, what you expected, and your Node version and OS.
- **Suggest a feature:** [open a feature request](https://github.com/breatheco-de/caxton-cms/issues/new?template=feature_request.yml). Describe the problem first, then your idea.
- **Ask a question:** open an issue with the `question` label.
- **Fix something:** look for issues labelled [`good first issue`](https://github.com/breatheco-de/caxton-cms/labels/good%20first%20issue) or [`help wanted`](https://github.com/breatheco-de/caxton-cms/labels/help%20wanted).
- **Report a vulnerability:** never in a public issue. See [SECURITY.md](SECURITY.md).

For anything bigger than a small fix, please open an issue first so we can agree on the approach before you spend time on it.

## Development setup

**Requirements:** Node 20+ (CI runs Node 24) and npm 10+.

```bash
git clone https://github.com/breatheco-de/caxton-cms.git
cd caxton-cms
npm install
```

Site content (`sites.yml` and the `site_*/` folders) is gitignored, so a fresh clone has none. Install the test fixture that CI uses:

```bash
cp fixtures/ci/sites.fixture.yml sites.yml
cp -a fixtures/ci/content-4geeks-com site_4geeks-com
```

That's enough to run the type checks and the test suite. To click around a running site, create one with the CLI in a separate empty folder (see [Quick start](README.md#quick-start)), or use `npm run dev` with your own `sites.yml` and content folder. [INSTALL.md](INSTALL.md) documents every environment variable.

Working with a coding agent (Cursor, Claude Code, Codex)? Point it at [AGENTS.md](AGENTS.md) first.

## Making a change

1. Fork the repo and create a branch from `main`, e.g. `fix/redirect-conflict` or `feat/s3-storage`.
2. Make your change, with tests where it makes sense.
3. Run the checks:

   ```bash
   npm run check:mcp               # MCP server types (required in CI)
   npm run check                   # full TypeScript check
   npm run check:section-spacing   # if you touched section components
   npm test                        # vitest
   ```

4. Commit with a clear message. We like [Conventional Commits](https://www.conventionalcommits.org/) (`fix:`, `feat:`, `docs:`), but it's not enforced.
5. Open a pull request and fill in the template.

The Husky pre-push hook runs `npm test`. Use `git push --no-verify` only when you know why.

## Pull request guidelines

- Keep PRs focused: one fix or feature per PR.
- Explain **why**, not just what. Link the issue it closes (`Closes #123`).
- Add screenshots or a short recording for UI changes.
- Update docs when behavior changes, and add a test that would have caught the bug.
- CI must be green. A maintainer will review; expect some back and forth.

## Where things live

| Path | Purpose |
|---|---|
| `client/src/` | React app, pages, components, hooks |
| `server/` | Express routes, content loading, GitHub sync |
| `shared/` | Zod schemas, locale helpers, shared component registry |
| `shared/component-registry/` | Platform default section components |
| `site_*/` | Per-site YAML content (gitignored; pulled from content repos) |
| `site_*/component-registry/` | Site-specific components |
| `mcp-server/` | MCP tools for AI agents |
| `cli/` | The `caxton-cms` CLI (create / resume / production) |
| `scripts/validation/` | Content validation pipeline |
| `fixtures/ci/` | Minimal content used by CI and local tests |
| `docs/` | Deployment and integration guides |

## Good first contributions

- **New section components:** add a type under `shared/component-registry/` with `schema.ts`, `schema.yml`, examples and a React renderer. See [shared/component-registry/README.md](shared/component-registry/README.md).
- **Starter templates:** example `site_*` scaffolds for a blog, portfolio or SaaS landing page.
- **Storage providers:** implement `StorageProvider` in `server/media/types.ts` for S3, Cloudflare R2 or Azure Blob.
- **Documentation:** fix gaps in `docs/`, `INSTALL.md` or the README.
- **Tests:** vitest coverage for shared utilities, validation or MCP response helpers.

## Project rules

These keep the platform consistent. Reviewers will check them.

- **Content is YAML.** Components render props from YAML and never hardcode copy.
- **Colors are theme IDs** from the site's `theme.json`, never hex values or Tailwind palette colors in YAML. Shared components use only the shared base palette.
- **The section wrapper owns background and vertical spacing.** Components don't add outer `py-*` (enforced by `npm run check:section-spacing`).
- **Icons are Lucide names** resolved through `getIcon` (`client/src/lib/icons.ts`).
- **New API routes** use `api.*` with a rate policy (`.cursor/rules/api-rate-limits.mdc`).
- **Don't commit `site_*` content** to this repo; it belongs in each site's content repo.

### Component workflow

1. Define the Zod schema in `shared/component-registry/<type>/v1.0/schema.ts`.
2. Add example YAML under `examples/`.
3. Run `npm run schema:sync -- --component=<type>` to keep `schema.yml` in sync.
4. Register the React component in the client section renderer.
5. Add field editors in `field-editors.ts` when the generated UI isn't enough.

### Code style

- TypeScript strict mode, ESM only.
- Path aliases: `@/` → `client/src`, `@shared/` → `shared`.
- Use semantic design tokens, not hardcoded color utilities.
- Use `import type` for type-only imports.

More detail in [.cursor/rules/code-style.mdc](.cursor/rules/code-style.mdc) and [.cursor/rules/cursor-instructions.mdc](.cursor/rules/cursor-instructions.mdc).

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
