### These instructions are valid for version 8.0 and later

Since version 8.0, glossary entries live in `.bib` files read by **`bib2gls`**, not in `.tex`
files with `\newglossaryentry` read by `makeglossaries`/`makeglo2gls`. Coming from an older
version? Run `make glsbib` to convert your entry files first — see the "Migrating from 7.10.x"
appendix of the manual — then continue below.

novathesis ships three glossary types out of the box: `glossary`, `acronym`, and `symbols`.
Adding a genuinely separate list — say, a "Chemical Symbols" list distinct from the general
"Symbols" one — takes three steps. The template already ships a disabled, working example of
exactly this (`1-FrontMatter/chemical.bib`); the steps below just point at it and explain why
each piece is there.

#### 1. Write the entries in a `.bib` file

Create `1-FrontMatter/chemical.bib` (or reuse the shipped one):

```bibtex
@symbol{chem:potassio,
  name = {$K^+$},
  sort = {K},
  description = {Ião positivo de Potássio},
  type = {chemical}
}

@symbol{chem:sodio,
  name = {$Na^+$},
  sort = {Na},
  description = {Ião positivo de Sódio},
  type = {chemical}
}
```

The `type = {chemical}` field is what actually puts these entries in their own list — not the
file name, and not where you register the file in the next step. Since `name` here is math
markup, always give an explicit `sort` key too (see
[grouping acronyms by first letter](glossaries-grouping-by-first-letter) for why).

#### 2. Declare the new glossary type once

A type novathesis hasn't seen before must be declared, or the build fails with
`Glossary type 'chemical' has not been defined`. Add this to `0-Config/5_packages.tex`:

```latex
\newglossary[chg]{chemical}{chs}{cho}{Chemical Symbols}
```

Use plain `\newglossary`, **not** `\newignoredglossary`: the latter exists for glossaries you
plan to print by hand and is deliberately excluded from novathesis' automatic printing loop, so
entries filed under it would silently never appear. The three single-letter extensions
(`chg`/`chs`/`cho`) are never actually opened — bib2gls's "record" mode (which novathesis uses)
never touches classic MakeIndex-style output files — so their names don't matter; keep them
short and unique from your other glossary types.

The fourth argument (`Chemical Symbols`) is only the *default* title. To rename it — or to
override it per-document without touching this file — see step 4.

#### 3. Register the file

In `0-Config/4_files.tex`, add:

```latex
\ntaddfile{glossaries}[symbols]{chemical}
```

This looks like it says "symbols", not "chemical" — that's intentional. novathesis only ever
scans the `glossary`, `acronym`, and `symbols` keys for registered files; a key it doesn't
recognize is silently never loaded. Registering under `symbols` just gets the file *read*
alongside `symbols.bib` — which glossary each entry actually lands in is decided entirely by
that entry's own `type` field from step 1.

#### 4. Optional: group headings and a custom title

Once declared, a custom type behaves exactly like a built-in one — including the
`glossaries/groupheadings` and `glossaries/titles` options:

```latex
\ntsetup{glossaries/groupheadings={chemical}}
\ntsetup{glossaries/titles={chemical=List of Chemical Symbols}}
```

See [grouping acronyms by first letter](glossaries-grouping-by-first-letter) and the manual's
"Glossary and Miscellaneous Options" section for details.

***

*If you're using `latexmk` directly (not `make`) with a custom `.glo`/`.gls` extension-based
workflow: that entire mechanism (`add_cus_dep('XXo', 'XXs', 0, 'makeglo2gls')` in `latexmkrc`)
is gone since 8.0. `bib2gls` is invoked automatically by the shipped `latexmkrc` for every
glossary type — no per-type build rule needed.*
