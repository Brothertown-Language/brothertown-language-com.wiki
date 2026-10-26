# Cloudflare Workers Setup — Overview

Cloudflare recommends Workers for new projects ("Are you sure you want to use
Pages? … Start new projects with Workers" —
[developers.cloudflare.com/pages/](https://developers.cloudflare.com/pages/)).
The sibling site's Pages-era setup (michael-conrad.com, `CLOUDFLARE_UPDATE.md`)
is historical context only — not used here.

## Dashboard navigation (read first)

Observed on this account, 2026-10-26: the login carries **multiple accounts**;
the sidebar shows **no "Workers & Pages" option**; the docs' own deep link
(`dash.cloudflare.com/?to=/:account/workers-and-pages`) **does not work**.
Cloudflare's combined dashboard navigation rolled 2026-10-12 and the docs'
nav strings date before it.

So this runbook is **dashboard-only and label-recorded**: every step is a
click, the tracked build script runs inside Cloudflare's build system (never
in a terminal), and the verification probes (curl, dig) are agent-run, not
yours. Where the runbook names a screen label (from the docs, dated), treat
it as the expected label: if your screen's words differ, your screen is the
fact of record — apply the maintenance rule ([[Cloudflare Runbook Facts
Log]]) and note the observed label for the runbook's next edit.

### Step zero: account

1. **[developer]** You are under one login with multiple accounts. Identify
   the account whose zone carries `brothertown-language.com` and switch to
   it — the account switcher lives on the dashboard's top bar next to the
   account name. Everything after this step happens on that account.

## Prerequisites

1. Cloudflare account — [developer] verified; the domain's zone account
   identified (step zero above).
2. Domain `brothertown-language.com` registered, DNS zone on Cloudflare —
   [developer] verified (dig 2026-10-25).
3. In the repo: `wrangler.jsonc`, `build.sh`, `ZOLA_VERSION` tracking and
   producing `public/` — delivered by issue #1. [agent] can check with
   `git ls-files`.

## Executor marks used throughout

- **[developer]** — dashboard/account steps: clicks only; no terminal.
- **[agent]** — verification probes (curl, dig, build reproduction); no
  Cloudflare-side operation without explicit instruction.

## Blast radius

What this runbook's procedures create and touch, each reversible via
[[Cloudflare Workers Setup Rollback Teardown]]:

- the assets-only Worker application (created on connect; deleted from the
  dashboard);
- the `workers.dev` hostname serving (enabled by default; disabled from the
  dashboard per the domain page);
- the auto-created DNS record for `brothertown-language.com` on the zone
  account (created on domain attach; removed at teardown, checked
  step-by-step);
- the per-hostname Advanced Certificate (issued automatically; removed
  manually under SSL/TLS → Edge Certificates at teardown — not auto-deleted).

Rollback and teardown exist for everything that follows; if anything goes
wrong, go to [[Cloudflare Workers Setup Rollback Teardown]].

Pages: [[Cloudflare Workers Setup Build Pipeline]] →
[[Cloudflare Workers Setup Domain HTTPS]] →
[[Cloudflare Workers Setup Rollback Teardown]] ·
sources on [[Cloudflare Runbook Facts Log]].

*Co-authored with AI: OpenCode (ollama-cloud/glm-5.3-flash)*