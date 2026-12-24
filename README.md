# CanFly Standalone Server

## Infrastructure direction

Canfly/Server is the foundational repository for future self-managed Canfly infrastructure, not an archived project. Canfly operated dedicated server infrastructure in Saint Petersburg in 2016 and currently uses hosted services including Vercel. Future scope includes virtual machine definitions, reproducible provisioning, server configuration and deployment documentation. Existing configurations are legacy snapshots and must be reviewed before production use. Future infrastructure components are planned, not implemented.


> **Historical configuration — not production-ready.** This repository is a
> preserved snapshot of a standalone Nginx container formerly used to host
> CanFly on Railway. It is documented for reference only; do not deploy it as-is.

## Contents

- `Dockerfile` — builds an Nginx Alpine image and generates `/start.sh`.
- `nginx/nginx.conf` — global Nginx settings, security headers, and a detailed
  access-log format.
- `nginx/conf.d/default.conf` — virtual host with:
  - `/status` health endpoint.
  - `/logs/` directory listing and direct `access.log` / `error.log` access,
    protected by HTTP Basic Authentication.
  - Reverse proxies for `/` (and unmatched paths) and `/i/` to external
    services. Upstream addresses are intentionally omitted from this document.
- `nginx/mime.conf` — MIME type map (reference copy; the image uses the default
  Nginx MIME map).
- `app/` — static HTML pages (`index.html`, log/debug helper pages). Most
  requests are proxied, so these pages are not all reachable by default.
- `railway.json` — Railway Dockerfile build and `/status` health-check settings.
- `.gitignore` — ignores local environment files, logs, TLS files, and tooling.

## Runtime behavior

At container start, `start.sh` rewrites the listen port from the `PORT`
environment variable, configures Basic Auth credentials from `LOGS_USER` and
`LOGS_PASSWORD`, resets the Nginx log files, and launches Nginx in the foreground.
`LOGS_USER` and `LOGS_PASSWORD` should be treated as secrets; do not commit them.
If either variable is unset, the image falls back to built-in credentials.

The deployment listened on plain HTTP inside the container; TLS and wildcard DNS
were handled outside this repository. An older README referenced deployment
scripts and Cloudflare setup files that are not included in this snapshot.

## Historical caveats

This setup is unsuitable for production because it disables upstream TLS
verification, exposes log files behind Basic Auth, uses overly permissive log
file modes, runs without HTTPS termination, and relies on mutable startup
script generation. Do not copy upstream hostnames or credentials from the
configuration into documentation, tickets, or commits.

## License

No license file is currently provided. Licensing remains to be determined.
