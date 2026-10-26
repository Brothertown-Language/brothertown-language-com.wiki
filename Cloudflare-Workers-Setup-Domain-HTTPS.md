# Cloudflare Workers Setup — Domain & HTTPS

Attach the domain and verify HTTPS. Prerequisites in place first (build
pipeline: [[Cloudflare Workers Setup Build Pipeline]]). Sources:
[Workers custom domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)
(page 2026-09-29) and
[workers.dev](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/)
(2026-09-22).

Pre-check (documented caution): a custom domain cannot be created on a
hostname that already carries a conflicting CNAME DNS record, or on a zone
the account does not own. The `brothertown-language.com` zone is on this
account (overview step zero); clear any pre-existing conflicting record
first — the zone's DNS screens are reached from the zone (domain) entry in
the sidebar, not from the Workers area.

## Attach

1. **[developer]** Open the Worker/project → **Settings → Domains & Routes**
   → **Add → Custom domain** → `brothertown-language.com` → confirm.
   (Doc-current labels; if your screen's words differ, that is a fact to fix
   under the maintenance rule.) Cloudflare creates the DNS record
   automatically — the zone is on this account.
2. **[developer]** www: exact hostname only — the apex does not cover `www`.
   To serve/redirect `www` too: attach
   `www.brothertown-language.com` the same way and add a Redirect Rule
   (`www.brothertown-language.com/*` → `https://brothertown-language.com/$1`,
   301) on the zone's Redirect Rules screen. Decision point: serve both
   hostnames as custom domains vs redirect the uncovered one to the apex —
   this site's choice: apex as the custom domain + `www` redirected.
3. **[developer]** workers.dev: the `<name>.workers.dev` URL serves the same
   content by default. Disable it from the Workers settings screen
   (the docs' label: Settings → Domains & Routes → workers.dev → **Disable**;
   if your screen shows different wording, record it — maintenance rule).
   This site disables it.

## Verify HTTPS (the agents' gates)

Workers custom domains provision per-hostname **Advanced Certificates** (not
Universal SSL certificates — those cover only apex + first-level
subdomains), with **no Advanced Certificate Manager subscription required**.
Because Cloudflare is the authoritative DNS, the DNS record and the
certificate are issued automatically. No issuance-time SLA is published in
the current docs, so treat timing empirically: the gate outcome decides —

- **[agent]** `curl -sv https://brothertown-language.com/ -o /dev/null` — TLS
  handshake with a Cloudflare cert for the hostname, HTTP 200.
- **[agent]** `dig +short brothertown-language.com` — a Cloudflare-served
  address.
- **[agent]** `curl -s https://brothertown-language.com/` matches the built
  site (compare the `<title>` against `public/index.html`).

Re-run the probes until green or escalate.

Undo: [[Cloudflare Workers Setup Rollback Teardown]] ·
sources: [[Cloudflare Runbook Facts Log]].

*Co-authored with AI: OpenCode (ollama-cloud/glm-5.3-flash)*