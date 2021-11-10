# Troubleshoot

This page tries to gather all of the frequent problems faced by users. Please note that this page focuses on common problems - common among all users, despite their setup. If you don't find the solution you're seeking, please try the page matching your operating system ([Windows](Using\ Windows), [Linux](Using\ Linux) or [Mac OS X](Using\ Mac\ OS\ X)).

### [Cleaning up the bibliography](cleaning-the-bibliography) when exported from Mendeley or Zotero

### How to suppress “In:” in the bibliography?
Please check [this](http://tex.stackexchange.com/questions/10682/suppress-in-biblatex) and follow the suggestion.

### I get this strange error with something about "geometry"…
This template requires the "geometry" package to be at v5.0 (dated 2010/02/12) or later!  Please check the version of your geometry package before reporting errors. The best way to overcome this problem is to update your LaTeX installation to the most recent version.

### The spacing between items in my glossary is not uniform! (*)
Solution from [here](http://www.latex-community.org/forum/viewtopic.php?f=5&t=17114).  
Please add `\renewcommand{\glsgroupskip}{}` before `\begin{document}`.   

>(*) Thanks to Luís Silva for the hint!

### How do I remove that black square/rectangle at the end of some lines/paragraphs/figures/etc…?
The objective of that square is to inform you that that line is slightly longer than it should (sometimes is is just a couple of points, hardly detectable by eyesight). The square will not be shown if you switch the "documentclass option" option from `draft` to `final`.

### I've got _this other error_ that I do not know how to solve! Where can I get some help?
You may try:

* the [Google support group](https://groups.google.com/forum/#!topic/unlthesis/), preferentially if your doubts are related with this template.
* our [Facebook group](https://www.facebook.com/groups/1592750667656273/), preferentially if your doubts are related with LaTeX itself; 
* your friends;