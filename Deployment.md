# Deployment

## GitHub Pages workflow

[.github/workflows/static.yml](https://github.com/dawidolko/CuriositiesMagazine-Project-HTML-CSS/blob/main/.github/workflows/static.yml) deploys the site to GitHub Pages.

| Item | Value |
| --- | --- |
| Triggers | `push` to `main`, and `workflow_dispatch` (manual run) |
| Build | None |
| Upload | The whole repository (`path: '.'`) via `actions/upload-pages-artifact@v3` |
| Publish | `actions/deploy-pages@v4` to the `github-pages` environment |
| Concurrency | Group `pages`, in-progress runs are not cancelled |

Because the whole repository is uploaded, `kss/`, `docs/` and the README files are reachable on the live site too.

## Domain

[CNAME](https://github.com/dawidolko/CuriositiesMagazine-Project-HTML-CSS/blob/main/CNAME) sets `projekt1.dawidolko.pl`. `robots.txt` and `sitemap.xml` use the same domain.

## .htaccess

[.htaccess](https://github.com/dawidolko/CuriositiesMagazine-Project-HTML-CSS/blob/main/.htaccess) holds gzip, cache and security header rules for Apache. GitHub Pages does not read it.

## Environment variables and secrets

None. The workflow uses only the built-in `GITHUB_TOKEN` permissions (`contents: read`, `pages: write`, `id-token: write`).
