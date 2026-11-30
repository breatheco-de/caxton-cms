# Security Policy

## Supported versions

Caxton is in early access. Security fixes go into the latest release on `main`. Please upgrade before reporting an issue you found on an older version.

## Reporting a vulnerability

**Please do not report security vulnerabilities in public GitHub issues, discussions or pull requests.**

Report them privately through GitHub's private vulnerability reporting:

1. Go to the [Security tab](https://github.com/breatheco-de/caxton-cms/security) of this repository.
2. Click **Report a vulnerability**.
3. Describe the issue, the affected version or commit, steps to reproduce, and the impact you expect.

We aim to acknowledge reports within 3 business days and to keep you updated until the issue is fixed. With your permission, we'll credit you in the release notes.

## Scope

Examples of what we want to hear about:

- Authentication or authorization bypasses in the admin UI, API or MCP server
- Ways for an MCP client to exceed its capability grants
- Injection, XSS or path traversal through content, media uploads or YAML
- Secrets leaking into logs, rendered pages or Git commits

Running Caxton with known-unsafe development settings in production (for example, a local connection token, see [docs/local-connection-token.md](docs/local-connection-token.md)) is a configuration issue, not a vulnerability.
