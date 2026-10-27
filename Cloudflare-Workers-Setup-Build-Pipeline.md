# Cloudflare Workers Setup — Build Pipeline

Set up once, after the overview prerequisites
([[Cloudflare Workers Setup Overview]] — including step zero's account
selection). Sources:
[Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) (2026-10-15),
[Git integration](https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/)
(2026-10-01), [Build image](https://developers.cloudflare.com/workers/ci-cd/builds/build-image/)
(2026-10-26), [wrangler configuration](https://developers.cloudflare.com/workers/wrangler/configuration/)
(2026-10-20).

All steps are clicks on the correct account (overview step zero). No
terminal is involved: the build command below is executed by Cloudflare's
build system, not by you.

## Create the project from the repository

1. **[developer]** In the dashboard (correct account selected), open the
   Workers/applications area. The docs name it **Workers & Pages** — that
   exact option is not in this dashboard's sidebar (observed 2026-10-26);
   open the section your dashboard shows for Workers/applications from the
   account home, and record its label (maintenance rule).
2. **[developer]** Select **Create application** (the docs' current label;
   same maintenance rule applies).
3. **[developer]** Select **GitHub**, and if prompted authenticate with your
   Git provider. The app is named **Cloudflare Workers & Pages** (shared
   between Workers and Pages projects); first-time setup installs and
   authorizes it — verify later at the GitHub Applications page
   (github.com/settings/installations).
4. **[developer]** Select the repository
   `Brothertown-Language/brothertown-language-com` to import (the search bar
   narrows the list).
5. **[developer]** Configure the project:
   - **Production branch**: `main`.
   - **Build command**: `./build.sh` — the tracked script downloads the
     pinned Zola (`ZOLA_VERSION`) from GitHub releases and builds into
     `public/`. The build system's image does not preinstall Zola and offers
     no Zola version-override hook, so the pin + download script is the
     supported way to control the version. (Node on the image: 24.22.1
     default / 22.23.4 preinstalled, per the build-image page's 2026-10-26
     state.)
   - **Deploy command**: the default, `npx wrangler deploy` (executed by
     Cloudflare's build system — not by you).
6. **[developer]** Select **Save and Deploy**. The first build kicks off;
   the project previews at its provided
   `brothertown-language-com.<account>.workers.dev` subdomain.

**Caution** (per the Builds docs, 2026-10-15): the Worker name in the
Cloudflare dashboard must match the `name` in the Wrangler configuration
file in the specified root directory — `wrangler.jsonc`'s `"name"` — or the
build fails. (When a repo has no Wrangler config, Cloudflare runs autoconfig
and opens a PR to add one; this repo carries its config from issue #1
beforehand.)

## Preview build configuration (step 7 — required; the production setting does not propagate)

7. **[developer]** Set the **preview** trigger's build command. The
   production-branch build configuration (step 5) does **not** carry over to
   the auto-created preview configuration: observed 2026-10-27 (PR #19 build
   runs `43b811c1` / `65e0043e` — build logs read via the ops surface), the
   preview trigger carried an **empty build command** and deploy command
   `npx wrangler preview`, so no Zola ran, `public/` was never built, and
   the deploy failed
   (`ERROR: The directory specified by the "assets.directory" field in
   your configuration file does not exist: /opt/buildhome/repo/public`).
   Fix: under the project's **Settings → Builds** (per the Builds
   configuration docs' manage path — **Git Repository → Manage**; same
   label-drift discovery rule as step 1), set for the preview configuration:
   - **Build command**: `./build.sh` — same reasons as step 5.
   - **Deploy command**: `npx wrangler preview` (required for PR previews —
     the production `npx wrangler deploy` promotes to Active Deployment and
     is not the preview command; wrangler 4.153.0 additionally requires a
     `previews` block in `wrangler.jsonc`, which the repo carries).
   After a successful preview build, the preview URL is a workers.dev
   version URL of the form
   `https://<version-prefix>-brothertown-language-com.muksihs.workers.dev`
   (account subdomain observed 2026-10-27). A failed preview build mints
   nothing — no preview URL exists on the dashboard run row until a preview
   build succeeds.

8. **[developer]** Set the preview trigger's **`SITE_BASE_URL` environment
   variable to `relative`** (one-time value, stable across all branches and
   future branches — no per-branch values; branch hostnames vary, so a
   per-branch absolute URL is not a stable mechanism). `build.sh` then builds
   domain-neutral (`zola build --base-url /` — accepted by the pinned Zola
   0.23.6 and root-relativizing every template-generated URL: assets, nav,
   facets, cards, canonical), so any preview hostname serves the branch
   correctly with zero production-absolute links. Without it, `base_url`
   bakes absolute production URLs into everything template-generated —
   stylesheets, scripts, nav, facet/byline/card links, canonical, feeds —
   and the preview loads the production site's stylesheet (PR CSS rules
   absent, floated image unstyled full-width, every link navigating off the
   preview; content not yet merged 404s — observed on the PR #19/#20
   previews, 2026-10-27). Preview trade to note in review: with `relative`
   that build's generated feeds/sitemap emit root-relative URLs;
   production builds run with the variable unset (or absolute) and stay
   base_url-of-record correct. Lever record: `docs/cloudflare-facts.md`
   F-16; site-relative SOP: `docs/sop-site-setup.md` Content rules.

9. **[agent]** Confirm `wrangler.jsonc` (tracked in the repo, from issue #1)
   is the assets-only shape:

   ```jsonc
   {
     "name": "brothertown-language-com",
     "compatibility_date": "2026-10-26",
     "previews": {},
     "assets": { "directory": "./public", "not_found_handling": "404-page" }
   }
   ```

   The empty `previews: {}` block is required for `npx wrangler preview`
   (wrangler 4.153.0: `ERROR: Your Wrangler configuration is missing a
   previews block…`; top-level settings stay put). The `"name"` here is
   also what the build-match caution above checks against.

## Connect an existing project to the repository (alternate entry — project already exists)

Per the Builds docs (2026-10-15) — same page, second flow:

1. **[developer]** Open the existing Worker/project.
2. **[developer]** Select **Settings** and then **Builds**.
3. **[developer]** Select **Connect** and follow the prompts to connect the
   repository and configure the build settings above (same fields: production
   branch, build command, deploy command). Manage the connection later
   under **Settings > Builds** > **Git Repository** > **Manage**.
4. **[developer]** Push a commit to the repository (your normal git flow) to
   trigger a build and deploy.

## What the branches build

Production-branch (`main`) builds create a new version under **Version
History**; with the default deploy command, that version is promoted to the
Active Deployment immediately. Non-production-branch builds create or update
a **Preview** — the Preview URL appears in the **Previews** section of the
project; on GitHub, the build status and the Preview URL post automatically
as pull-request comments (docs, 2026-10-15; **not yet observed on this
project** — PR #19's preview builds failed before any version upload, and
the GitHub App posted no comments; re-verify against the first successful
preview build). Successful preview deployments mint workers.dev version
URLs (`https://<version-prefix>-brothertown-language-com.muksihs.workers.dev`,
observed form 2026-10-27; failed builds mint none). workers.dev-form
preview URLs carry a `X-Robots-Tag: noindex` response header. Build status
and logs: the **Deployments** tab → **View build history**.

## Version currency

Keep `ZOLA_VERSION` and `compatibility_date` current: re-check the latest
values (npm `dist-tags` for wrangler; the GitHub releases API for Zola; the
build-image docs for Node) at each runbook touch, and update through a normal
PR. At authoring: Zola 0.23.6 (2026-09-12), wrangler 4.153.0
(checked 2026-10-26).

Next: [[Cloudflare Workers Setup Domain HTTPS]] ·
undo: [[Cloudflare Workers Setup Rollback Teardown]] ·
sources: [[Cloudflare Runbook Facts Log]].

*Co-authored with AI: OpenCode (ollama-cloud/glm-5.3-flash)*