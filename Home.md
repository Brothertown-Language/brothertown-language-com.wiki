# brothertown-language-com — wiki

This wiki hosts the **Cloudflare Workers setup runbook** for the hosted
instance of brothertown-language.com (`Brothertown-Language/brothertown-language-com`,
issue [#3](https://github.com/Brothertown-Language/brothertown-language-com/issues/3)).
The wiki page set is the single record of truth for cloud-side operation — the
repository carries no second copy of it.

## Runbook pages, in read order

1. **[[Cloudflare Workers Setup Overview]]** — why Workers (with the dated
   primary-source evidence), prerequisites, blast radius, who runs what
   (developer vs agent), and where rollback/teardown live.
2. **[[Cloudflare Workers Setup Build Pipeline]]** — connecting the repo, the
   assets-only `wrangler.jsonc` deployment unit, the pinned-Zola build entry,
   and version currency with its refresh procedure.
3. **[[Cloudflare Workers Setup Domain HTTPS]]** — attaching
   `brothertown-language.com` as a custom domain and verifying HTTPS.
4. **[[Cloudflare Workers Setup Rollback Teardown]]** — instant rollback and
   the complete teardown sequence.
5. **[[Cloudflare Runbook Facts Log]]** — every operative platform fact with
   its primary-source URL and verification date, plus the re-verify-before-edit
   maintenance rule.

## Scope notes

- Dashboard execution happens on the developer's Cloudflare account. The agent
  executes no Cloudflare-side operation without explicit instruction. See the
  executor split on the overview page.
- The in-repo deployment artifacts the runbook consumes (`wrangler.jsonc`,
  build entry, `ZOLA_VERSION`, built `public/`) belong to base-setup issue #1.

*Co-authored with AI: OpenCode (ollama-cloud/glm-5.3-flash)*