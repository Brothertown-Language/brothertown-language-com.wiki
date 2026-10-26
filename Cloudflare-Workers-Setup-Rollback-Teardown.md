# Cloudflare Workers Setup — Rollback & Teardown

Two simple operations. Source:
[rollbacks](https://developers.cloudflare.com/workers/configuration/versions-and-deployments/rollbacks/)
and
[custom domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/).

## Rollback

- **[developer]** Dashboard → **Deployments** → pick a previous version →
  **Rollback**. Instant; covers the 100 most recent versions.
- **[agent]** Confirm: `curl -s https://brothertown-language.com/` shows the
  previous content.

## Teardown (full removal), in order

1. **[developer]** Settings → Build → disconnect the Git integration.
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