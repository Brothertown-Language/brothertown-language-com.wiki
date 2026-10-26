# Cloudflare Workers Setup — Rollback & Teardown

Two simple operations. Source:
[rollbacks](https://developers.cloudflare.com/workers/configuration/versions-and-deployments/rollbacks/)
and
[custom domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/).

## Rollback

- **[developer]** Dashboard → **Deployments** → pick a previous version →
  **Rollback**. Instant; covers the 100 most recent versions. A rollback
  creates a new deployment that becomes active across all routes/domains.
- **Promotion policy (choose once, per deploy pipeline):** plain
  `wrangler deploy` publishes a new version and promotes it to 100% of
  traffic immediately. `wrangler versions upload` instead saves a version
  **without** promoting it — use it if builds should save versions for later
  manual promotion rather than auto-deploying on every push.
- **[agent]** Confirm: `curl -s https://brothertown-language.com/` shows the
  previous content.

## Teardown (full removal), in order

1. **[developer]** Open the Workers & Pages area (direct link:
   [dash.cloudflare.com/?to=/:account/workers-and-pages](https://dash.cloudflare.com/?to=/:account/workers-and-pages)
   — sidebar labels vary, see the overview's navigation note) → select the
   Worker → **Settings** → **Builds** → **Disconnect** (per the Builds docs,
   2026-10-15).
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