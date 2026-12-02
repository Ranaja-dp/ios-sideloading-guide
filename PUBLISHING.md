# Publishing and maintenance

This repository contains the source for the iOS Sideloading Guide documentation site.

## Local preview

Requires Python 3.11 or newer.

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# macOS / Linux
source .venv/bin/activate
python -m pip install -r requirements.txt
mkdocs serve
```

## Strict build

```bash
mkdocs build --strict
```

The GitHub Actions workflow in `.github/workflows/docs.yml` runs the strict build on pushes and pull requests to `main`, and can be run manually.

## GitHub Pages

The repository currently includes a documentation build workflow, not an automatic Pages deployment. To publish the site, configure GitHub Pages deployment through GitHub Actions, grant the workflow the minimum required Pages permissions, and add a reviewed deployment job. Do not enable a deployment workflow without reviewing its permissions and output.

## Updating facts

When Apple or a tool vendor changes a signing limit, supported operating system, menu label or region, update the relevant page and `docs/sources.md`. Record the date and the primary source in the changelog.

## Release checklist

- [ ] Check all official download links.
- [ ] Re-check Apple's signing limits and regional availability.
- [ ] Verify all navigation and relative links.
- [ ] Run `mkdocs build --strict`.
- [ ] Review the rendered pages in light and dark themes.
- [ ] Update `CHANGELOG.md` and the reviewed date.
