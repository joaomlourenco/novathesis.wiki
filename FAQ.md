## Frequently Asked Questions (FAQ)

*Focus: the questions that keep coming back in [Discussions](https://github.com/joaomlourenco/novathesis/discussions). Answers below match the current template (v8.3.1) — if you're on an older version, some of these options may not exist yet; grab the [latest release](https://github.com/joaomlourenco/novathesis/releases) first.*

### 1. My glossary/acronym list is missing, empty, or only shows some entries

This is the single most common report in Discussions, and it's almost never a bug in your `.bib` entries. Two separate things can cause it:

**A. bib2gls never ran.** Since v8.0, glossary entries live in `.bib` files and are typeset by [bib2gls](https://ctan.org/pkg/bib2gls), not by `makeglossaries`/`makeindex`. bib2gls has to run as an external program between LaTeX passes, and it needs `-shell-escape`.
* **Locally:** always build with `make` (or `make pdf`/`make xe` for a specific engine). It uses the bundled `latexmkrc`, which knows to invoke bib2gls automatically. A plain `pdflatex`, a bare `latexmk -pdf` with no `latexmkrc`, or your editor's default "Build & View" button will silently skip this step — no error, just an empty glossary.
* **On Overleaf:** the project ships that same `latexmkrc`, so Overleaf should run bib2gls automatically too. If the glossary is still empty there, look at the compile log (the little red/orange indicator next to the "Recompile" button) for an *earlier* error — a broken `.bib` entry often makes bib2gls quit silently, which then looks exactly like "nothing happens."

**B. The entry is defined but never used.** `glossary` and `symbols` print *every* entry regardless of use, but `acronym` only prints entries that were actually referenced in the text with `\gls{...}`, `\acrshort{...}`, etc. (bib2gls's `selection=recorded and deps`, as opposed to `selection=all` for the other two types). If one specific acronym is missing while the rest show up fine, check that it's really cited somewhere in the body text.

### 2. How to rename standard captions ("List of Figures", "Contents", the bibliography title, …)?

Add this to `0-Config/5_packages.tex`:

```latex
\ntlangsetup*{en/contents=Table of Contents}
\ntlangsetup*{pt/listfigure=Lista de Figuras}
```

The key is the caption macro's name with the trailing `name` dropped: `contents` → `\contentsname`, `listfigure` → `\listfigurename`, `listtable` → `\listtablename`, `annex` → `\annexname`. This does **not** work for the bibliography title (use `\DefineBibliographyStrings{english}{bibliography={References}}`), for the abstract titles (use `\SetBkmString(abstract,en)={Summary}`) or for a glossary/acronym/symbols list's own title — see [Renaming labels](babel-renaming) and the next question.

### 3. How to rename a glossary/acronym/symbols list's title, or add letter-group headings?

These titles are not babel captions, so `\ntlangsetup` has no effect on them (a common source of confusion, since it looks like it should work). Use the dedicated option instead, in `0-Config/1_novathesis.tex`:

```latex
\ntsetup{glossaries/titles={acronym=Siglas e Acrónimos}}
```

Multiple types need one pair of extra braces around the whole value:

```latex
\ntsetup{glossaries/titles={acronym=Siglas e Acrónimos, symbols=Lista de Símbolos}}
```

To also print an alphabetical "A", "B", "C", … heading before each letter group (off by default, for every type):

```latex
\ntsetup{glossaries/groupheadings={acronym,symbols}}
```

### 4. How to remove a "List of …" page (Figures, Tables, Algorithms, Listings, or the glossaries) without editing `0-Config/6_list_of.tex`?

```latex
\ntsetup{listof/skip={listoftables,listofalgorithms,glossaries}}
```

`glossaries` here is just a friendlier spelling of `\ntsetup{print/glossaries=false}` — it turns off the *whole* Glossary/Acronyms/Symbols section, not one type at a time. To drop only the Symbols list while keeping Glossary and Acronyms, comment out its source line in `0-Config/4_files.tex` instead:

```latex
% \ntaddfile{glossaries}[symbols]{symbols}
```

### 5. How to make chapters start on a right-hand (odd) page, for double-sided printing?

```latex
\ntsetup{media=paper}
```

This is the option meant for a document that will be printed and bound: besides opening every chapter on an odd page (`\openright`), it also switches to the wider "paper" margins (for the binding gutter) instead of the "screen" ones. The default, `media=screen`, is right for reading on a computer — chapters start on whichever page comes next (`\openany`), and margins are symmetric.

### 6. How to add extra chapters after the Bibliography and Appendices (e.g. a Curriculum Vitae)?

A file added with `\ntaddfile{chapter}{...}` always lands in the main matter, i.e. before the bibliography — that's just how a thesis is structured. To get a real chapter-like page *after* the bibliography (and after any appendices/annexes), register it as an appendix file instead, and build its heading and Table-of-Contents entry by hand:

```latex
% in your new file, e.g. cv.tex:
\chapter*{Curriculum Vitae}
\addcontentsline{toc}{chapter}{Curriculum Vitae}
% ... your content ...
```

```latex
% in 0-Config/4_files.tex:
\ntaddfile{appendix}{cv}
```

### 7. How to create a bibliography local to a Chapter or Appendix?

Wrap the chapter content in a `refsection` environment:

```latex
\chapter{My Chapter}
\begin{refsection}
  % ... chapter contents ...
  \printbibliography[heading=subbibliography, title={References for Chapter~\thechapter}]
\end{refsection}
```

### 8. How to suppress "In:" in the bibliography?

This is a general `biblatex` question, not specific to novathesis. See the standard hook override on [TeX StackExchange](https://tex.stackexchange.com/questions/10682/suppress-in-biblatex) to remove the "In:" prefix for articles.

### 9. My school's cover/layout looks wrong, or a `\ntsetup` option from an old thread doesn't exist

School `.clo` files get bug fixes fairly often (see [CHANGELOG.md](https://github.com/joaomlourenco/novathesis/blob/main/CHANGELOG.md)) — **UMinho and NOVA FCT/FCSH in particular have had several rendering fixes across recent point releases.** Before reporting a new issue:
1. Make sure you're on the [latest release](https://github.com/joaomlourenco/novathesis/releases) — many "it looks wrong" reports turn out to already be fixed.
2. Answers from an older Discussion thread may reference commands, options, or config-file names from a much older major version (`novathesis.cls`, `\ntsetprintorder`, `Config/…` without the `0-`/`1-`/… numeric prefixes, etc.) that no longer exist — treat old threads as a starting point, not copy-paste truth, and cross-check against your installed version's own `0-Config/*.tex` comments.
3. Still stuck? Open a new [Q&A Discussion](https://github.com/joaomlourenco/novathesis/discussions/new?category=q-a) with your school id, doctype, and the exact error/log excerpt.
