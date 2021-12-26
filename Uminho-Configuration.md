# _7 Steps_ for configuring UM template
The NOVAthesis template has support for all the schools of the University of Minho and has all the customization needed for every School. In future editions of this wiki, images will be added for more clarity.

**As a rule of thumb, you first should download the ZIP file and try a first compilation _without changing anything at all_.** Note that, in a local installation, you might have to install extra packages. In Overleaf, you can **just upload the ZIP file** and try the first compilation, just to check if everything is OK.

**AFTER THAT TRY NOT TO COMPILE THE DOCUMENT BEFORE THE FOLLOWING STEPS**. Some users are not that familiarized with _debugging_ and for the untrained eye, it can confuse and, in a hurry, can cause also some anxiety. 

**Firstly**, get sure that you've followed the steps in [[https://github.com/joaomlourenco/novathesis#readme]]. It provides instructions for a local configuration, or if you want a Cloud service as _Overleaf_.

**Secondly**, the UM Formatting Standards require to you use the `NewsGotT` font. The 3 font files are provided in the official UM [Dissertation/Thesis Format](https://alunos.uminho.pt/PT/estudantes/Paginas/InfoUteisFormatacao.aspx) in the ZIP file under _Support Files (Covers and Fonts)_. Note that, @joaolourenco provides the fonts in [https://github.com/joaomlourenco/novathesis-extras/raw/main/Fonts/NewsGotT.zip](https://github.com/joaomlourenco/novathesis-extras/raw/main/Fonts/NewsGotT.zip) where you can also download the font files. **The reason for this is that the fonts have a specific file name** and if **_UM changes the font file name it will break compatibility_**. If you want to use the fonts from the official channel you have to check if the file names are as the following:
- `n015002t.ttf` for **NewsGotTLig Regular**
- `n015003t.ttf` for **NewsGotT Regular**
- `n015006t.tff` for **NewsGotT Bold**

**Thirdly**, you have to set up the correct folder structure within the template, that is, you have to create the folder `Fonts` under the directory `NOVAthesisFiles/FontStyles/`, i.e., you have to create
```
 NOVAthesisFiles/FontStyles/Fonts/
```
Then, **you copy the _TrueType_ (`ttf`) files to the `Fonts` folder**.

**Fourthly**, given that the font files are proprietary, you have to use either _XeLaTeX_ or _LuaLaTeX_ compiler. **DO NOT USE `pdfLatex` COMPILER/ENGINE TO COMPILE THE DOCUMENT**. It will give an error. **AND IF YOU DO, BY MISTAKE, THE `n015002t.ttf`, `n015003t.ttf` AND `n015006t.tff` NAMES WILL APPEAR IN THE FIRST 3 ERROR MESSAGES OR AT LEAST THE FIRST ONES. _THE BETTER WAY IS TO CHECK IF THE FILE NAMES APPEAR IN THE ERROR_**. Then, after you accidentally compiled with `pdfLatex`, you should change the engine/compiler to _XeLaTeX_ or _LuaLaTeX_. 



**The last step**, before you compile the document, you must set your school or institute **and** the copyright statement. In the `Config` folder (where you SHOULD configure ALL your template) you have the file for template-wise configuration, that is `1_novathesis.tex`. For school configuration, search for the line:
```
%% \ntsetup{school=uminho/ee}
```
This line is commented. For the School of Engineering just uncomment it. For the other Schools, you have to change it according to the list below.

- `uminho/ea` - School of Architecture
- `uminho/ec` - School of Science
- `uminho/ed` - School of Law
- `uminho/ee` - Schools of Engineering
- `uminho/eeg` - School of Economics and Management
- `uminho/em` - School of Medicine
- `uminho/ep` - School of Psychology
- `uminho/ese` - School of Nursing
- `uminho/ics` - Institute of Social Sciences
- `uminho/ie` - Institute of Education
- `uminho/ilch` - Institute of Arts and Humanities. **Note that _Law No. 108/88, of September 24 (Law of University Autonomy)_  of 2020 change institute denomination to _School of Arts and Humanities (ELACH)_** THIS IS TO BE CORRECTED. 
- `uminho/i3b` -  Institute on Biomaterials, Biodegradables and Biomimetics

Now **you must change the copyright statement**. Search for the line below, uncomment and customize it. (Note that the commented line has this default swapped `sa` and `nc` correct order, at the time of this wiki edition. The correct default is as it is below).
```
\ntsetup{copyrightmodifier=by-nc-sa}
```
**_NOTE: In the most recent versions, the School-specific configurations, such as this one, were moved to separate files. For uminho this file is `Config/9_uminho.tex`._**

The above is the default. The other options are, as described in the [Order RT-31-2019](https://alunos.uminho.pt/PT/estudantes/Formataes/1_Despacho_RT-31_2019.pdf) (where you can consult their meaning):
- `by`
- `by-sa`
- `by-nd`
- `by-nc`
- `by-nc-sa`
- `by-nc-nd`

**Now you can compile the document again, and everything should be OK**. The following steps are to change the type of document (PhD or MSc), and the English and the Portuguese titles, and so on. This configuration can be found in the `Config` folder from the `2_biblatex.tex` file onwards. Note that there are still some configurations in the `1_novathesis.tex`, like the document language. The other configurations in `1_novathesis.tex` you can change accordingly to your needs

# One last remark
In overleaf **Warnings** (in orange) can be ignored. **Underfull** and **Overfull** box warnings (in blue) can also be ignored, but there are some caveats: to put it simply, something in your document crosses the boundaries of a box or has to be stretched too much to fit that box.  Usually can be ignored, if the final result of the document pleases you. Sometimes you have to address the issue like it is something that has stepped out of the margin (something in a typewriter font, like URLs, or too many words with slashes (one/two/three/four) or a table is too big, etc. **BUT DON'T WORRY** they are not errors, it's just a way that TeX has to say that something “doesn't fit nicely”. For more on this, check [Understanding underfull and overfull box warnings](https://www.overleaf.com/learn/how-to/Understanding_underfull_and_overfull_box_warnings) and [Overfull/Underfull \hbox warnings when compiling the document](https://tex.stackexchange.com/questions/69759/overfull-underfull-hbox-warnings-when-compiling-the-document). Also, **as a rule of thumb, you shouldn't try to silence warnings**, because sometimes you have to fix them instead of ignoring them. An example of this is a not found citation from BibLatex - the document compiles without errors, but a warning appears saying that some cite key was not found. The resulting document has question marks (or the key name instead of a number, depending on the citation configuration) on the supposed citation's location. The example warning, that happens with this template:

> You have requested package 'NOVAthesisFiles/glossary-xltabular', but the package provides 'glossary-xltabular'.

can be **silenced**. 

For that in the file `Config/7_packages.tex` add the following lines:

```
\usepackage{silence}  
\WarningFilter{latex}{You have requested package}
```
**HOWEVER, THIS IS ILL-ADVISED. USE IT AT YOUR OWN RISK**.


