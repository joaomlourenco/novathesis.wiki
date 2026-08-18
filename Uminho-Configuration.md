# _7 Steps_ for configuring UM template
<img align="right" width="600" alt="image" src="https://user-images.githubusercontent.com/2064643/236212255-c08f3d8e-5d0e-4657-9ee2-f07f9270cbc0.png">
The **nova**thesis template has support for all the schools of the University of Minho and has all the customization needed for every School. In future editions of this wiki, images will be added for more clarity.

**As a rule of thumb, you first should download the ZIP file and try a first compilation _without changing anything at all_.** Note that, in a local installation, you might have to install extra packages. In Overleaf, you can **just upload the ZIP file** and try the first compilation, just to check if everything is OK.

**AFTER THAT, TRY NOT TO COMPILE THE DOCUMENT BEFORE THE FOLLOWING STEPS**. Some users are not that familiarized with _debugging_ and for the untrained eye, it can confuse and, in a hurry, can cause also some anxiety. 

**Firstly**, get sure that you've followed the steps in [[https://github.com/joaomlourenco/novathesis#readme]]. It provides instructions for a local configuration, or if you want a Cloud service as _Overleaf_.

**Secondly**, the UM Formatting Standards require the `NewsGotT` font — but **you almost certainly do not have to install it**. The template fetches the font on the first compilation, as long as the `-shell-escape` flag is active. It is active by default when you build with `make`, with the `latexmk` configuration shipped in the template, and on Overleaf. If shell-escape is switched off, the template stops with a message telling you exactly that, instead of failing obscurely.

So: set your school (see *The last step* below) and compile. If the font does not come down, see [Installing NewsGotT by hand](#installing-newsgott-by-hand) at the end of this page.

**Thirdly**, the `NewsGotT` files are TrueType, so you must compile with _XeLaTeX_ or _LuaLaTeX_ — **not `pdfLaTeX`**. The template refuses to proceed with `pdfLaTeX` and says so, but if you do try it, the font file names (`NewsGotT-Regular.ttf`, `NewsGotT-Bold.ttf`) show up in the first error messages, which is the quickest way to recognise the problem. Switch the engine and recompile.



**The last step**, before you compile the document, you must set your school or institute **and** the copyright statement. In the `0-Config` folder (where you SHOULD configure ALL your template) you have the file for template-wise configuration, that is `1_novathesis.tex`. For school configuration, search for the line:
```latex
% \ntsetup{school=uminho/eeng}
```
This line is commented. For the School of Engineering, just uncomment it (note the identifier is `uminho/eeng`). For the other Schools, you have to change it according to the list below.

- `uminho/eaad` - School of Architecture, Art, and Design
- `uminho/ec` - School of Sciences
- `uminho/ed` - School of Law
- `uminho/eeg` - School of Economics and Management
- `uminho/eeng` - School of Engineering
- `uminho/elach` - School of Arts and Humanities
- `uminho/emed` - School of Medicine
- `uminho/epsi` - School of Psychology
- `uminho/ese` - School of Nursing
- `uminho/i3bs` - Research Institute I3Bs (Biomaterials, Biodegradables and Biomimetics)
- `uminho/ics` - Institute of Social Sciences
- `uminho/ie` - Institute of Education

Now **you must change the copyright statement**. Open file `0-Config/9_uminho.tex`, search for the line below, uncomment and customize it.
```latex
\ntsetup{copyrightmodifier=by-nc-sa}
```

The above is the default. The other options are, as described in the [Order RT-31-2019](https://alunos.uminho.pt/PT/estudantes/Formataes/1_Despacho_RT-31_2019.pdf) (where you can consult their meaning):
- `by`
- `by-sa`
- `by-nd`
- `by-nc`
- `by-nc-sa`
- `by-nc-nd`

**Now you can compile the document again, and everything should be OK**. The following steps are to change the type of document (PhD or MSc), and the English and the Portuguese titles, and so on. This configuration can be found in the `0-Config` folder from the `2_biblatex.tex` file onwards. Note that there are still some configurations in the `1_novathesis.tex`, like the document language. The other configurations in `1_novathesis.tex` you can change accordingly to your needs

# Installing NewsGotT by hand

Only needed if the automatic download did not work — no network, no `curl`/`wget`/`python3` available,
or `-shell-escape` switched off.

The font is mirrored at
[novathesis-extras](https://github.com/joaomlourenco/novathesis-extras/raw/main/Fonts/NewsGotT.zip),
which is the source the template itself downloads from. It is also in the official UM
[Dissertation/Thesis Format](https://alunos.uminho.pt/PT/estudantes/Paginas/InfoUteisFormatacao.aspx)
ZIP, under _Support Files (Covers and Fonts)_ — but prefer the mirror: **the file names matter**, and
if UM renames the files the template stops finding them.

Create the folder `Fonts` under `novathesisFiles/FontStyles/`:
```
novathesisFiles/FontStyles/Fonts/
```
and copy the _TrueType_ files into it. The template looks for exactly these names:
- `NewsGotT-Regular.ttf`
- `NewsGotT-Bold.ttf`

On Overleaf, create the folder in the file tree on the left and upload the files there.

# One last remark
In Overleaf, **Warnings** (in orange) can be ignored. **Underfull** and **Overfull** box warnings (in blue) can also be ignored, but there are some caveats: to put it simply, something in your document crosses the boundaries of a box or has to be stretched too much to fit that box.  Usually can be ignored, if the final result of the document pleases you. Sometimes you have to address the issue like it is something that has stepped out of the margin (something in a typewriter font, like URLs, or too many words with slashes (one/two/three/four) or a table is too big, etc). **BUT DON'T WORRY** they are not errors, it's just a way that TeX has to say that something “doesn't fit nicely”. For more on this, check [Understanding underfull and overfull box warnings](https://www.overleaf.com/learn/how-to/Understanding_underfull_and_overfull_box_warnings) and [Overfull/Underfull \hbox warnings when compiling the document](https://tex.stackexchange.com/questions/69759/overfull-underfull-hbox-warnings-when-compiling-the-document). Also, **as a rule of thumb, you shouldn't try to silence warnings**, because sometimes you have to fix them instead of ignoring them. An example of this is a not found citation from BibLatex - the document compiles without errors, but a warning appears saying that some cite key was not found. The resulting document has question marks (or the key name instead of a number, depending on the citation configuration) on the supposed citation's location. The example warning, that happens with this template:

> You have requested package 'novathesisFiles/glossary-xltabular', but the package provides 'glossary-xltabular'.

can be **silenced**. 

For that in the file `0-Config/5_packages.tex` add the following lines:

```
\usepackage{silence}  
\WarningFilter{latex}{You have requested package}
```
**HOWEVER, THIS IS ILL-ADVISED. USE IT AT YOUR OWN RISK**.


