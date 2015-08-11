# Frequently Asked Questions

## I was wondering...

### Will this work in my computer?

**Can I use this template with Windows?**

Well… you should ask yourself if you should use Windows! ;)  But if you are definitely decided to use Windows, the answer is YES! You may use this template with Windows.  Have a look at the [Windows page.](Using\ Windows)

**Can I use this template with Linux or Mac OS X?**

Yes!  In both cases everything should go smoothly and without major problems. There are however some pages dedicated specifically to [Linux](Using\ Linux) and [Mac OS X.](Using\ Mac\ OS\ X) :)

### Is this template just for UNL thesis?
No! Since version 2.4.1 that this project supports multiple schools. At the moment we support FCT/UNL, FCSH/UNL and IST/UL. We plan to add support for more schools, though. If your school is not supported, leave a feature request at the [issues page.](../issues) and keep an eye on the releases page.

### Is this for Master's Thesis or PhD Thesis?
Both! You can specify which one are you writing. In addition, you can also set the type of the document to dissertation proposal (both for Master's and PhD).

### I found a bug in the template. What should I do?
Please submit a bug report at the [issues page.](../issues)

### I have a request/suggestion for a new feature in the template. What should I do?
Please submit a feature request at the [issues page.](../issues)

### Can I change the name of the `template.tex` file?
Yes. People tend to change it to `thesis.tex`.

## Dealing with errors…

### How to suppress “In:” in the bibliography?
Please check [this](http://tex.stackexchange.com/questions/10682/suppress-in-biblatex) and follow the suggestion.

### I get this strange error with something about "geometry"…
This template requires the "geometry" package to be at v5.0 (dated 2010/02/12) or later!  Please check the version of your geometry package before reporting errors. The best way to overcome this problem is to update your LaTeX installation to the most recent version.

### The spacing between items in my glossary is not uniform! (*)
Solution from [here](http://www.latex-community.org/forum/viewtopic.php?f=5&t=17114).  
Please add `\renewcommand{\glsgroupskip}{}` before `\begin{document}`.   
(*) Thanks to Luís Silva for the hint!

### How do I remove that black square/rectangle at the end of some lines/paragraphs/figures/etc…?
The objective of that square is to inform you that that line is slightly longer than it should (sometimes is is just a couple of points, hardly detectable by eyesight). The square will not be shown if you switch the "documentclass option" option from `draft` to `final`.

### I've got _this other error_ that I do not know how to solve! Where can I get some help?
You may try:

* this wiki, specifically the page of your operating system ([Windows](Using\ Windows), [Linux](Using\ Linux) or [Mac OS X](Using\ Mac\ OS\ X));
* the [Google support group](https://groups.google.com/forum/#!topic/unlthesis/), preferentially if your doubts are related with this template.
* our [Facebook group](https://www.facebook.com/groups/1592750667656273/), preferentially if your doubts are related with LaTeX itself; 
* your friends;

Please don't send me emails directly. Post your question in the [Google support group](https://groups.google.com/forum/#!topic/unlthesis/) and you will get your answer there as well.