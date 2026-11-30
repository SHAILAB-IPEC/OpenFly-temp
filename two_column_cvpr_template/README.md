# Two-Column Conference / Preprint LaTeX Template (CVPR-Style)

Clean two-column template built on `cvpr.sty` + `ieeenat_fullname.bst`, compiling the **main paper, references, and supplementary material into a single PDF** from `main.tex`.

## Key Features
- OpenFly Page 1 masthead logo (`assets/openfly-logo-full.png`), clickable link pills (Project Page / GitHub / Hugging Face), and full-width teaser slot.
- Clean non-review layout by default (`\usepackage[pagenumbers]{cvpr}`, no line numbers or confidential review headers), with 1-line switches in `main.tex`:
  - `\usepackage[pagenumbers]{cvpr}` — clean two-column preprint / arXiv style with page numbers (default)
  - `\usepackage{cvpr}` — camera-ready (no page numbers)
  - `\usepackage[review]{cvpr}` — double-blind review with line numbers
- Full-width teaser slot right under `\maketitle`.
- Inline Supplementary Material (`sec/X_suppl.tex`) with `\maketitlesupplementary`, continuous page numbering, `S1`/`S2` numbering for figures/tables/equations, and native cross-referencing between main text and appendix.
- Shared `sec/*.tex` structure compatible with `single_column_arxiv/` for effortless conversion between two-column and single-column formats.

## Where to Edit
1. `main.tex`: paper mode, `\title`, and `\author`.
2. `figures/teaser_placeholder.pdf`: replace with your teaser figure.
3. `sec/*.tex` and `refs.bib`: paper content, supplement (`sec/X_suppl.tex`), and references.
