# Cloudflare Workers Setup — Domain & HTTPS

Attach the domain and verify HTTPS. Prerequisites in place first (build
pipeline: [[Cloudflare Workers Setup Build Pipeline]]). Sources:
[Workers custom domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)
(config section fetched 2026-10-26; page 2026-09-29) and
[workers.dev](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/)
(2026-09-22).

Pre-check (documented caution): a custom domain cannot be created on a
hostname that already carries a conflicting CNAME DNS record, or on a zone
this account does not own. The `brothertown-language.com` zone is on this
account; clear any pre-existing conflicting record first.

## A. Attach via configuration (primary route — no dashboard navigation)

Add the two keys to `wrangler.jsonc` (tracked in the repo, from issue #1):

```jsonc
{
  "name": "brothertown-language-com",
  "compatibility_date": "2026-10-26",
  "assets": { "directory": "./public", "not_found_handling": "404-page" },
  "workers_dev": false,
  "routes": [
    { "pattern": "brothertown-language.com", "custom_domain": true }
  ]
}
```

1. **[agent / developer]** Redeploy:
   `CLOUDFLARE_API_TOKEN=<token> CLOUDFLARE_ACCOUNT_ID=<account-id> npx wrangler deploy`.
   Because `custom_domain = true` on the zone the account owns, Cloudflare
   creates the DNS record and issues the certificate automatically on deploy
   — no dashboard step.
2. **[developer]** www: exact hostname only — the apex does not cover `www`.
   To serve/redirect `www` too: add
   `{ "pattern": "www.brothertown-language.com", "custom_domain": true }` as
   a second route and let a Redirect Rule (`www.brothertown-language.com/*`
   → `https://brothertown-language.com/$1`, 301) send it to the apex, or
   configure the redirect on the zone. Decision point: serve both hostnames
   as custom domains vs redirect the uncovered one — either is documented;
   this site's choice: apex as the custom domain + `www` redirected.

## B. Attach via the dashboard (alternate route)

The dashboard's sidebar labels are drifted on this account (see the
overview's navigation note); the strings below are per the current docs.

1. **[developer]** Open the Worker → **Settings → Domains & Routes** →
   **Add → Custom domain** → `brothertown-language.com` → confirm. Cloudflare
   creates the DNS record automatically (the zone is on this account).
2. **[developer]** workers.dev: the `<name>.workers.dev` URL serves the same
   content by default. Disable it with `"workers_dev": false` in
   `wrangler.jsonc` (as in the config above) or via the Settings toggle. This
   site disables it.

## Verify HTTPS (both routes)

Workers custom domains provision per-hostname **Advanced Certificates** (not
Universal SSL certificates — those cover only apex + first-level
subdomains), with **no Advanced Certificate Manager subscription required**.
Because Cloudflare is the authoritative DNS, the DNS record and the
certificate are issued automatically. No issuance-time SLA is published in
the current docs, so treat timing empirically: the gate outcome decides —
re-run the probe, retry until green or escalate.

- **[agent]** `curl -sv https://brothertown-language.com/ -o /dev/null` — TLS
  handshake with a Cloudflare cert for the hostname, HTTP 200.
- **[agent]** `dig +short brothertown-language.com` — a Cloudflare-served
  address.
- **[agent]** `curl -s https://brothertown-language.com/` matches the built
  site (compare the `<title>` against `public/index.html`).

Undo: [[Cloudflare Workers Setup Rollback Teardown]] ·
sources: [[Cloudflare Runbook Facts Log]].

*Co-authored with AI: OpenCode (ollama-cloud/glm-5.3-flash)*