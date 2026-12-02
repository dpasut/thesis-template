# Thesis template

A LaTeX template for a master's or PhD thesis. I used it for my master's at the University of
Ontario Institute of Technology (now Ontario Tech University), and its title page follows that
school's graduate thesis guidelines. Everything else is general: change a few fields and it works
for any university.

![Title page, abstract, and the opening page of a chapter](docs/preview.png)

A sample build is in [`main.pdf`](main.pdf).

## What you get

- **Title page and abstract header** built from a few fields (title, author, degree, faculty,
  department, university, graduation month and year).
- **Front matter** numbered in roman numerals: abstract, contents, list of tables and list of
  figures. Optional pages are included, commented out: a Certificate of Approval (included from a
  PDF), an author's declaration, and a dedication.
- **Two-sided layout** with chapters starting on right-hand pages, a 1.5" binding margin, and
  running headers with the chapter and section names. Single-sided is one line away.
- **Chapter and appendix openings** with a large coloured number, a small-caps title and a rule.
- **Maths setup:** amsmath and mathtools, equations numbered by chapter, and a few macros:
  `\deriv`, `\pderiv`, `\diff` and `\bigO`.
- **Bibliography** with BibTeX and the IEEEtran style. **Appendices** are listed in the table of
  contents.

## Using it

1. Fill in your details in `main.tex`, just after `\input{preamble.tex}`:

   ```latex
   \title{Your Thesis Title}
   \author{Your Name}
   \degree{Master of Science}
   \faculty{Science}
   \department{Computational Science}
   \university{University of Ontario Institute of Technology}
   \gradmonth{April}
   \gradyear{2019}
   ```

   Any field you leave out shows as a placeholder like *(degree)*, so missing ones are easy to
   spot.

2. Write your chapters in `chap1.tex`, `chap2.tex` and so on, each starting with
   `\chapter{...}`. Add them to `main.tex` with `\input{chap3}`. Appendices go in
   `appendices.tex`, references in `thesis.bib`.

3. Replace the placeholder abstract (`\blindtext` in `main.tex`) with yours, and uncomment any of
   the optional pages you need.

4. Build with [latexmk](https://ctan.org/pkg/latexmk):

   ```sh
   latexmk -pdf main.tex
   ```

   Or run `pdflatex main`, `bibtex main`, `pdflatex main` and `pdflatex main`. It also works on
   [Overleaf](https://www.overleaf.com): upload the files and set `main.tex` as the main document.

## Customizing

| To change | Edit |
|---|---|
| One-sided instead of two-sided | `main.tex`: swap the two `\documentclass` lines at the top |
| Accent colour (title, chapter numbers) | `preamble.tex`: `\definecolor{TitleColor}{HTML}{9D0F2C}` |
| Margins | `preamble.tex`: `\usepackage[margin=1in, lmargin=1.5in]{geometry}` |
| Fonts | `preamble.tex`: `tgpagella` (body) and `lmodern` |
| Title page wording and layout | `preamble.tex`: the `\maketitle` definition |
| Line spacing | `main.tex`: `\doublespacing` after the front matter |
| Citation style | `main.tex`: `\bibliographystyle{IEEEtran}` |

Check your own school's guidelines too. Most of them specify margins, spacing and the title page
wording.

## Files

| File | Contents |
|---|---|
| `main.tex` | Document structure: front matter, chapters, bibliography, appendices |
| `preamble.tex` | Packages, page layout, headings, title page and abstract formatting |
| `chap1.tex`, `chap2.tex` | Example chapters |
| `appendices.tex` | Example appendices |
| `thesis.bib` | BibTeX references |
| `main.pdf` | A sample build |

## License

[MIT](LICENSE)
