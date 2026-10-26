# Cloudflare Runbook Facts Log

Every operative platform fact used by the runbook pages, with its primary
source URL and verification date. Pages:
[[Cloudflare Workers Setup Overview]] ·
[[Cloudflare Workers Setup Build Pipeline]] ·
[[Cloudflare Workers Setup Domain HTTPS]] ·
[[Cloudflare Workers Setup Rollback Teardown]].

## Maintenance rule (binding on every editor of this wiki, developer or agent)

**Re-verify before edit.** A dashboard step that no longer matches the runbook
is re-verified against the cited docs — memory and cached pages are not
grounds — by whoever edits the runbook page, before that page is edited. Facts
below carry their verification date; refresh values (versions, limits) per the
refresh procedure on [[Cloudflare Workers Setup Build Pipeline]], then update
this log in the same edit.

## Facts

| Fact | Source (URL) | Date on page / fetch | Confidence |
|------|-------------|----------------------|------------|
| "Are you sure you want to use Pages? … Start new projects with Workers" interstitial on the Pages docs; Pages creation flows still documented | developers.cloudflare.com/pages/ | 2026-08-25 | high |
| Pages→Workers migration guide voluntary; no sunset deadline announced | developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/ | 2026-10-12 | high |
| Assets-only static config: assets served with no Worker script, no binding; `not_found_handling "404-page"` | developers.cloudflare.com/workers/static-assets/ | 2026-10-12 | high |
| Workers Builds git integration: navigation; arbitrary build command; deploy command default `npx wrangler deploy`; production branch setting; PR-comment posting of Preview URLs | developers.cloudflare.com/workers/ci-cd/builds/ ; developers.cloudflare.com/workers/ci-cd/builds/configuration/ | 2026-10-15 / 2026-09-22 | high |
| Previews (branch-oriented): workers.dev-form Preview URL carries `X-Robots-Tag: noindex`; custom-domain Preview URLs protected via Cloudflare Access instead | developers.cloudflare.com/workers/previews/ | 2026-09-24 | high |
| Build image Ubuntu 24.04 x86_64; Node 24.21.0 default and 22.23.2 preinstalled; Zola NOT preinstalled; curl/wget/unzip/zstd present; no Zola version-override hook; image update policy | developers.cloudflare.com/workers/ci-cd/builds/build-image/ | 2026-10-24 | high |
| Builds limits: free plan 3,000 min/mo, 1 concurrent build, 20-minute timeout — **oldest page in this log; re-verify on touch** | developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/ | 2026-05-29 | high |
| Wrangler configuration reference: mandatory `name` + `compatibility_date`; asset fields incl. `directory`, `not_found_handling`, `html_handling`, `.assetsignore`; compatibility_date set to authoring date | developers.cloudflare.com/workers/wrangler/configuration/ | 2026-10-20 | high |
| wrangler latest stable 4.152.0 | registry.npmjs.org/wrangler/latest | fetched 2026-10-26 | high |
| Custom domains: dashboard flow (Settings → Domains & Routes → Add → Custom domain); automatic DNS-record creation on owned zones; caution — no attach on a hostname with a conflicting CNAME or a zone the account does not own; apex supported; exact-hostname matching (apex does not cover `www`); Advanced Certificate per hostname (NOT Universal SSL); certificate NOT auto-deleted on removal | developers.cloudflare.com/workers/configuration/routing/custom-domains/ | 2026-09-29 | high |
| workers.dev enabled by default; disable paths — Settings toggle or `"workers_dev": false` | developers.cloudflare.com/workers/configuration/routing/workers-dev/ | 2026-09-22 | high |
| Static-assets limits: 20,000 files/version (free), 25 MiB/file; requests to assets free and unlimited; no published total-size or bandwidth cap | developers.cloudflare.com/workers/platform/limits/ ; developers.cloudflare.com/workers/static-assets/billing-and-limitations/ | 2026-10-12 / fetched 2026-10-26 | high |
| Instant rollback; bounded to 100 most recently published versions; `wrangler versions upload` publishes a not-auto-promoted version | developers.cloudflare.com/workers/configuration/versions-and-deployments/rollbacks/ ; developers.cloudflare.com/workers/configuration/versions-and-deployments/ | 2026-07-15 / 2026-09-22 | high |
| Zola latest stable v0.23.6, published 2026-09-12; x86_64 glibc asset `zola-v0.23.6-x86_64-unknown-linux-gnu.tar.gz` | api.github.com/repos/getzola/zola/releases/latest | fetched 2026-10-26 | high |
| Universal SSL context (apex + first-level subdomains only) supporting the Advanced-Certificate comparison | developers.cloudflare.com/ssl/edge-certificates/universal-ssl/ | 2026-08-14 | high |
| GitHub Actions alternative: `cloudflare/wrangler-action@v4` with a scoped API token | developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/ | 2026-10-18 | high |
| No official Zola framework guide on Workers (index fetched; `/workers/framework-guides/zola/` 404) | developers.cloudflare.com/workers/framework-guides/ | fetched 2026-10-26 | high |
| Wiki enabled on the repository (`has_wiki: true`, public repo); the wiki remote reachable | api.github.com/repos/Brothertown-Language/brothertown-language-com (gh api) ; git ls-remote of `Brothertown-Language/brothertown-language-com.wiki.git` | fetched 2026-10-26 | high |
| A public repository's wiki is publicly readable; only repo-write-access people edit it by default; wikis soft-limit 5,000 files | docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis | fetched 2026-10-26 | high |

## Documented gaps carried by the runbook (not papered over)

1. DNS-record auto-cleanup on custom-domain detach / Worker delete: undocumented
   → teardown step T3 verifies record state on detach and deletes leftovers
   manually ([[Cloudflare Workers Setup Rollback Teardown]]).
2. No published issuance-time SLA for Advanced Certificates → HTTPS verification
   is empirical with a retry decision point
   ([[Cloudflare Workers Setup Domain HTTPS]], step 3.3).
3. No published total asset-size cap or bandwidth cap on the current limits pages.
4. The Workers Builds limits page (2026-05-29) is the oldest fetched page in
   this set — flag noted above; re-verify on touch.

## Operational decisions of record (dashboard-affecting choices)

| Choice | Recorded decision | Deciding evidence |
|--------|-------------------|-------------------|
| Platform | Workers / Static Assets | "Start new projects with Workers" (2026-08-25); voluntary migration; no deadline |
| Production branch | `main` | repo trunk; Workers Builds deploys the production branch (2026-09-22) |
| Build command | `./build.sh` (pinned-Zola download) | Zola absent from image, no override hook, arbitrary commands supported, curl/unzip preinstalled (2026-10-24) |
| Deploy command | default `npx wrangler deploy` | Workers Builds configuration docs (2026-09-22) |
| workers.dev | disable via `"workers_dev": false` (config-tracked) | both disable paths documented (2026-09-22); config path survives rebuilds |
| www policy | apex is canonical; `www` covered only by the redirect pattern if that choice changes | exact-hostname matching (2026-09-29) |
| Promotion policy | normal deploys on `main`; `wrangler versions upload` only for deliberate staging | versions docs (2026-09-22) |

*Co-authored with AI: OpenCode (ollama-cloud/glm-5.3-flash)*