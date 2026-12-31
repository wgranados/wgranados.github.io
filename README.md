# wgranados.github.io (Jekyll + Astro)

This repo contains:

- **Jekyll** — the main site and blog.
- **Astro + React** (`arcade/`) — a statically generated game/experiment section served under `/arcade/`.
- **[Pagefind](https://pagefind.app/)** — static, client-side search for **blog pages only** (`/blog/…` HTML). The search bundle is generated into `_site/pagefind/` at build time; the live UI is the Pagefind **Component UI** (modal) loaded only on blog listing pages. See [AGENTS.md](./AGENTS.md) for indexing details.

## Local development (Docker)

Build and start both the Jekyll site and the Astro arcade section:

```bash
docker compose up --build
```

That starts **Jekyll**, **Astro arcade**, and **`pagefind-watch`** (Node). After the first Jekyll output appears, the watcher runs `npm run pagefind`, then watches **`_site/blog/**/*.html`** (debounced) and re-indexes when blog HTML changes. The first index may take a few seconds; in logs, wait for Pagefind to finish, then confirm **`pagefind-watch` is watching** `_site/blog/**/*.html`.

To **skip** the Pagefind container (e.g. you only care about arcade): `docker compose up site arcade`.

On the first run the containers will install dependencies into cached volumes, so subsequent starts are faster.

Then open:

- `http://localhost:4000` — Jekyll main site
- `http://localhost:4321/arcade/` — Astro game section

Both services hot-reload when you edit files.

Stop:

```bash
docker compose down
```

For Pagefind behavior, indexing commands, and project-specific build guidance, see [AGENTS.md](./AGENTS.md).

## Deployment (GitHub Actions)

Pushes to `master` automatically build and deploy the site via `.github/workflows/pages.yml`. The workflow publishes the Jekyll site and the Astro arcade section.

### Required one-time repo settings

In the repository **Settings > Pages** section:

1. Set **Source** to **GitHub Actions**.
2. If you use a custom domain, confirm it is listed under **Custom domain**
   and that the `CNAME` file at the repo root contains the correct value.

### Manual deploy

You can also trigger a deploy without pushing code by going to
**Actions > Deploy to GitHub Pages > Run workflow** in the GitHub UI.

## Contact form (`/contact/`)

Messages are submitted through [Formspree](https://formspree.io/) (no server code on GitHub Pages). Create a form, verify your email, then set `contact_form.formspree_id` in `_config.yml` to the id from your form URL (`https://formspree.io/f/<id>`). Until it is set, the contact page shows setup instructions instead of the form. Submissions redirect to `/contact/thanks/`.

## Troubleshooting

For local build, search-index, and container troubleshooting, see [AGENTS.md](./AGENTS.md).

## Credits

Blog and visual theme styling in this site are derived in part from [Tale](https://github.com/chesterhow/tale) by [Chester How](https://github.com/chesterhow), licensed under the MIT License.

See `LICENSE-TALE` for the upstream Tale license text covering the imported theme files and derivatives in this repo.
