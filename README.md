# DIMEI Dissertation LaTeX Template

LaTeX template for the Master Dissertation (DIMEI) of the MSc in Computer Engineering of the Computer Engineering Department (DEI), School of Engineering (ISEP), Polytechnic of Porto (IPP). The title page uses the ISEP and UTPORTO logos.

**Fork this repository to start your own dissertation.** The sample chapters (`ch1`–`ch3`) explain the formatting rules and how to use the template; replace them with your own.

## Quick start

1. Install a LaTeX distribution (TeX Live or MacTeX) with `pdflatex`, `biber`, `makeglossaries` and `latexmk`.
2. Edit the thesis information (title, author, supervisor, committee, keywords) in `main.tex`.
3. Build:

   ```
   make            # builds build/main.pdf and copies it to ./main.pdf
   make clean      # removes auxiliary files (do this after changing language)
   make clean-all  # also removes the build folder and the biber cache
   ```

   `make` builds both documents; use `make main.pdf` or `make prepd.pdf` for just one.

   `latexmkrc` tells `latexmk` to run `biber` and `makeglossaries`. It is also picked up by Overleaf.

The template can be written in English or Portuguese: set the `english`/`portuguese` option in `main.tex`, then run `make clean`.

## PREPD report (Preparation for Dissertation)

`prepd.tex` is a simplified report for the PREPD course. It uses the same class with the `prepd` option, so the title page has the course description and no evaluation committee, and the front matter is reduced to the abstract and the lists of contents, figures and tables. Its chapters (introduction, state of the art, proposed methodology including ethics, work plan) are in `prepd/`. Fill in the information block at the top of `prepd.tex`; the bibliography and acronyms (`frontmatter/glossary.tex`) are shared with the dissertation. Adjust the structure to what your supervisor asks for.

## Layout

| Path | Content |
|------|---------|
| `main.tex` | Thesis information, packages, document structure |
| `prepd.tex`, `prepd/` | PREPD report (simplified structure) |
| `dimei-style.cls` | Class file with the page layout and title page |
| `frontmatter/` | Title page, dedication, abstracts, acknowledgements, lists, acronyms (`glossary.tex`) |
| `frontmatter/assets/` | Logos used on the title page |
| `ch1/` … `ch3/`, `appendices/` | Chapters and appendices |
| `mainbibliography.bib` | Bibliography (biblatex + biber) |

## Changing the title page logos

The logos are defined by `\titlelogos` in `dimei-style.cls`. To use different ones, add to `main.tex`:

```latex
\renewcommand{\titlelogos}{\includegraphics[height=0.3in]{path/to/logo.pdf}}
```

## Main packages used

`babel`, `biblatex` (+ `biber`), `glossaries`, `hyperref`, `listings`, `algorithm`/`algpseudocode`, `siunitx`, `booktabs`, `longtable`, `caption`, `csquotes`, `geometry`, `scrlayer-scrpage`, `cmbright`, `tikz`/`pgfplots` (the last two can be removed if unused). See `dimei-style.cls` for the full list.

## Credits

Based on MastersDoctoralThesis v1.2 by Vel (vel@latextemplates.com) and Johannes Böttcher, from [LaTeXTemplates](http://www.LaTeXTemplates.com) (CC BY-NC-SA 3.0). Adapted to DIMEI/ISEP style (Dec/2015) by Nuno Pereira (nap@isep.ipp.pt) and Paulo Baltarejo (pbs@isep.ipp.pt). Based on formatting rules by Dr. Fátima Rodrigues (DEI/ISEP).
