
### Can I use the template with Windows?
Yes you can!  But please note that you must use a text editor that works well with UTF8 (furtunately most editors do).  Also, please note that I do not work with Windows computers and, hence, cannot help you with problems specific from the Windows environment.  But if you request for help in the [right place](https://groups.google.com/forum/#!forum/unlthesis), probably other users can and will help you.

### I'm a LaTeX newbie! Where should I start?

To create beautiful, high-quality documents, you need to have installed in your machine a LaTeX distribution. This is what will convert your `.tex` files in beautiful documents. The most used LaTeX distribution for Windows is [MiKTeX](http://miktex.org). First, check if you have MiKTeX installed. If not, download it and install it.

Now that you're set, you'll need an editor. Some people prefer to type their documents using simple (rather basic) editors. But nowadays, there are several editors that seek to boost productivity, or simply reduce amount of effort for newcomers to be able to succesfully create documents. Among some of the most used, you have [TeXstudio](http://texstudio.sourceforge.net), [TeXmaker](http://www.xm1math.net/texmaker/) and [TeXworks](https://www.tug.org/texworks/)


### I do not have "biber" in Windows. What can I do?
Download the most recent version of the template, which is not using Biber but rather BibTeX.

### The template has an option to use Latin1 instead of UTF8. How can I use it?
All the text files in the distributed package are in UTF8, so you should use UTF8.  However, if you have very strong (a really very very strong) reasons to use Latin1, you must open all and every text file in the package and re-save it in Latin1 format.  If you don't know how to do this, then you most probably don't need it! ;)

### Just downloaded the package and have errors when processing the `template.tex` file?
If you are using the MikTeX distribution, [open the MikTeX Package Manager](http://docs.miktex.org/manual/pkgmgt.html) in the menu select "Repository->Synchronize".  Then process again the “template.tex” and it should work with no errors.