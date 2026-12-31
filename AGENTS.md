# Agent guide

## Repository layout and privacy

- The root is the Jekyll site and blog.
- `arcade/` is a statically generated Astro app served at `/arcade/`.
- Pagefind indexes blog HTML only.
- The root `resume.pdf` is the only resume artifact published by the site. The `resumes` submodule contains private resume sources and is not needed for the site build. Do not inspect, modify, or stage its contents for unrelated tasks.
- Keep `submodules: false` in the Pages workflow checkout. The public-site build must not fetch the private resume repository.

## Build and preview

For a local integrated preview, run `docker compose up --build` from the repository root. Jekyll is served at `http://localhost:4000`; the arcade app is at `http://localhost:4321/arcade/`. The `pagefind-watch` service indexes blog pages after Jekyll has generated them. Stop the services with `docker compose down`.

Useful targeted commands:

```bash
# Jekyll site
docker compose run --rm site bundle exec jekyll build

# Arcade app
(cd arcade && npm ci && npm run build)

# Pagefind, after the site HTML is available
npm ci && npm run pagefind
```

For a production-like Jekyll + arcade merge + Pagefind output, run `./scripts/docker-index-search.sh` from the repository root. The Pages workflow in `.github/workflows/pages.yml` runs these stages in order, verifies `_site/resume.pdf`, then uploads the artifact.

## Arcade pages

Add a game under `arcade/src/pages/<game-slug>/` with an `index.astro` page that imports its React component using `client:load`.

## Pagefind details

- Only built HTML under `_site/blog/` is indexed, via `--glob "blog/**/*.html"`.
- Generated assets are written to `_site/pagefind/`; blog templates load them through `_includes/pagefind-head.html` when `_includes/blog-pagefind-gate.html` enables search for the route.
- `_config.yml` keeps `pagefind/` between Jekyll regenerations. Run Pagefind once after a clean `_site` build.
- The modal is available on blog index, archive, and tags pages. Individual posts do not load the search UI.

## Deployment and troubleshooting

GitHub Pages must use **Settings > Pages > Build and deployment > Source: GitHub Actions**. The custom workflow deploys on pushes to `master` and supports manual runs via `workflow_dispatch`. The older GitHub-generated branch builder tries to fetch submodules and cannot access the private `resumes` repository.

- **Port in use:** change the host-side mapping in `docker-compose.yml`.
- **Gems reinstall each run:** confirm the `bundle_cache` named volume is present.
- **Node modules are stale:** run `docker compose down`, remove the project's `arcade_node_modules` volume, then rebuild the arcade service.
- **File watching fails:** restart Compose and check that the editor is not saving only via atomic renames.
- **`/pagefind/...` returns 404:** run Pagefind after building `_site`; if using `jekyll serve`, keep `keep_files` enabled and regenerate Pagefind after cleaning `_site`.
- **Orphan Compose containers:** use `docker compose down --remove-orphans` after renaming or removing services.
