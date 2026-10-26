# Cloudflare Workers Setup — Overview

Cloudflare recommends Workers for new projects ("Are you sure you want to use
Pages? … Start new projects with Workers" —
[developers.cloudflare.com/pages/](https://developers.cloudflare.com/pages/)).
The sibling site's Pages-era setup (michael-conrad.com, `CLOUDFLARE_UPDATE.md`)
is historical context only — not used here.

## Dashboard navigation (read first)

The dashboard's "Workers & Pages" surface is drifted on this account:
the sidebar shows **no such option**, and the docs' own deep link
(`dash.cloudflare.com/?to=/:account/workers-and-pages`) does not work
(both observed 2026-10-26; Cloudflare's combined dashboard navigation
rolled 2026-10-12 and the docs' navigation strings predate it). So this
runbook's primary routes are **label-independent**: wrangler CLI commands
and `wrangler.jsonc` config keys — no dashboard navigation required to
set up or deploy. Where a step does need the dashboard, it is marked as
such; if a screen label you see differs from the runbook's doc-stated
label, that is a fact to fix under the maintenance rule: record what the
screen shows, then edit the page here against it.

## Prerequisites

1. Cloudflare account — [developer] verified.
2. Domain `brothertown-language.com` registered, DNS zone on Cloudflare —
   [developer] verified (dig 2026-10-25).
3. In the repo: `wrangler.jsonc`, `build.sh`, `ZOLA_VERSION` tracking and
   producing `public/` — delivered by issue #1. [agent] can check with
   `git ls-files`.

## Executor marks used throughout

- **[developer]** — dashboard/account steps.
- **[agent]** — `curl`, `dig`, build reproduction; no Cloudflare-side operation
  without explicit instruction.

Rollback and teardown exist for everything that follows; if anything goes
wrong, go to [[Cloudflare Workers Setup Rollback Teardown]].

Pages: [[Cloudflare Workers Setup Build Pipeline]] →
[[Cloudflare Workers Setup Domain HTTPS]] →
[[Cloudflare Workers Setup Rollback Teardown]] ·
sources on [[Cloudflare Runbook Facts Log]].

*Co-authored with AI: OpenCode (ollama-cloud/glm-5.3-flash)*