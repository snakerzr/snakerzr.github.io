# snakerzr.github.io

Portfolio site for [snakerzr.github.io](https://snakerzr.github.io), built with [Zensical](https://zensical.org/).

## Local preview

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
zensical serve
```

Open http://127.0.0.1:8000. On macOS or Linux, activate the virtual environment with `source .venv/bin/activate`.

## Publish

Pushes to `main` are built and deployed by [`.github/workflows/docs.yml`](.github/workflows/docs.yml).

In the repository **Settings → Pages**, set **Build and deployment → Source** to **GitHub Actions**. After the workflow finishes, the site is available at https://snakerzr.github.io.
