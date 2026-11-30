# Single-Column arXiv / Tech Report LaTeX Template

Clean single-column OpenFly / IPEC paper template built on `eorobotics.cls` + `colm2024_conference.bst`.

## Key Features
- `\pdfoutput=1` on line 1 (arXiv AutoTeX ready).
- OpenFly Page 1 masthead, clickable link pills (Project Page / GitHub / Hugging Face), full-width teaser slot, and tinted Abstract card.
- `\captionsetup[table]{singlelinecheck=true}` so short single-line table captions center cleanly above narrow tables while multi-line captions remain full-width.
- Smart `\resizebox` wrapper that prevents narrow tables from upscaling in single-column mode.
- Inline Supplementary Material (`\appendix`, `S1`/`S2` numbering for figures, tables, and equations).

## Where to Edit
1. `main.tex` lines 37–43: title and URLs (`\projectpageurl`, `\githuburl`, `\huggingfaceurl`).
2. `main.tex` lines 95–116: authors, affiliations, link pills, and teaser figure (`figures/teaser_placeholder.pdf`).
3. `sec/*.tex` and `refs.bib`: paper content and references.
4. `assets/`: replace `openfly-logo-full.png` / `openfly-logo-icon.png` if publishing under another brand.
