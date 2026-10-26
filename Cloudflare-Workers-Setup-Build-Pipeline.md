# Cloudflare Workers Setup — Build Pipeline

Set up once, after the overview prerequisites
([[Cloudflare Workers Setup Overview]]). Sources:
[Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) (2026-10-15),
[GitHub integration](https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/github-integration/)
(2026-10-15), [build image](https://developers.cloudflare.com/workers/ci-cd/builds/build-image/)
(2026-10-24), [wrangler configuration](https://developers.cloudflare.com/workers/wrangler/configuration/)
(2026-10-20), [External CI/CD](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/)
(2026-10-18), [static-assets get-started](https://developers.cloudflare.com/workers/static-assets/get-started/)
(2026-08-25).

This dashboard's sidebar has no "Workers & Pages" option and the docs'
`workers-and-pages` deep-link route does not work on it (both observed
2026-10-26). So the primary route below is the **Wrangler CLI** — commands
only, no dashboard navigation. One dashboard-adjacent step exists (the API
token), on the stable user-profile surface.

## A. Deploy via the Wrangler CLI (primary route)

1. **[developer]** Create a scoped API token: Cloudflare dashboard →
   (user icon) → **My Profile** → **API Tokens** → **Create Token** → use the
   **"Edit Cloudflare Workers"** template, scope it to this account and the
   `brothertown-language.com` zone (per the External CI/CD docs,
   2026-10-18). Keep the token secret — it never enters the repository.
2. **[agent / developer]** Build locally: run `./build.sh` in the repo — it
   downloads the pinned Zola (`ZOLA_VERSION` = 0.23.6, published 2026-09-12;
   asset `zola-v0.23.6-x86_64-unknown-linux-gnu.tar.gz`) and builds into
   `public/`. The Workers Builds image preinstalls no Zola and offers no Zola
   version-override hook, which is why the tracked pin + download script is
   the current-docs-supported way to control the version — locally or in any
   CI (build-image docs, 2026-10-24).
3. **[developer]** Deploy from the repo root:

   ```sh
   CLOUDFLARE_API_TOKEN=<token> CLOUDFLARE_ACCOUNT_ID=<account-id> npx wrangler deploy
   ```

   (wrangler 4.152.0 at authoring, 2026-10-26; `npx` fetches it.) This
   provisions the assets-only Worker from `wrangler.jsonc` and uploads
   `public/` as the static assets. Assets-only requires no Worker script and
   no binding. The resulting Worker serves at
   `brothertown-language-com.<account>.workers.dev`.
4. **[agent]** Verify: `npx wrangler deploy` output lists the uploaded assets
   and the `workers.dev` URL; `curl -sI https://brothertown-language-com.<account>.workers.dev`
   returns HTTP 200.
5. **[developer]** Optional but recommended — automatic deploys on push via
   GitHub Actions (fully label-independent CI, per the External CI/CD docs):
   a repo workflow running `cloudflare/wrangler-action@v4` on push to `main`
   with repository secrets `CLOUDFLARE_API_TOKEN` +
   `CLOUDFLARE_ACCOUNT_ID`. Alternative: the Cloudflare-side Workers Builds
   git connection (below).

## B. Connect the repository for automatic builds (alternate route, Cloudflare-side builds)

Documented per the Builds docs (2026-10-15); **the sidebar labels and the
docs' `workers-and-pages` deep-link route are dead on this account's
dashboard rollout (observed 2026-10-26)** — use whichever screen label your
account's dashboard shows, or prefer route A's Actions workflow.

1. **[developer]** Open the Workers application area in the dashboard →
   **Create application** → **GitHub** → (authenticate) → select the
   repository `Brothertown-Language/brothertown-language-com` → configure
   (production branch `main`; build command `./build.sh`; deploy command
   default `npx wrangler deploy`) → **Save and Deploy**.
2. **[developer]** For an existing Worker: select it → **Settings** →
   **Builds** → **Connect**; push a commit to trigger a build + deploy.
   Manage the connection later under **Settings > Builds** > **Git
   Repository** > **Manage**.
3. **[developer]** Caution: the Worker name in the Cloudflare dashboard must
   match the `name` in the Wrangler configuration file
   (`wrangler.jsonc`'s `"name"`) — or the build fails. (A repo without a
   Wrangler config triggers autoconfig and a PR; this repo carries its config
   from issue #1 beforehand.)

## The deployment unit (wrangler.jsonc)

[developer] Confirm `wrangler.jsonc` (tracked in the repo, from issue #1) is
the assets-only shape:

```jsonc
{
  "name": "brothertown-language-com",
  "compatibility_date": "2026-10-26",
  "assets": { "directory": "./public", "not_found_handling": "404-page" }
}
```

## What the branches build (git-connected setups)

Production-branch (`main`) builds create a new version under **Version
History**; with the default deploy command, that version is promoted to the
Active Deployment immediately. Non-production-branch builds create or update
a **Preview** — the Preview URL lives in the **Previews** section of the
Worker; on GitHub, the build status and the Preview URL post automatically
as pull-request comments, and workers.dev-form preview URLs carry a
`X-Robots-Tag: noindex` response header. Build status and logs: the
**Deployments** tab → **View build history**.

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