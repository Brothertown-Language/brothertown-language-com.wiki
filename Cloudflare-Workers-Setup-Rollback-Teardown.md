# Cloudflare Workers Setup — Rollback & Teardown

Self-contained for both operations. The overview page
([[Cloudflare Workers Setup Overview]]) states rollback and teardown
availability before any dashboard-write step; this page holds the complete
executable detail.

Grounding:
[developers.cloudflare.com/workers/configuration/versions-and-deployments/](https://developers.cloudflare.com/workers/configuration/versions-and-deployments/)
(2026-09-22) and
[.../versions-and-deployments/rollbacks/](https://developers.cloudflare.com/workers/configuration/versions-and-deployments/rollbacks/)
(2026-07-15); teardown cautions from the custom-domains docs
([.../routing/custom-domains/](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/),
2026-09-29).

## 1. Instant rollback

1.1 **[developer]** Cloudflare dashboard → the Worker → **Deployments** →
select a previously published version → **Rollback**. Rollback is instant and
bounded to the **100 most recently published versions** (rollbacks docs,
2026-07-15) — versions older than that are not rollback targets.

1.2 Decision point — target version missing. Condition = the version to roll
back to is no longer among the 100 most recently published → branch =
redeploy a known-good source revision instead: check out the known-good
commit in the repository, and let the production branch (or a temporary
promoted deploy, developer-executed) publish it — a fresh deploy restores the
state without relying on the bounded history.

1.3 Decision point — promotion policy. Condition = a change should be staged
without going live → branch = `wrangler versions upload` publishes a **new
version that is NOT automatically promoted** (versions docs, 2026-09-22);
it is preview/promote-then-deploy material. Condition = the change should go
live on merge → branch = a normal deploy (Workers Builds on `main`).
Recorded choice for this site: normal deploys on `main`;
`wrangler versions upload` is used only when deliberate staging is needed —
execute that deliberately, never as a side effect.

1.4 **[agent]** Gate R1 (after any rollback): `curl -s
https://brothertown-language.com/` returns content of the rolled-back revision
(compare the distinctive string per [[Cloudflare Workers Setup Domain HTTPS]]
gate H3's method).

**[agent]** may run gates only; steps 1.1–1.3 are developer-run.

## 2. Teardown sequence (full removal)

Execute in this exact order — each step removes what a later step would
otherwise leave unreachable-but-billed or stale. **[developer]** for every
dashboard step; **[agent]** for the verification gates.

- **T1 — Disconnect the build integration.** Worker → **Settings → Build** →
  disconnect the Git integration. Stops Workers Builds from rebuilding while
  teardown proceeds.
- **T2 — Remove the custom domain.** Worker → **Settings → Domains & Routes**
  → delete the `brothertown-language.com` custom domain (and `www` attachment
  if T-branch of domain step 1.3 created one).
- **T3 — Inspect the zone's DNS records; delete leftovers.** Domain → the
  zone's DNS table → check for records the attach auto-created
  (`brothertown-language.com` and optional `www`). **Documented auto-cleanup
  behavior is absent from the current docs** (documented gap — the
  custom-domains page does not state records are removed on detach); verify
  the actual state on detach and delete any record left behind
  (developer-run). Record on [[Cloudflare Runbook Facts Log]] what was
  observed, with the date.
- **T4 — Manually remove the leftover Advanced Certificate.** Zone →
  **SSL/TLS → Edge Certificates** → delete the Advanced Certificate for
  `brothertown-language.com` (and `www`, if issued). **Documented caution
  (custom-domains docs, 2026-09-29): the certificate is NOT auto-deleted** —
  leaving it is a stale edge resource.
- **T5 — Delete the Worker.** Worker → **Settings** → delete the application.
- **T6 — [agent] Gate T-verify: `curl -sv https://brothertown-language.com/`
  exits without a successful TLS handshake / HTTP response (connection or
  resolution failure is the expected outcome), confirming the domain no longer
  serves.**

Decision point — teardown scope. Condition = only the hosting is being moved
but the domain and zone stay → branch = T1–T6 execute in full; the zone and
registration are outside this runbook's lifecycle and are never touched beyond
the T3 record cleanup. The registration/DNS-zone creation namespace is out of
scope (spec issue #3) in both directions.

---

Pre-write reference: [[Cloudflare Workers Setup Overview]].
Post-teardown facts: [[Cloudflare Runbook Facts Log]].

*Co-authored with AI: OpenCode (ollama-cloud/glm-5.3-flash)*