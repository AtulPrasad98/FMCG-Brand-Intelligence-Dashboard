# Upload Guide — FMCG Brand Intelligence Dashboard

Everything from this project, in the order you should use it. The same files are bundled in
`fmcg-brand-intelligence-bundle.zip`, so you can download once and unzip.

## Upload these to the repository (root of `FMCG-Brand-Intelligence-Dashboard`)

| File | What it is | Action |
| --- | --- | --- |
| `index.html` | The whole dashboard — design, eight sections including the new Brand Health Index, all charts, all data | Replace the existing file |
| `README.md` | Project page: features, sections table, sources note, licence | Replace the existing file |
| `favicon.svg` | Browser tab icon | Add if it is not there yet |
| `LICENSE` | MIT licence text | Add if it is not there yet |

## Optional additions (worth having, not required by the site)

| File | What it is | Where it goes |
| --- | --- | --- |
| `data-pack.md` | Every published FY26 figure behind the dashboard, with 15 linked sources and dates, plus the reason each one matters | Repo root, or a `docs/` folder |
| `repo-health-review.md` | Security and professional-health audit of your five public repositories, ordered by what to fix first | Repo root, or a `docs/` folder |
| `UPLOAD-GUIDE.md` | This file | Repo root, or a `docs/` folder |

If you add `data-pack.md` and `repo-health-review.md`, add one line to the README so a reviewer
finds them, for example:

```markdown
Supporting documents: [Data pack](data-pack.md) · [Repository health review](repo-health-review.md)
```

## Not for the repository

`screenshots/` holds the verification captures used while building — `bhi-desktop.png` and
`bhi-mobile.png` show the new Brand Health Index page at 1440px and 390px. Keep or delete them,
they are not needed by the site.

## After uploading

1. Open the live GitHub Pages URL and check the sidebar shows **Brand Health Index** between
   Market Overview and Consumer Segments.
2. Click it, then click through the four brands in the sidebar — the score, the weights table
   and the contribution bar should all change together.
3. Hard-refresh once (Ctrl/Cmd + Shift + R) if the old version is cached.

No build step, no dependencies, no server. `index.html` opened directly from your computer works
exactly the same as the hosted version.
