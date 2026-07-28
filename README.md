# clearpathtexas.org — apex site

Static "under construction" splash for **clearpathtexas.org**, served via GitHub Pages.

Sibling to [`clearpathtx-expunction-day`](https://github.com/januaryadvisors/clearpathtx-expunction-day),
which serves `clinic.clearpathtexas.org`. They are separate repos because GitHub Pages
allows only one custom domain per repo.

## Files

- `index.html` — the whole page
- `style.css` — brand tokens + layout (shares the hero/footer treatment with the clinic site)
- `assets/` — logo, favicons, partner logos
- `CNAME` — custom domain (`clearpathtexas.org`)
- `.nojekyll` — serve files as-is, no Jekyll processing
- `.github/workflows/pages.yml` — deploy on push to `main`

## Local preview

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## DNS (Namecheap — Advanced DNS)

Apex `@` → four A records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`,
`185.199.111.153`. `www` → CNAME `januaryadvisors.github.io.`. Leave the `clinic`
CNAME alone — it belongs to the other repo.

After DNS resolves, set the custom domain under Settings → Pages and enable
**Enforce HTTPS**.

## Notes

- The CLE training video lives on the clinic site only
  (`clinic.clearpathtexas.org`), not here. This page is a holding splash.
- The original SharePoint/Stream embed could not be used anywhere: Microsoft sends
  `frame-ancestors` limited to Microsoft properties, so it cannot be framed on a
  clearpathtexas.org domain. The video was re-hosted on YouTube (unlisted).
