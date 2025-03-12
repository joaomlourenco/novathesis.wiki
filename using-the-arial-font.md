# Configuring the NOVAthesis template to use the Arial font: _8 simple steps_

<img align="right" width="300" alt="image" src="https://github.com/user-attachments/assets/da2eb514-941b-412a-9e24-b10bd3c87cd0">

1. Start by [downloading the NOVAthesis ZIP file from the repository](https://github.com/joaomlourenco/novathesis) and expand the ZIP file.

1. Compile the template **without changing anything at all**.

2. In your text editor, change the LaTeX compiler to "LuaLaTeX" (instead of "pdfLaTeX").  Ask Google how to configure your text editor or Overleaf to use LuaLaTeX.

2. Delete the `template.pdf` file and recompile again the template, this time using LuaLaTeX, **without changing anything at all**.

2. Download the Arial font from: `https://github.com/joaomlourenco/novathesis-extras/raw/refs/heads/main/Fonts/Calibri.zip`

3. Create a folder `Fonts` as `NOVAthesisFiles/FontStyles/Fonts/`.  If you are using Overleaf, you still need to create this folder in the left pane.

4. Unzip the file and copy the files `Calibri.ttf`, `Calibrib.ttf`, `Calibrii.ttf`, and `Calibriz.ttf` to the `NOVAthesisFiles/FontStyles/Fonts/` folder.  Is you are using Overleaf, upload the four files to the `Fonts` folder.

5. Open `Config/1_novathesis.tex` and near line 140 uncomment the `\ntsetup{style/font=…}` command and change it to
```latex
\ntsetup{style/font=calibri}
```

7. Compile the tempalte and confirm that you got the main text in Arial font.

8. Now, and only now, customize the tempalte to your school, etc…
