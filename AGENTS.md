# Agent Notes

## Scope

This repository is a **historical snapshot** of a standalone Canfly Nginx server
deployment. Treat it as read-only reference unless the user explicitly requests
changes. It is **not production-ready**.

## Rules

- Inspect tracked files only. Do not deploy, start containers, run scripts, or
  execute the generated startup script.
- Never reproduce credentials, tokens, cookies, or private infrastructure
  details (upstream hostnames, account IDs, or report endpoints) in docs, issues,
  commits, or test output.
- Do not modify configuration or source files for documentation-only tasks.
- Do not install dependencies, commit, or push unless asked.
- Keep docs concise and in English.

## Layout

- `Dockerfile` and generated startup logic: image build, port rewriting, Basic
  Auth setup, log initialization.
- `nginx/nginx.conf`: global settings, headers, logging.
- `nginx/conf.d/default.conf`: status, authenticated `/logs/`, and reverse
  proxies for `/` and `/i/`.
- `app/`: static HTML and debug helpers.
- `railway.json`: Railway build and health-check configuration.
- `README.md`: historical overview and caveats.

## Known Risks

Avoid recommending this configuration for production. It includes disabled
upstream TLS verification, Basic Auth over plain HTTP, world-writable log paths,
insecure credential fallback behavior, debug pages, and direct log exposure.
When documenting behavior, describe it abstractly rather than copying sensitive
values or hostnames.
