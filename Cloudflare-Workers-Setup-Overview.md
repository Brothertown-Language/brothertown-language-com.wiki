# Cloudflare Workers Setup — Overview

Self-contained for its phase: selection record, prerequisites, blast radius,
executor split, and rollback availability. No step on this page writes to the
platform.

## Platform selection (recorded with evidence)

Cloudflare's current documentation recommends Workers as the platform for new
projects. The Pages docs open with the interstitial: **"Are you sure you want
to use Pages? … Start new projects with Workers."**
([developers.cloudflare.com/pages/](https://developers.cloudflare.com/pages/),
date on page 2026-08-25). The Pages→Workers migration guide is voluntary and
announces no sunset deadline
([developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/](https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/),
date on page 2026-10-12).

Decision point — platform choice: condition = a new static site being set up
in 2026-10 → branch = Workers with Static Assets, because the current docs
name Workers the primary platform and impose no deadline forcing the choice;
no branch exists for Pages. Historical context, superseded: the sibling site
(michael-conrad.com) was set up on Cloudflare Pages (Build System v3) in the
sibling's own era — that Pages-era practice, including its `CLOUDFLARE_UPDATE.md`
pattern, is recorded here only as historical context and is NOT the basis for
any mechanism in this runbook. Each mechanism below is grounded in current
Workers docs citations.

## Prerequisites (all before any later page's first step)

| # | Prerequisite | State of record | Evidence |
|---|--------------|-----------------|----------|
| P1 | A Cloudflare account exists and the executor can log into it | Account preregistered by the developer | Developer statement 2026-10-26 |
| P2 | Domain `brothertown-language.com` is registered and its DNS zone is on Cloudflare, owned by the same account | Verified live: dig checks 2026-10-25 (issue #1's record); developer statement 2026-10-26 | Issue #1 record |
| P3 | Repo-side deployment artifacts exist in the repository: `wrangler.jsonc`, the build entry (`build.sh`), `ZOLA_VERSION`, and a committed build producing `public/` | Delivered by base-setup issue #1 as revised to the Workers basis (2026-10-26 decision) | Issue #1 record |
| P4 | The repository's default branch is `main` and is the branch you intend to deploy | Repo state | Repo configuration |

If any prerequisite is missing, resolve it before continuing — later pages
assume all four. P1/P2 are developer-verified; P3 is agent-checkable
(`git ls-files` in the repository root).

## Blast radius

The first cloud-side write in this runbook is the build integration connect on
[[Cloudflare Workers Setup Build Pipeline]]. Everything before it is read-only.
Full damage-containment detail: every dashboard-write step can be undone —

- deployments roll back instantly (bounded to the 100 most recently published
  versions);
- the entire instance tears down cleanly (disconnect builds → detach domain →
  check DNS → remove certificate → delete Worker) per
  [[Cloudflare Workers Setup Rollback Teardown]];
- the DNS zone itself is **not** owned by this Worker's lifecycle: teardown
  deletes records that Cloudflare auto-created for the domain attach
  (verify-on-detach; see the teardown page), but it never touches unrelated
  zone records.

Read [[Cloudflare Workers Setup Rollback Teardown]] before your first
dashboard write to know the undo path; it is the next-stop for any operation
that goes wrong.

## Executor split (applies to every runbook page)

- **[developer]** — cloud/dashboard steps and anything involving the
  Cloudflare account. Production/access operations are not agent-reachable
  without explicit instruction.
- **[agent]** — agent-runnable verification gates: `curl`, `dig`, local build
  reproduction, repo-side checks. The agent executes no Cloudflare-side
  operation without explicit instruction.

Every step is marked. A step without a mark is a runbook defect — fix it per
the maintenance rule before proceeding ([[Cloudflare Runbook Facts Log]]).

## Version currency snapshot (verified at authoring 2026-10-26)

Recorded here and maintained on [[Cloudflare Workers Setup Build Pipeline]]:
Zola latest stable v0.23.6 (published 2026-09-12); wrangler latest 4.152.0;
Workers Builds image Ubuntu 24.04 x86_64 with Node 24.21.0 default (22.23.2
also preinstalled). Sources and refresh procedure:
[[Cloudflare Workers Setup Build Pipeline]] and [[Cloudflare Runbook Facts Log]].

---

Next phase: [[Cloudflare Workers Setup Build Pipeline]].
Undo path for this whole setup: [[Cloudflare Workers Setup Rollback Teardown]].

*Co-authored with AI: OpenCode (ollama-cloud/glm-5.3-flash)*