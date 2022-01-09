# About
This page will give you some basic instructions on how to install LaTeX in your computer.  Please note that we are assuming you are familiar with the installation of software and, thus, these instructions are not detailed.  

If you need more detailed (and better crafted) instructions, please [look elsewhere](https://www.latex-project.org/get/).

## Windows

There are two main distributions of LaTeX for Windows: [MikTeX](https://miktex.org/) and [TeX Live](https://www.tug.org/texlive/).  MikTeX is probably the most popular distribution for Windows.  I (João Lourenço) have had some less pleasant experiences with MikTeX and I tend to favor TeX Live.  

Which version should you use?  Wither will work.  Search for "MikTeX vs TexLive" you'll find lots of comparisons, read a bit about both distributions and then make an informed decision.

## macOS

For macOS the decision is easier: use [MacTeX](https://www.tug.org/mactex/), the macOS version of TeX Live.  You may opt for the _full distribution_ (+4 GBytes) or a _minimal distribution_.  Unless you have strong disk space limitations, for for the full distribution.

## Linux

For Linux, the decision is also easy: use [TeX Live](https://www.tug.org/texlive/).  *However*, linux distributions tend to install very outdated versions of TeX Live.  I advise you to go to [TeX Live](https://www.tug.org/texlive/) site, download the web installer, and install it from there…  works smoothly and you get a very up-to-date installation of LaTeX.

*If* you install latex using the web installer from the [TeX Live](https://www.tug.org/texlive/) site, then open a terminal and follow the instructions in [this other Wiki page](https://github.com/joaomlourenco/novathesis/wiki/Using-Linux).

## Minimal installation in any of the systems above

The “compilation” of the NOVAthesis template requires the additional packages [listed below](#package-requirements). 

1. Install [TinyTeX](https://yihui.org/tinytex/) on your system
1. Open a terminal and “cd …” to the NOVAthesis template directory
1. Execute `tlmgr update --self --all`
1. Execute `tlmgr install xifthen ifmtarg xstring graphbox memoir csquotes babel-portuges babel-english microtype colortbl pgf biblatex bookmark glossaries-extra glossaries mfirstuc textcase xfor datatool tracklang xltabular ltablex kpfonts mathalpha gillius inconsolata helvetic fontaxes ifoddpage upquote relsize catoptions biber latexmk makeindex paralist todonotes makecell wrapfig metalogo lipsum`
1. Execute `latexmk -pdf template`
1. You're done with the a PDF named `template.pdf`

## Package requirements

### For the base system (template)

```
xifthen
ifmtarg
xstring
graphbox
memoir
csquotes
babel-portuges
babel-english
microtype
colortbl
pgf
biblatex
bookmark
glossaries-extra
glossaries
mfirstuc
textcase
xfor
datatool
tracklang
xltabular
ltablex
kpfonts
mathalpha
gillius
inconsolata
helvetic
fontaxes
ifoddpage
upquote 
relsize
catoptions
biber
makeindex
latexmk
```

### For the given example(s)
```
paralist
todonotes
makecell
wrapfig
metalogo
lipsum
algorithm2e
```
