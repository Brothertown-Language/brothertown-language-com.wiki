# Cloudflare Workers Setup — Domain & HTTPS

Attach and verify the domain. Prerequisites in place first (build pipeline:
[[Cloudflare Workers Setup Build Pipeline]]). Source:
[Workers custom domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)
and
[workers.dev](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/).

## Steps

0. **[developer]** Pre-check (documented caution): a custom domain cannot be
   created on a hostname that already carries a conflicting CNAME DNS record,
   or on a zone this account does not own. `brothertown-language.com`'s zone
   is on this account; clear any pre-existing conflicting record first.
1. **[developer]** Open the Worker (from the Workers & Pages area — direct
   link in the overview's navigation note) → **Settings → Domains & Routes**
   → **Add → Custom domain** → `brothertown-language.com` → confirm. Cloudflare
   creates the DNS record automatically (the zone is on this account).
2. **[developer]** www: exact hostname only — the apex does not cover `www`.
   If `www` should work too, repeat step 1 for `www.brothertown-language.com`
   and add a Redirect Rule: `www.brothertown-language.com/*` →
   `https://brothertown-language.com/$1`, 301.
3. **[developer]** workers.dev: the `<name>.workers.dev` URL serves the same
   content by default. Disable it with `"workers_dev": false` in
   `wrangler.jsonc` (or the Settings toggle). This site disables it.

## Verify HTTPS

Workers custom domains provision per-hostname **Advanced Certificates** (not
Universal SSL certificates — those cover only apex + first-level
subdomains), with **no Advanced Certificate Manager subscription required**.
Because Cloudflare is the authoritative DNS, the DNS record and the
certificate are issued automatically on attach. No issuance-time SLA is
published in the current docs, so treat timing empirically: the gate outcome
decides — re-run the probe, retry until green or escalate.

- **[agent]** `curl -sv https://brothertown-language.com/ -o /dev/null` — TLS
  handshake with a Cloudflare cert for the hostname, HTTP 200.
- **[agent]** `dig +short brothertown-language.com` — a Cloudflare-served
  address.
- **[agent]** `curl -s https://brothertown-language.com/` matches the built
  site (compare the `<title>` against `public/index.html`).

Undo: [[Cloudflare Workers Setup Rollback Teardown]] ·
sources: [[Cloudflare Runbook Facts Log]].

*Co-authored with AI: OpenCode (ollama-cloud/glm-5.3-flash)*