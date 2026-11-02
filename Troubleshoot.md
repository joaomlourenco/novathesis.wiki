## Troubleshoot

*Focus: Fixing errors, warnings, and unexpected visual artifacts.*

### I see a black square/rectangle at the end of a line!

This is the **Overfull hbox** indicator. It appears because a line of text is slightly too long and "bleeding" into the margin.

* **Fix:** Change the `documentclass` option from `draft` to `final`. However, it is better to fix the spacing or hyphenation in that specific line first!

### The spacing in my glossary is not uniform!

If you find the vertical gaps between glossary groups inconsistent, add this to your preamble (before `\begin{document}`):

```latex
\renewcommand{\glsgroupskip}{}

```

### Error: "geometry" package version mismatch

The template requires `geometry` v5.0 (2010) or later. If you see this error, your LaTeX distribution is likely very outdated. **Solution:** Run an update via MiKTeX Console or TeX Live Utility.

### Cleaning up Mendeley/Zotero exports

Exported `.bib` files often contain "junk" fields (like `abstract` or `file`) that break compilation. See our guide on [Cleaning the Bibliography](cleaning-the-bibliography) for scripts to automate this.

### Reporting a problem: which version do I have?

A bug report is much easier to act on when it says exactly which version (and commit) of the template you use. Any of these will do, in order of preference:

* **From a terminal**, in the template folder: `make info` prints the template version and commit, your LaTeX tools and your operating system. Paste its output in the report.
* **From the log**: open `AUXDIR/template.log` (or the `.log` file of your document) and copy the line that starts with `NT VERSION`, e.g. `NT VERSION novathesis 8.4.0 (2026-09-27), git v8.4.0-7-g33c2a9f-dirty`.
* **From the PDF**: in your PDF viewer open *Document Properties* → *Custom* (or *Additional metadata*) and look for the `Novathesis` entry.

What the `git` part means:

* `v8.4.0-7-g33c2a9f` — seven commits after release 8.4.0, at commit `33c2a9f`. A trailing `-dirty` means you have local, uncommitted modifications to the template files.
* `33c2a9f 2026-10-09` — you downloaded the template as a zip from GitHub; this is the commit and its date.
* `unknown` — the template was not taken from GitHub (e.g., a copy re-zipped by someone else, or uploaded to Overleaf from such a copy). Then only the version number is known, so please say where you got the template.

### Still stuck?

Post your question in the [GitHub Discussions page](https://github.com/joaomlourenco/novathesis/discussions) — it helps the next person too. Check the [FAQ](FAQ) first; your issue may already be answered there.