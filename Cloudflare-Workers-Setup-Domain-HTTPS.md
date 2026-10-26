# Cloudflare Workers Setup — Domain & HTTPS

Self-contained for its phase: attach `brothertown-language.com` as a custom
domain and verify HTTPS. Prerequisites ([[Cloudflare Workers Setup Overview]])
and the build pipeline ([[Cloudflare Workers Setup Build Pipeline]]) must be
in place first. Undo path for every step here:
[[Cloudflare Workers Setup Rollback Teardown]].

Grounding for this page:
[developers.cloudflare.com/workers/configuration/routing/custom-domains/](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)
(2026-09-29) and
[developers.cloudflare.com/workers/configuration/routing/workers-dev/](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/)
(2026-09-22).

## 1. Custom-domain attach

1.1 **[developer]** Cloudflare dashboard → the Worker application →
**Settings** → **Domains & Routes** → **Add** → **Custom domain** → enter
`brothertown-language.com` → confirm. For zones the account owns, the DNS
record for the hostname is created automatically (custom-domains docs,
2026-09-29). Because P2 (overview page) established the zone is already on the
same Cloudflare account, no zone-transfer or nameserver change is needed —
that is out of scope (spec, issue #3).

1.2 Decision point — attach fails. Condition = the attach reports a conflict
or unreachable zone → branch = stop and inspect: a custom domain cannot be
created on a hostname with an existing conflicting CNAME record, or on a zone
the account does not own (custom-domains docs, 2026-09-29). Given P2, the
not-owned branch cannot apply unless the domain was attached to a different
Cloudflare account after 2026-10-26 — verify the zone's account in the
dashboard before re-running. The conflicting-CNAME branch: delete the
conflicting record from the zone DNS table (developer-run), then repeat 1.1.

1.3 Decision point — `www` coverage. Condition = `brothertown-language.com`
(the apex) is attached in 1.1 → branch = `www.brothertown-language.com` is NOT
covered: custom-domain matching is exact-hostname; the apex does not cover
`www` and vice versa (custom-domains docs, 2026-09-29). Decide the `www` policy
explicitly:

- **If** `www.` must serve the site: repeat step 1.1 entering
  `www.brothertown-language.com` (auto-creates its record), then add a
  redirect rule (dashboard → the zone → **Rules** → Redirect Rules) sending
  `www.brothertown-language.com/*` →
  `https://brothertown-language.com/$1`, status 301. **[developer]**
- **If** `www.` need not resolve to this site: take no action, and record on
  [[Cloudflare Runbook Facts Log]] that `www` is intentionally uncovered as of
  the attach date.

This runbook's recorded choice: canonical hostname is the apex; the redirect
pattern above is the documented way to cover `www` if that choice changes. One
of the two branches is executed — no open-ended, decide-later instruction
exists on this page.

1.4 **[agent]** Gate D1 (DNS): run
`dig +short brothertown-language.com` and assert the answer is an address
served by Cloudflare (or the documented custom-domain record shape present in
the zone). Run at this checkpoint (prerequisites: the attach in 1.1 done).

## 2. workers.dev coexistence

2.1 Decision point — workers.dev subdomain exposure. Condition = the
production site serves on the custom domain; the auto-assigned
`<name>.workers.dev` URL also serves the same content by default (workers.dev
is enabled by default — [workers.dev docs](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/),
2026-09-22) → branch = choose deliberately:

- **If** the workers.dev URL should not be publicly reachable: disable it —
  either (a) **[developer]** dashboard → the Worker → **Settings → Domains &
  Routes** → toggle the `workers.dev` route off, or (b) **[developer]** set
  `"workers_dev": false` in `wrangler.jsonc` and deploy ([workers.dev docs](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/),
  2026-09-22 names both paths). Path (b) rides a normal PR (commit the config
  change; agent-runnable up to the PR, developer merges and deploys).
- **If** the workers.dev URL may remain: take no action. This runbook does not
  default to leaving it on for a production site; a deliberate choice is
  recorded in the facts log either way.

This runbook's recorded choice at authoring: disable via path (b)
(`"workers_dev": false` — config-tracked, survives rebuilds), executed when
issue #1's `wrangler.jsonc` lands or in a follow-up PR to it.

## 3. HTTPS verification

Grounding: custom domains on Workers provision per-hostname **Advanced
Certificates** automatically — this is not Universal SSL; certificate issuance
and DNS record creation are handled by Cloudflare because it is the
authoritative DNS for the zone ([custom-domains docs](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/),
2026-09-29; Universal SSL comparison context:
[developers.cloudflare.com/ssl/edge-certificates/universal-ssl/](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/),
2026-08-14 — Universal SSL covers only apex + first-level subdomains, which is
why the per-hostname model matters here). **No issuance-time SLA is published
in the current docs (documented gap)** — timing is verified empirically.

3.1 **[agent]** Gate H1 (certificate + response):
`curl -sv https://brothertown-language.com/ -o /dev/null` — expect: TLS
handshake completes with a Cloudflare-issued edge certificate for the hostname
(subject/SAN includes `brothertown-language.com`), and HTTP response status
from the Worker-served site (e.g. `200` from the built `public/` index).

3.2 **[agent]** Gate H2 (DNS record):
`dig +short brothertown-language.com` — expect the auto-created record an
answer consistent with Cloudflare-served A/AAAA addresses.

3.3 **Retry decision point.** Condition = H1 fails the handshake or 3.1's
certificate check within the expected issuance window → branch = re-run the
probe at intervals (start 60 s, then a few minutes) up to ~30 minutes; the
certificate issuance is automatic and undocumented in time, so a green probe
is the only honest gate. If still failing after ~30 minutes AND the attach UI
shows an error state → escalate to the developer with the exact `curl -sv`
output; do not re-run the attach blind. Condition = H1 returns green → branch =
proceed; HTTPS verification for the hostname is complete.

3.4 **[agent]** Gate H3 (content sanity, same checkpoint): the body fetched by
`curl -s https://brothertown-language.com/` matches the built `public/index.html`
of the deployed revision (compare a distinctive string, e.g. the `<title>`).

---

Undo path: [[Cloudflare Workers Setup Rollback Teardown]].
Fact citations: [[Cloudflare Runbook Facts Log]].

*Co-authored with AI: OpenCode (ollama-cloud/glm-5.3-flash)*