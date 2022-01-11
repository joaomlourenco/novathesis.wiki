Follow this example…

```latex
\chapter{My Chapter}
\label{cha:my_chapter}

\begin{refsection}

% … chapter contents …

\printbibliography[heading=subbibliography, segment=\therefsegment, title={\bibname\ for Chapter~\thechapter}]

\end{refsection}
```