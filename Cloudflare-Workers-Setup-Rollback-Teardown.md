# Cloudflare Workers Setup — Rollback & Teardown

Two simple operations. Source:
[rollbacks](https://developers.cloudflare.com/workers/configuration/versions-and-deployments/rollbacks/)
and
[custom domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/).

## Rollback

- **[developer]** Dashboard → the Worker → **Deployments** → pick a previous
  version → **Rollback**. Instant; covers the 100 most recent versions; the
  rollback becomes the active deployment across all routes/domains.
- **[developer]** CLI equivalent (label-independent): `npx wrangler rollback`
  with the API token + account ID (per the rollbacks docs, 2026-07-15).
- **Promotion policy (choose once, per deploy pipeline):** plain
  `wrangler deploy` publishes a new version and promotes it to 100% of
  traffic immediately. `wrangler versions upload` instead saves a version
  **without** promoting it — use it if builds should save versions for later
  manual promotion rather than auto-deploying on every push.
- **[agent]** Confirm: `curl -s https://brothertown-language.com/` shows the
  previous content.

## Teardown (full removal), in order

1. **[developer]** Disconnect the build integration (route-B setups):
   dashboard → the Worker → **Settings** → **Builds** → **Disconnect**
   (docs strings, 2026-10-15; label drift applies — see the overview's
   navigation note). Do this first so an automated build cannot re-create
   the domain.
2. **[developer]** Remove the custom domain: delete the `"routes"` entry
   (`custom_domain = true`) from `wrangler.jsonc` and redeploy
   (`npx wrangler deploy`).
3. **[developer]** Zone-side leftovers: the DNS record the attach created
   and the Advanced Certificate are not documented as auto-cleaned on
   detach. Check the zone's DNS table and delete any leftover record;
   delete the leftover Advanced Certificate manually under **SSL/TLS → Edge
   Certificates** (both are zone screens, not the Workers area).
4. **[developer]** Delete the Worker: `npx wrangler delete`
   (CLI, label-independent) — or the dashboard's delete on the Worker.
5. **[agent]** Confirm the domain no longer serves:
   `curl -s https://brothertown-language.com/` fails to connect.

Sources: [[Cloudflare Runbook Facts Log]].
2. **[developer]** Settings → Domains & Routes → delete the custom domain
   (and `www`, if attached).
3. **[developer]** Zone DNS table: delete any record left behind by the attach
   (auto-cleanup isn't documented — check).
4. **[developer]** SSL/TLS → Edge Certificates: delete the leftover Advanced
   Certificate (not auto-deleted).
5. **[developer]** Delete the Worker.
6. **[agent]** Confirm the domain no longer serves:
   `curl -s https://brothertown-language.com/` fails to connect.

Sources: [[Cloudflare Runbook Facts Log]].

*Co-authored with AI: OpenCode (ollama-cloud/glm-5.3-flash)*