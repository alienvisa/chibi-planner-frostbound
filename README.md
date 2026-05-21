# Frostbound Planner

An editable LaTeX/TikZ planner variant based on the original Chibi Planner layout.

This repository is a separate themed variant. It does **not** overwrite the original `chibi-planner` repo or the existing `chibi-planner-manly` work.

## Theme

The layout remains the same planner structure, but this variant uses:

- glacial navy and ice-blue structure
- snow-white writing panels
- quiet aurora accents and low-noise grids
- disciplined arctic divider plaques
- shield crest cover treatment

## Refinement pass

After the first theme application, this variant received a cleanup pass:

- reduced background grid contrast
- simplified panel borders for print clarity
- kept section headers consistent across planner pages
- reinforced divider plaque hierarchy
- preserved the original page order and layout geometry

## Build

```bash
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

Or with Docker:

```bash
docker run --rm -v "$PWD:/work" -w /work ghcr.io/xu-cheng/texlive-full:latest \
  latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

## Files

- `main.tex` — editable Frostbound Planner build
- `tex/planner-style.tex` — theme, drawing macros, panels, cover art, ornamentation
- `tex/planner-pages.tex` — page order and planner layout
- `editable-reconstruction.tex` — original editable reconstruction entrypoint retained for reference
- `source/chibi-cat-digital-planner.pdf` — original source PDF retained for comparison/reference

## Original work

Original repository: <https://github.com/alienvisa/chibi-planner>

This repository intentionally does not overwrite that work.
