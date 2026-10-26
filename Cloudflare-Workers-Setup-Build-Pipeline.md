# Cloudflare Workers Setup — Build Pipeline

Set up once, after the overview prerequisites
([[Cloudflare Workers Setup Overview]]). Source:
[Workers Builds configuration](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/)
and [build image](https://developers.cloudflare.com/workers/ci-cd/builds/build-image/),
plus the [wrangler configuration reference](https://developers.cloudflare.com/workers/wrangler/configuration/).

## Steps

1. **[developer]** Cloudflare dashboard → **Workers & Pages** → the Worker
   application → **Settings > Build** → **Connect** the Git repo
   `Brothertown-Language/brothertown-language-com`.
2. **[developer]** Production branch: `main`.
3. **[developer]** Build command: `./build.sh` — the tracked script downloads
   the pinned Zola (`ZOLA_VERSION`) from GitHub releases and builds into
   `public/`. The build image does not preinstall Zola, offers **no Zola
   version-override hook** (its version-override variables and version-file
   hooks cover only its preinstalled toolchain), and has curl/unzip
   preinstalled — the download-and-build script is the current-docs-supported
   way to control the Zola version, not a sibling-era carryover.
   (Node on the image: 24.21.0 default at 2026-10-26.)
4. **[developer]** Deploy command: default `npx wrangler deploy`. Save.
5. **[developer]** Preview behavior: builds from non-production branches
   produce preview deployments; their URLs are posted as PR comments and
   carry a `X-Robots-Tag: noindex` response header (search engines skip
   them). Custom-domain preview URLs are protected instead via Cloudflare
   Access — out of scope here.
6. **[developer]** Confirm `wrangler.jsonc` (tracked in the repo, from issue
   #1) is the assets-only shape:

   ```jsonc
   {
     "name": "brothertown-language-com",
     "compatibility_date": "2026-10-26",
     "assets": { "directory": "./public", "not_found_handling": "404-page" }
   }
   ```

7. **[agent]** Verify locally: run `./build.sh`, check `public/` builds and
   `public/404.html` exists.

## Version currency

Keep `ZOLA_VERSION` and `compatibility_date` current: re-check the latest
values (npm `dist-tags` for wrangler; the GitHub releases API for Zola; the
build-image docs for Node) at each runbook touch, and update through a normal
PR. At authoring: Zola 0.23.6 (2026-09-12), wrangler 4.152.0
(fetched 2026-10-26).

Next: [[Cloudflare Workers Setup Domain HTTPS]] ·
undo: [[Cloudflare Workers Setup Rollback Teardown]] ·
sources: [[Cloudflare Runbook Facts Log]].

*Co-authored with AI: OpenCode (ollama-cloud/glm-5.3-flash)*