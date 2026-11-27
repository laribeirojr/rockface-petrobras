# RockFace Suite — Petrobras edition website and user guide

**RockFace 1.0 — a LIBRA solution (University of Brasília).** This is the public site of the **Petrobras edition** of
RockFace Suite: the same content as the main site (<https://laribeirojr.github.io/rockface/>), in the Petrobras visual
identity (white, with green and yellow details). It is published with GitHub Pages at
<https://laribeirojr.github.io/rockface-petrobras/>, in English (root), Portuguese (`pt-br/`) and Spanish (`es/`).

Every page names RockFace as a LIBRA solution: the LIBRA mark in the header, the "RockFace 1.0 — a LIBRA solution"
section below the hero, the footer marks and copyright line, the Open Graph image, and the cover and running head of
the PDF guides. The guide and the PDFs show the current version (1.3.1). From 1.3.1 the site, the guide PDFs and the seven
detailed manuals use the green and yellow logos of the Petrobras edition (`brand/petrobras/` of the RockFace source),
and the manuals are built there with `tools/build_manuals.py --brand petrobras`.

| Folder | What it holds |
|---|---|
| `site/` | The home page template (`index.html`), the partials, styles, script, fonts, logos and the PDF guides (`downloads/`) |
| `site/assets/brand/` | The Petrobras and LIBRA marks used in the header, footer, LIBRA section and PDF covers |
| `content/strings.toml` | The words of the home page, header, footer and guide pages in the three languages |
| `content/guide/` | The user guide: one Markdown page per function in `en/`, `pt/`, `es/`, and `contents.json` (parts and order) |
| `site/assets/guide/` | The screenshots of each guide page, per language, taken from the real program in the Petrobras identity |
| `scripts/build_site.py` | Builds `_site/` and checks it (links, images and their sizes, no third-party resources, size budget, the same pages in every language) |
| `scripts/build_manual.py` | Builds the PDF guides in the Petrobras identity, with the LIBRA cover (pandoc + XeLaTeX) |

The guide pages and `contents.json` come from the RockFace source at each version (`tools/export_site.py` there, which
also refuses any page with a confidential name). The screenshots are taken there with
`ROCKFACE_BRAND=petrobras python tools/guide_shots.py`. Every example uses ILLUSTRATIVE data.

    python -m pip install -r requirements.txt
    python scripts/build_manual.py      # the three PDFs (needs pandoc, XeLaTeX, TeX Gyre Heros, DejaVu, fontTools)
    python scripts/build_site.py        # build and check; --serve shows it on http://localhost:8000/

GitHub Pages must be enabled once in the repository settings with "Source: GitHub Actions"; the workflow
`.github/workflows/pages.yml` then builds and publishes the site at every push to `main`.

The testers' feedback form is set in `site.toml` (`feedback_url`); while it is empty the site says that the form is
being prepared.

Petrobras and LIBRA marks belong to their owners and are used here with the project owner's authorisation. Design
adapted from [MDraft](https://bgeneto.github.io/MDraft/) (MIT, `LICENSE-MDraft.txt`), through the RockFace Suite
site. Fonts under the SIL Open Font License (`site/assets/fonts/`).
