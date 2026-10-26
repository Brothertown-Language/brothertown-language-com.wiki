# Cloudflare Runbook Facts Log

One line per fact, with its source and the date it was verified.

**Maintenance rule:** before editing a runbook page, re-check the step against
the cited doc — never from memory or cache. Facts here verified 2026-10-26
unless noted.

| Fact | Source | Verified |
|------|--------|----------|
| "Start new projects with Workers"; Pages still documented, no sunset deadline | [developers.cloudflare.com/pages/](https://developers.cloudflare.com/pages/) · [migrate-from-pages](https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/) | 2026-08-25 / 2026-10-12 |
| Build command arbitrary; deploy default `npx wrangler deploy`; production branch setting; PR-comment Preview URLs | [builds](https://developers.cloudflare.com/workers/ci-cd/builds/) · [configuration](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/) | 2026-10-15 / 2026-09-22 |
| Connect flows: new Worker — **Workers & Pages** → **Create application** → **GitHub** → (authenticate) → select repository → configure → **Save and Deploy**; existing Worker — **Settings** → **Builds** → **Connect**; disconnect — same path → **Disconnect**; build status/PR-comments via "Cloudflare Workers & Pages" GitHub App; CAUTION: dashboard Worker name must match the Wrangler config `name` or the build fails; autoconfig PRs for repos without a config | [builds](https://developers.cloudflare.com/workers/ci-cd/builds/) · [git-integration](https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/) · [github-integration](https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/github-integration/) | 2026-10-15 / 2026-10-01 |
| Cold-start + CI alternatives: dashboard creation walkthrough; C3 CLI (`npm create cloudflare@latest`, "Static site" template) + `npx wrangler deploy`; CI users set the "deploy command" | [get-started: dashboard](https://developers.cloudflare.com/workers/get-started/dashboard/) · [static-assets get-started](https://developers.cloudflare.com/workers/static-assets/get-started/) | 2026-06-25 / 2026-08-25 |
| Build image: Ubuntu 24.04 x86_64; Node 24.21.0 default / 22.23.2 present; Zola NOT preinstalled and NO Zola version-override hook (image override vars/files cover only preinstalled tools); curl/wget/unzip present | [build-image](https://developers.cloudflare.com/workers/ci-cd/builds/build-image/) | 2026-10-24 |
| Builds limits: free 3,000 build-minutes/month, 1 concurrent build, 20-minute timeout (**oldest page in the facts set** — re-verify this one first when touching it) | [builds limits & pricing](https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/) | 2026-05-29 |
| Previews (branch-oriented, distinct from Version URLs): PR-comment posting of preview URLs; workers.dev-form preview URL carries `X-Robots-Tag: noindex`; custom-domain previews protected via Cloudflare Access | [builds](https://developers.cloudflare.com/workers/ci-cd/builds/) · [configuration](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/) · [previews](https://developers.cloudflare.com/workers/previews/) | 2026-10-15 / 2026-09-22 / 2026-09-24 |
| wrangler.jsonc: mandatory `name` + `compatibility_date`; `assets.directory`; `not_found_handling "404-page"`; assets-only needs no script | [wrangler configuration](https://developers.cloudflare.com/workers/wrangler/configuration/) · [static assets](https://developers.cloudflare.com/workers/static-assets/) | 2026-10-20 / 2026-10-12 |
| Zola 0.23.6 latest (2026-09-12), asset `zola-v0.23.6-x86_64-unknown-linux-gnu.tar.gz`; wrangler 4.152.0 | [Zola releases](https://api.github.com/repos/getzola/zola/releases/latest) · npm `dist-tags` | 2026-10-26 |
| Domain attach: auto DNS record on owned zones; conflict on existing CNAME or non-owned zone; exact-hostname (apex ≠ `www`); Advanced Certificate per hostname, not auto-deleted on removal | [custom domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/) | 2026-09-29 |
| workers.dev on by default; disable via Settings toggle or `"workers_dev": false` | [workers.dev](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/) | 2026-09-22 |
| Rollbacks instant, last 100 versions; `wrangler versions upload` not auto-promoted | [rollbacks](https://developers.cloudflare.com/workers/configuration/versions-and-deployments/rollbacks/) | 2026-07-15 |
| External CI/CD alternative: GitHub Actions with `cloudflare/wrangler-action@v4` + scoped API token ("Edit Cloudflare Workers" template) — alternative to Workers Builds, not the chosen path | [external CI/CD: GitHub Actions](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/) | 2026-10-18 |
| UI fact of record: the developer's dashboard (2026-10-26) shows **no "Workers & Pages" sidebar option** — sidebar labels vary across dashboard rollouts. Runbook navigation steps route through the docs' own deep links (`dash.cloudflare.com/?to=/:account/workers-and-pages`), which land on the target page regardless of sidebar naming | developer observation (dashboard, 2026-10-26) · deep links as published on the cited docs pages ([builds](https://developers.cloudflare.com/workers/ci-cd/builds/), [dashboard get-started](https://developers.cloudflare.com/workers/get-started/dashboard/)) | 2026-10-26 | 
| Static-asset limits: 20,000 files (free), 25 MiB/file; asset requests free | [limits](https://developers.cloudflare.com/workers/platform/limits/) · [billing & limitations](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/) | 2026-10-12 |

Pages: [[Cloudflare Workers Setup Overview]] ·
[[Cloudflare Workers Setup Build Pipeline]] ·
[[Cloudflare Workers Setup Domain HTTPS]] ·
[[Cloudflare Workers Setup Rollback Teardown]].

*Co-authored with AI: OpenCode (ollama-cloud/glm-5.3-flash)*