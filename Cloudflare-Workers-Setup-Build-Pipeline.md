# Cloudflare Workers Setup — Build Pipeline

Set up once, after the overview prerequisites
([[Cloudflare Workers Setup Overview]]). Sources:
[Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) (2026-10-15),
[Git integration](https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/)
(2026-10-01),
[Build image](https://developers.cloudflare.com/workers/ci-cd/builds/build-image/)
(2026-10-24), plus
[wrangler configuration](https://developers.cloudflare.com/workers/wrangler/configuration/)
(2026-10-20) and the [static-assets get-started](https://developers.cloudflare.com/workers/static-assets/get-started/)
(2026-08-25).

## Create the Worker from the repository (cold start)

1. **[developer]** Open the Workers & Pages area — direct link:
   [dash.cloudflare.com/?to=/:account/workers-and-pages](https://dash.cloudflare.com/?to=/:account/workers-and-pages)
   (the docs' own deep link; the sidebar label may differ — see the overview's
   navigation note).
2. **[developer]** Select **Create application**.
3. **[developer]** Select **GitHub**.
4. **[developer]** If prompted, authenticate with your Git provider. The app
   is named **Cloudflare Workers & Pages** (shared between Workers and Pages
   projects); first-time setup installs and authorizes it — you can verify
   the installation later at the GitHub Applications page
   (github.com/settings/installations).
5. **[developer]** Select the repository `Brothertown-Language/brothertown-language-com`
   to import (the search bar narrows the list).
6. **[developer]** Configure the project:
   - **Production branch**: `main`.
   - **Build command**: `./build.sh` — the tracked script downloads the
     pinned Zola (`ZOLA_VERSION`) from GitHub releases and builds into
     `public/`. The build image does not preinstall Zola and offers **no Zola
     version-override hook** (its version-override variables and version
     files cover only its preinstalled toolchain), with curl/wget/unzip/zstd
     preinstalled — so the download-and-build script is the
     current-docs-supported way to control the Zola version, not a
     sibling-era carryover. (Node on the image: 24.21.0 default / 22.23.2
     preinstalled, at the build-image page's 2026-10-24 state.)
   - **Deploy command**: default `npx wrangler deploy`.
7. **[developer]** Select **Save and Deploy**. A first build kicks off;
   preview at the provided `<name>.workers.dev` subdomain.

**Caution** (per the current Builds docs, 2026-10-15): the Worker name in the
Cloudflare dashboard must match the `name` in the Wrangler configuration file
in the specified root directory — `wrangler.jsonc`'s `"name"` — or the build
fails. (When a repo has no Wrangler config, Cloudflare runs autoconfig and
opens a PR to add one; this repo carries its config from issue #1
beforehand, so configure exactly as above.)

## Connect an existing Worker (alternate entry — Worker already exists)

1. **[developer]** On the **Workers & Pages** page, select the Worker.
2. **[developer]** Select **Settings** and then **Builds**.
3. **[developer]** Select **Connect** and follow the prompts to connect the
   repository and configure the build settings above.
4. **[developer]** Push a commit to the repository to trigger a build and
   deploy.
   (To manage this connection later: **Settings > Builds** >
   **Git Repository** > **Manage**.)

## The deployment unit (wrangler.jsonc)

5. **[developer]** Confirm `wrangler.jsonc` (tracked in the repo, from issue
   #1) is the assets-only shape:

   ```jsonc
   {
     "name": "brothertown-language-com",
     "compatibility_date": "2026-10-26",
     "assets": { "directory": "./public", "not_found_handling": "404-page" }
   }
   ```

   Assets-only requires no Worker script and no binding.

6. **[agent]** Verify locally: run `./build.sh`, check `public/` builds and
   `public/404.html` exists.

## What the branches build

Production-branch (`main`) builds create a new version under **Version
History**; with the default deploy command, that version is promoted to the
Active Deployment immediately. Non-production-branch builds create or update
a **Preview** — the Preview URL lives in the **Previews** section of the
Worker (Previews are branch-oriented, distinct from Version URLs); on GitHub,
the build status and the Preview URL post automatically as pull-request
comments, and workers.dev-form preview URLs carry a `X-Robots-Tag: noindex`
response header. Build status and logs: the **Deployments** tab → **View
build history**.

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