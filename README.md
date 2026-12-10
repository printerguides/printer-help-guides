# Printer Help Guides

Free, independent printer troubleshooting guides, built with MkDocs (Material theme) and hosted on Read the Docs.

## Preview on your computer

```bash
pip install -r requirements.txt
mkdocs serve
```

Then open http://127.0.0.1:8000

## Publish on Read the Docs

1. Create a new **public** repository on GitHub and upload all of these files (including `.readthedocs.yaml`).
2. Sign in at https://readthedocs.org with your GitHub account.
3. Click **Add project** → choose your repository → **Continue**.
4. Pick a project name. It becomes your address, e.g. `https://printer-help-guides.readthedocs.io`.
5. Wait for the first build to finish, then open **View docs**.
6. Put your real address into `site_url` in `mkdocs.yml`.

Every time you push a change to GitHub, Read the Docs rebuilds the site automatically.

## Add a new guide

1. Create a Markdown file in the right folder, e.g. `docs/paper/envelopes.md`.
2. Add it to `nav:` in `mkdocs.yml` and to that folder's `index.md`.
3. Run `mkdocs build --strict` to check for broken links.

## Content rules

- Keep the site clearly independent. Don't present it as any manufacturer's official support.
- No phone numbers, remote access offers or paid "activation".
- Link to official manufacturer sites for drivers and support.
