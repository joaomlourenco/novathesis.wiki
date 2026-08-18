# Fonts in **nova**thesis

Pick a font with one line in `0-Config/1_novathesis.tex`:

```latex
\ntsetup{style/font=arial}
```

Most of the time that is all you do. This page explains what happens behind that line, and what to
do when a font needs installing by hand.

## Fonts that need nothing at all

These ship with TeX Live, so they work offline and with any engine:

`baskerville` · `bookman` · `cambria` · `computer-modern` · `erewhon` · `garamond` · `kieranhealy` ·
`libertine` · `newpx` · `opensans` · `palatino` · `palatino-gyre-pagella` · `palatino-linotype` ·
`scholax` · `times`

## Fonts downloaded automatically

These are not in TeX Live, so the template fetches them on the first compilation:

| `style/font=` | Font | Files it needs |
|---|---|---|
| `arial` | Arial | 4 |
| `calibri` | Calibri | 4 |
| `futura` | Futura | 4 |
| `jost` | Jost | 4 |
| `newsgott` | News Gothic T | 2 |
| `verdana` | Verdana Pro | 4 |

Two conditions apply:

* **`-shell-escape` must be active**, because the download runs an external command. It is active by
  default when you build with `make`, with the `latexmk` configuration shipped in the template, and
  on Overleaf. If it is off, the template stops and says so explicitly.
* **Use LuaLaTeX or XeLaTeX.** These are TrueType fonts; `pdfLaTeX` cannot use them and the template
  will refuse.

The files land in `novathesisFiles/FontStyles/Fonts/`, are fetched from
[novathesis-extras](https://github.com/joaomlourenco/novathesis-extras/tree/main/Fonts), and are
downloaded only once — later compilations find them already there.

## Installing a font by hand

You need this if the automatic download cannot run — no network, none of `curl`, `wget` or `python3`
available, `-shell-escape` switched off — or if you want a font that is not on either list above.

**1. Create the folder.** All manually installed fonts live together in:

```
novathesisFiles/FontStyles/Fonts/
```

On Overleaf, create it in the file tree on the left and upload the files there.

**2. Name the files `Family-Style.ttf`.** This is the part that goes wrong most often: the template
looks for exact names, built from the font's family name and the style. For `arial`, `calibri`,
`futura`, `jost` and `verdana` that is four files:

```
Arial-Regular.ttf   Arial-Italic.ttf   Arial-Bold.ttf   Arial-BoldItalic.ttf
```

and for `newsgott`, two:

```
NewsGotT-Regular.ttf   NewsGotT-Bold.ttf
```

Watch the family name — it is not always the option name. `style/font=verdana` expects
**`VerdanaPro-Regular.ttf`**, not `Verdana-Regular.ttf`. The names are set in
`novathesisFiles/FontStyles/<font>.sty`, which is the authoritative place to check.

**3. Select it and compile** with LuaLaTeX or XeLaTeX:

```latex
\ntsetup{style/font=arial}
```

Delete the previous `template.pdf` first, so you can be sure you are looking at a fresh build.

## Using a font that is not supported

Copy an existing style file as your starting point — `novathesisFiles/FontStyles/arial.sty` is a good
model — name it after your font, and adjust the family name and the four `*Font` keys to match your
files. Then select it with `\ntsetup{style/font=<yourfont>}`.

If your school requires a font that is not yet supported, please
[open an issue](https://github.com/joaomlourenco/novathesis/issues) — it is likely to help others at
the same school.

## Troubleshooting

**“Font style … is not compatible with pdfLaTeX”** — switch the engine to LuaLaTeX or XeLaTeX.

**The template asks for `-shell-escape`** — either add the flag, or install the font by hand as above.

**Font not found, and the error names a `.ttf` file** — the file name is what the template could not
find. Compare it character by character with what is in `novathesisFiles/FontStyles/Fonts/`; a
missing `Pro`, or `Bold` instead of `BoldItalic`, is enough to break it.

**Mixing fonts up** — if your school requires Arial, make sure you set `style/font=arial` and not
`calibri`. The compiled cover is the quickest way to check.
