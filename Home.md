# **nova**thesis wiki

This wiki is the community layer of the **nova**thesis template: editor setup, per-school notes,
troubleshooting and recipes. It is open to anyone — please edit at will.

**The template's own documentation lives at [novathesis.org](https://novathesis.org):**
[Get started](https://novathesis.org/en/start.html) ·
[Find your school](https://novathesis.org/en/schools.html) ·
[Showcase](https://novathesis.org/en/showcase.html) ·
[Docs](https://novathesis.org/en/docs.html) ·
[Support](https://novathesis.org/en/support.html)

## New to LaTeX?
* [Getting started with LaTeX](Getting-started) — if you think LaTeX is a type of rubber, spelled in a funny way :smile:
* [Learning LaTeX](Learning-LaTeX) — books, tutorials and videos
* [Installing LaTeX](Installing-Latex) on your computer
* [Text editors](recommendations-text-editors) that work well with LaTeX — [VS Code](text-editor-vsc), [TeXstudio](text-editor-texstudio), [TextMate](text-editor-textnate), [WinEdt](text-editor-winedt)

## Before the thesis: the MSc Plan
At many schools the dissertation begins with a preparation phase — often called the **MSc Plan** —
with its own document, its own committee and its own page limit. At NOVA FCT the MSc Plan is
assigned 12 ECTS. Check your school's regulations for what applies to you.

**[MSc Thesis Plan Roadmap](https://github.com/joaomlourenco/msc-thesis-plan-roadmap)** is a
step-by-step guide to that milestone: what the committee expects of you, how to structure the
document, how to build a credible work plan, and the AI disclosure statement that NOVA FCT requires
in both the plan and the final thesis. It is written for Computer Science students at NOVA FCT and
assumes the **nova**thesis template, but most of the advice generalises to any school.

## Writing your thesis
* [Customizing the template](Customizing-the-template) — beyond what [Docs](https://novathesis.org/en/docs.html) covers
* [Submission checklist](Checklist-for-delivering-the-final-document) — before you hand it in
* [FAQ](FAQ) — how-to questions about styling and configuration
* [Troubleshoot](Troubleshoot) — errors, warnings and unexpected visual artefacts
* [Tips and tricks](tipsntricks) — advanced workflows, automation and typesetting

## Recipes
* Bibliography: [cleaning it up](cleaning-the-bibliography) after Mendeley or Zotero, [one per chapter](Print-a-list-of-Bibliographic-References-per-Chapter)
* Glossaries: [grouping acronyms by first letter](glossaries-grouping-by-first-letter), [adding more lists](Adding-more-Glossaries-or-Lists-of-Something)
* Typesetting: [code listings](code-listings), [widows and orphans](widows-and-orphans), [renaming labels](babel-renaming), [Portuguese hyphenation](hyphenation-pt)
* [Fonts](using-the-arial-font) — choosing one, and installing it when it is not automatic
* [Interesting packages](interesting-packages) already included in the template
* Automation: [GitHub Actions](tips-and-tricks-github-actions), [`clean-all-except.sh`](scripts-clean-all-except)

## Per school, per system
* [Universities and schools](Specific-instructions-for-Universities-and-Schools) — and [Universidade do Minho](Uminho-Configuration) in detail
* [Using Linux](Using-Linux)

## Bibliography engine
The template uses `biber` (not `bibtex`) and `bib2gls` for glossaries, which needs a Java runtime.
`latexmk` and `make` handle both for you. If you compile from inside an editor, you must tell it to
use `biber` — see the [text editor](recommendations-text-editors) pages.

## Donators

Our ❤️ to those who gave something back!  

### € Donations

**TOTAL RECEIVED (8 years: 2019–2026)**: 614.05 EUR

| **YEAR** |   **€€** | Donors    |
|     ---: |     ---: | :---      |
| 2026 |  50.00| Bolig Paalo, Edoardo De Santis, Rafael Martins, Yolanda Xavier|
| 2025 | 20.00 | Renan Ribeiro |
| 2024 |  20.00 | Inês Martins, Miguel Gomes, Nuno Silva, Sofia Charrua |
| 2023 |  61.05 | Davide Venturelli, Hélder Costa, João Gomes, Marta Dias, Miguel Matos, Pedro Noronha, Ricardo Ribeiro, Rui Margarido, Sandra Hung, Sílvia Guerra |
| 2022 | 145.00 | Pedro Moreira, Gonçalo Amaro, Mário Oliveira, Coste Tabarcea, Bruno Cipriano, Fábio Gregório, Vítor Augusto, Carolina Camacho, André Rosa, João Saramago, Daniela Cardoso, Nuno Eusebio |
| 2021 | 252.00 | Ana Nabais, Beatriz Félix, Bruno Anjos, Catarina M Carvalho, Filipa Carvalho, Janak Parajuli, Jessie Harney, Joana Freitas, Joao Barbosa, Joao Figueira, João Lourenço, Joao Silva, Lara Neves, Luís Leston, Pedro Rechena, Sandrina Rodrigues |
| 2020 |  51.00 | António Estêvão, David Romão, DisplayersereStream, João Carvalho |
| 2019 |  15.00 | Jorge Barreto, Raissa Almeida |




## Contributors (patches and new features)

<a href="https://github.com/joaomlourenco/novathesis/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=joaomlourenco/novathesis" />
</a>

Made with [contrib.rocks](https://contrib.rocks).


