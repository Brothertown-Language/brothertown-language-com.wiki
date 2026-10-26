# Cloudflare Workers Setup — Build Pipeline

Self-contained for its phase: connect the repo, define the deployment unit,
the build entry, and version currency. Executor marks on every step. First
cloud-side write is step 1.4 — read the overview page first
([[Cloudflare Workers Setup Overview]]); the undo path for this page's steps
is [[Cloudflare Workers Setup Rollback Teardown]].

## 1. Git connection (Workers Builds)

Grounding: Workers Builds supports connecting a Git repository and builds with
an arbitrary build command
([developers.cloudflare.com/workers/ci-cd/builds/](https://developers.cloudflare.com/workers/ci-cd/builds/)
and
[developers.cloudflare.com/workers/ci-cd/builds/configuration/](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/),
dates on page 2026-10-15 / 2026-09-22).

1.1 **[developer]** Cloudflare dashboard → **Workers & Pages** → the new
Worker application → **Settings > Build** → **Connect** a Git integration to
`Brothertown-Language/brothertown-language-com`.

1.2 **Decision point — production branch.** Condition = this site deploys from
the repository's trunk → branch = set the production branch to `main`
(evidence: `main` is the repo's default and trunk branch, and Workers Builds
deploys the production branch's builds to the application's domains —
[configuration docs](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/),
2026-09-22). The counter-condition (deploy from a release branch) does not
apply: this repository has no release-branch practice.

1.3 **Decision point — build command.** Condition = the build image does not
preinstall Zola and offers no Zola version-override hook
([build-image docs](https://developers.cloudflare.com/workers/ci-cd/builds/build-image/),
2026-10-24) and the site's build needs Zola → branch = set the build command
to `./build.sh`, the tracked script that downloads exactly the pinned Zola
release (per `ZOLA_VERSION`) from GitHub releases and builds into `public/`.
Evidence for pin+download under current docs: the build image preinstalls
curl, wget, unzip, and zstd ([build-image docs](https://developers.cloudflare.com/workers/ci-cd/builds/build-image/),
2026-10-24), arbitrary build commands are supported
([configuration docs](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/),
2026-09-22), and no override mechanism for Zola exists in the image docs.
This grounding is in the current Workers docs — not in the sibling site's
Pages-era precedent (which used a similar shape for its own, superseded
reasons; historical context only). Note: no official Zola framework guide
exists on Workers
([framework-guides index](https://developers.cloudflare.com/workers/framework-guides/);
`/workers/framework-guides/zola/` 404, fetched 2026-10-26).

1.4 **[developer]** Confirm the **deploy command** stays at its default
`npx wrangler deploy`
([configuration docs](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/),
2026-09-22) and save. **This is the first cloud-side write.** Undo: disconnect
the build integration ([[Cloudflare Workers Setup Rollback Teardown]], step T1).

## 2. The deployment unit — assets-only `wrangler.jsonc`

Grounding: the wrangler configuration reference
([developers.cloudflare.com/workers/wrangler/configuration/](https://developers.cloudflare.com/workers/wrangler/configuration/),
2026-10-20) — `name` and `compatibility_date` are the mandatory top-level
fields; assets are configured under `assets.directory`; `not_found_handling`
selects not-found behavior. An assets-only Worker serves static assets with no
Worker script and no bindings
([developers.cloudflare.com/workers/static-assets/](https://developers.cloudflare.com/workers/static-assets/),
2026-10-12).

The tracked `wrangler.jsonc` (delivered by issue #1) carries exactly:

```jsonc
{
  "name": "brothertown-language-com",
  "compatibility_date": "2026-10-26", // set to the authoring date per the configuration reference
  "assets": {
    "directory": "./public",
    "not_found_handling": "404-page"
  }
}
```

No `"main"` (no Worker script), no bindings — the assets-only shape.

Decision point — not-found handling. Condition = a static site where a missing
URL should show the site's own 404 page → branch = `"not_found_handling":
"404-page"` (evidence: the configuration reference documents this value as
serving the 404-page from the assets directory; the alternative,
`"none"`, serves the platform's default response —
[configuration docs](https://developers.cloudflare.com/workers/wrangler/configuration/),
2026-10-20).

**[agent]** Gate A (repo-side, no Cloudflare access needed): reproduce the
build locally — run the build entry (`./build.sh`) with the pinned `ZOLA_VERSION`,
assert `public/` is produced and `public/404.html` exists (the target the
`404-page` mode serves). Also assert `git ls-files` shows `wrangler.jsonc`,
`build.sh`, and `ZOLA_VERSION` tracked.

## 3. Version currency (recorded at authoring 2026-10-26)

| Component | Latest at authoring | Source | Date |
|-----------|--------------------|--------|------|
| Zola | v0.23.6 (published 2026-09-12; asset `zola-v0.23.6-x86_64-unknown-linux-gnu.tar.gz`) | `api.github.com/repos/getzola/zola/releases/latest` | fetched 2026-10-26 |
| wrangler | 4.152.0 | `registry.npmjs.org/wrangler/latest` (`dist-tags.latest`) | fetched 2026-10-26 |
| Workers Builds image | Ubuntu 24.04 x86_64; Node 24.21.0 default; Node 22.23.2 also preinstalled; Zola NOT preinstalled; curl/wget/unzip/zstd present | [build-image docs](https://developers.cloudflare.com/workers/ci-cd/builds/build-image/) | 2026-10-24 |

Build limits in force
([limits-and-pricing docs](https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/),
2026-05-29 — the oldest page in this runbook's citation set; re-verify on
touch): free plan 3,000 build minutes/month, 1 concurrent build, 20-minute
build timeout.

**Refresh procedure (agent-runnable; run at each runbook touch):** re-verify
the latest stable values by checking the same sources — npm `dist-tags` for
wrangler, the GitHub releases API for Zola, the build-image page for the Node
/image facts — then update `ZOLA_VERSION` and `wrangler.jsonc`'s
`compatibility_date` through the normal PR flow. Never update from memory or a
cached page.

Static-asset platform limits relevant to the built output
([developers.cloudflare.com/workers/platform/limits/](https://developers.cloudflare.com/workers/platform/limits/)
2026-10-12; [billing-and-limitations](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/)
fetched 2026-10-26): 20,000 files per version (free plan), 25 MiB per file;
requests to assets are free and unlimited. No total-size or bandwidth cap is
published on those pages (documented gap — see
[[Cloudflare Runbook Facts Log]]).

Decision point — CI runner, if GitHub-based automation is later needed beyond
Workers Builds. Condition = a workflow must deploy outside Workers Builds →
branch = `cloudflare/wrangler-action@v4` with a scoped API token
([developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/),
2026-10-18). The counter-condition (Workers Builds suffices) holds today: the
git integration above is the deployment path, and no second CI path is created
without that need.

---

Next phase: [[Cloudflare Workers Setup Domain HTTPS]].
Undo path: [[Cloudflare Workers Setup Rollback Teardown]].

*Co-authored with AI: OpenCode (ollama-cloud/glm-5.3-flash)*