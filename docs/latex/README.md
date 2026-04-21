# LaTeX Documentation Bundle (EN)

## Build

From repository root:

```bash
cd docs/latex
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

If you use TeX Live with `latexmk`:

```bash
latexmk -pdf main.tex
```

## Output

- `main.pdf` in `docs/latex/`.

## Notes

- Book-style structure with title page, abstract, TOC, and 11 chapters.
- Chapters live in `docs/latex/chapters/`.
- Diagrams are generated with TikZ and compile with `pdflatex` (no external tools required).
- `docs/latex/figures/` is available for future external assets if needed.

