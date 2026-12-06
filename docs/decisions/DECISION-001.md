# DECISION-001: Run a Secure Pride gateway separate from the personal one

**Status**: Accepted — directed by the founder ("clone and adapt it for secure pride").
**Date**: 2026-11-29
**Category**: Infrastructure, credentials
**Decision ID**: DECISION-001

## Context

`Secure-Pride/secure-pride` commits failed through the founder's personal
gateway (`mazze93/github-mcp-gateway`) with HTTP 403 "Resource not accessible
by integration". The personal GitHub App `mcp-gateway-gh93` is installed only
on the `mazze93` account. A user-to-server token reaches only installations
the App has, so no code change in the personal gateway could fix this. The App
is also private, so it cannot be installed on an organization unless it is
made public.

## Options

**A. Make `mcp-gateway-gh93` public and install it on Secure-Pride.** One
gateway, but it widens a personal App and puts nonprofit repos behind the
same refresh token as personal ones.

**B. Deploy a separate gateway for the organization from the template.**
Its own org-owned GitHub App, Worker, KV namespace, and allowlist. **Chosen.**

## Decision

This repository was created from the `mazze93/github-mcp-gateway` template
and follows its README setup path.

| Item | Value |
| --- | --- |
| Worker | `secure-pride-mcp-gateway` |
| Hostname | `https://mcp.securepride.org` (custom domain on the `securepride.org` zone) |
| MCP endpoint | `https://mcp.securepride.org/mcp` |
| KV namespace | `secure-pride-mcp-gateway-OAUTH_KV` = `81dab430e72a4f9f98d3aa85865d02d7` |
| Allowlist | `ALLOWED_GITHUB_LOGINS = "mazze93"` (one operator, per the template's threat model) |
| Alternate URLs | `workers_dev = false`, `preview_urls = false` |
| Workers Logs | Off |

Departures from the template:

- **Custom domain instead of `workers.dev`.** The zone's WAF and bot
  protection apply. The template notes that `POST /register` has no rate
  limiting on `workers.dev` because there is no zone. The zone's single
  Free-plan rate-limit rule is already used by the scanner, so a rule for
  `/register` is not part of this change.
- **Workers Logs off.** An invocation log records the request URL, and
  `/callback` carries GitHub's one-time OAuth `code`. This follows the
  Secure-Pride/secure-pride precedent (DECISION-015 there). `npm run tail`
  still streams live logs on demand.

## Credentials (Tier 3 — founder only)

None of these values are stored in this repository.

1. Create the org-owned GitHub App at
   `https://github.com/organizations/Secure-Pride/settings/apps/new` with the
   README's table, using `https://mcp.securepride.org` as the homepage and
   `https://mcp.securepride.org/callback` as the callback URL.
2. Opt in to user-to-server token expiration, then install the App on
   Secure-Pride with **Only select repositories**.
3. Set the Worker secrets: `GITHUB_APP_CLIENT_ID`, `GITHUB_APP_CLIENT_SECRET`,
   and `COOKIE_ENCRYPTION_KEY` (`openssl rand -hex 32`).
4. Add the repository secrets `CLOUDFLARE_API_TOKEN` and
   `CLOUDFLARE_ACCOUNT_ID` for `deploy.yml`. Prefer a token scoped to this
   Worker, the KV namespace, and the `securepride.org` zone's Worker routes.
5. Set the repository variable `WORKER_BASE_URL` to `https://mcp.securepride.org`.
   `deploy.yml` now falls back to this URL as well.

## Not changed yet

- `Dockerfile`, `release.yml`, and the README still describe the upstream
  toolchain image and deployment. Releases from this repository are not set up.
- The landing and consent pages keep the template's styling.
- Organization-specific tools are follow-up work and need their own decision.

## Verification

Before merge: `npm run typecheck`, `npm test` (109 tests in 12 files passed
on 2026-11-29), and `npx wrangler deploy --dry-run` (binds `OAUTH_KV` to
`81dab430…` and `ALLOWED_GITHUB_LOGINS` to `mazze93`).

After the credentials exist: the `deploy.yml` run produces jobs and its smoke
test passes against `https://mcp.securepride.org`. Then connect a client to
`/mcp`, make one read call, and make one write call on a Secure-Pride
repository.

## Rollback

Delete the `mcp.securepride.org` custom domain and the Worker. The personal
gateway is unaffected. Uninstall the org App to revoke all of its tokens.
