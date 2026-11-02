## Print a list of bibliographic references per chapter

The template uses `biblatex` (with `biber`), which can print, at the end of each chapter, the list of the references cited *in that chapter*. Each list is numbered from 1, and each reference carries the page(s) where it is cited in that chapter. The lists also appear in the table of contents.

### In each chapter

Wrap the chapter contents in a `refsection` and print the list inside it:

```latex
\chapter{My Chapter}
\label{cha:my_chapter}

\begin{refsection}

% … chapter contents, with \cite{...} commands …

\printbibliography[heading=subbibliography, title={\bibname\ for Chapter~\thechapter}]

\end{refsection}
```

* A `refsection` makes every `\cite` inside it local to the chapter: the `\printbibliography` inside it lists only those references, and the numbering restarts at 1. Nothing needs to be changed in the template's configuration.
* `heading=subbibliography` prints the title as an unnumbered section, and `title=` is the text of that title. Use `title={References}` if you do not want the chapter number in it.
* **Do not add `segment=\therefsegment`**, as this page used to say. It is not needed — a `refsection` already limits the list to the chapter (`segment` is for `\newrefsegment`, which is a different mechanism) — and it makes `biblatex` print the warning *"Split bibliography detected… benefit from setting `defernumbers=true`"*. Do **not** follow that advice either: with this template, `defernumbers=true` breaks the final bibliography (its entries are numbered `[0]` and citations outside the chapters become undefined).

### What happens to the final bibliography

* The `Bibliography` at the end of the document (printed by the template as usual) lists what is cited **outside** the chapters' `refsection`s — at least the template's own reference.
* A chapter **without** a `refsection` behaves as before: its citations go to the final bibliography.
* To have a reference from a chapter list also in the final bibliography, cite it outside any `refsection` as well; for example, put `\nocite{key}` before `\begin{refsection}`.
* Every `refsection` is independent: a reference cited in two chapters is printed in both lists, with a different number in each.

### Tested with

novathesis 8.6.0 with `biber`: LuaLaTeX (school `other/novathesis`) and pdfLaTeX (school `nova/fct`), with three chapters — two with a `refsection`, one without — and a `\nocite` before a `refsection`. Each chapter had its own list and numbering, the lists were in the table of contents, the final bibliography contained the chapter without `refsection` and the `\nocite`d entry, and there were no warnings.
