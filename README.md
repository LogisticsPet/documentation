## Description

Documentation for the Logistics system, written in Markdown and built with MkDocs. `.github/workflows/docs.yml` publishes it to GitHub Pages at [docs.logisticsonline.nl](https://docs.logisticsonline.nl/).

Navigation lives in `mkdocs.yml`. READMEs from other repositories are pulled in at build time.

## Run locally

With [uv](https://docs.astral.sh/uv/), which also downloads Python 3.12 if it's missing:

```bash
uv run --no-project --python 3.12 --with-requirements requirements.txt mkdocs serve --livereload
```

Without uv, create a virtual environment once:

```bash
python3 -m venv .venv
```

```bash
.venv/bin/pip install -r requirements.txt
```

Then start the server:

```bash
.venv/bin/mkdocs serve --livereload
```

Open `http://127.0.0.1:8000`. The page reloads when you edit `docs/` or `mkdocs.yml`; press `Ctrl+C` to stop.

Before pushing, run the same check as CI, with either `.venv/bin/mkdocs build --strict` or:

```bash
uv run --no-project --python 3.12 --with-requirements requirements.txt mkdocs build --strict
```

The build downloads READMEs from other repositories, so it needs internet access.
