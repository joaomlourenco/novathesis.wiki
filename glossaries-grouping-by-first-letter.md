# Lots of Acronyms? How to group them by first letter?

#### Works with:

* novathesis 8.1.0 and later

***

Since version 8.0, glossaries (the main glossary, acronyms, and symbols) are read from `.bib`
files by **`bib2gls`**, which already sorts and groups every entry alphabetically by first
letter as part of the build — there is no manual setup for that part. What was missing was a
way to *show* the group headings ("A", "B", "C", …) before each group, which is now a single
option.

## Showing the letter headings

By default, no heading is printed before each letter group — the entries are still sorted and
grouped, the headings are just hidden. Opt in per glossary type in
`0-Config/1_novathesis.tex`:

```latex
\ntsetup{glossaries/groupheadings={acronym,symbols}}
```

Valid type names are `glossary`, `acronym`, `symbols`, or any custom type you registered with
`\ntaddfile{glossaries}[<type>]{...}` (see
[Adding more Glossaries or Lists of Something](Adding-more-Glossaries-or-Lists-of-Something)).

More than one type needs the extra pair of braces shown above, to protect the comma from
`\ntsetup`'s own top-level comma splitting. A single type does not need it:

```latex
\ntsetup{glossaries/groupheadings=acronym}
```

## Forcing the right sort order

You don't need any special syntax to put an entry in a specific letter group — bib2gls derives
the group from the entry's own `sort` key (or, if that's absent, from its `name`). Give an
entry an explicit `sort` key whenever its `name` is something other than plain text (math
markup, a command, an image, …), otherwise bib2gls sorts on the literal markup and the order
means nothing to a reader. This is why `1-FrontMatter/symbols.bib` looks like this:

```bibtex
@symbol{alpha,
  name = {\ensuremath{\alpha}},
  sort = {alpha},
  description = {the significance level},
  type = {symbols}
}
```

Without `sort = {alpha}`, this entry would sort (and group) on `\ensuremath{\alpha}` — its
literal LaTeX source — instead of landing under "A" where a reader expects a Greek letter
named "alpha" to be.

## Renaming a list's title

If you also want to rename the list itself (e.g. "Symbols" → "List of Symbols"), see
`glossaries/titles` in the manual's "Glossary and Miscellaneous Options" section, or
[Adding more Glossaries or Lists of Something](Adding-more-Glossaries-or-Lists-of-Something).

***

*This page previously described a manual `\chrdef`/`\gdef` hack built around
`\printnoidxglossaries` and MakeIndex-style groups (novathesis 4.x/5.x). That entire mechanism
was replaced when glossaries moved to `bib2gls` in version 8.0, and no longer applies.*
