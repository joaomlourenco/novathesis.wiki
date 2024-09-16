# Frequently Asked Questions

### 1. How to make all the chapters start in an odd numbered page?

Add
```latex
\openright
```
to file `Config/5_packages.tex`.

### 2. How to rename the _List ofSomething_ to _List of Whatever_?

Since version "6.9.12", the NOVAthesis template supports the redefinition of important strings with
```latex
\ntlangsetup*{LANG/MACRO=New value}
```
for example
```latex
\ntlangsetup*{pt/contents=O Índice}
\ntlangsetup*{en/listfigure=The List of Figures}
\ntlangsetup*{pt/acronym=Siglas e Acrónimos}
```
Just find out the right name for the macro you want to redefine, and then use the commands above in file `Config/5_packages.tex`.

### 3. How to make a bibliography local to a Chapter / Appendix / Annex?

Just follow this lines…

```latex
\chapter{My Chapter}
\label{cha:my_chapter}
\begin{refsection}
% … chapter contents …
\printbibliography[heading=subbibliography, segment=\therefsegment, title={\bibname\ for Chapter~\thechapter}]
\end{refsection}
```
