# Cloudflare Workers Setup — Rollback & Teardown

Two dashboard operations. Sources:
[rollbacks](https://developers.cloudflare.com/workers/configuration/versions-and-deployments/rollbacks/)
(2026-07-15) and
[custom domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)
(2026-09-29). All steps are clicks on the domain's zone account; the
[agent] confirmation probes stay agent-run.

## Rollback

- **[developer]** Worker/project → **Deployments** → pick a previous version
  → **Rollback**. Instant; covers the 100 most recent versions; the rollback
  becomes the active deployment across all routes/domains.
- **[agent]** Confirm: `curl -s https://brothertown-language.com/` shows the
  previous content.

Promotion-policy note (why production builds land immediately): the default
deploy command publishes a new version and promotes it to 100% of traffic
right away; a `wrangler versions upload`-configured deploy command would
instead save versions without promoting them (a Cloudflare-side
configuration; not used here).

## Teardown (full removal), in order

1. **[developer]** Worker/project → **Settings** → **Builds** →
   **Disconnect** (doc-current labels, 2026-10-15; if your screen's words
   differ, record them — maintenance rule). Do this first so an automated
   build cannot re-create the domain.
2. **[developer]** Worker/project → **Settings → Domains & Routes** →
   delete the custom domain (`www`, if attached, too).
3. **[developer]** Zone-side leftovers: the DNS record the attach created
   and the Advanced Certificate are not documented as auto-cleaned on
   detach — check the zone's DNS table and delete any leftover record;
   delete the leftover Advanced Certificate manually under **SSL/TLS → Edge
   Certificates** (zone screens, not the Workers area).
4. **[developer]** Delete the Worker/project itself (its delete control).
5. **[agent]** Confirm the domain no longer serves:
   `curl -s https://brothertown-language.com/` fails to connect.

Sources: [[Cloudflare Runbook Facts Log]].

*Co-authored with AI: OpenCode (ollama-cloud/glm-5.3-flash)*