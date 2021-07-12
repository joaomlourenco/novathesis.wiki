Instantiating for UMinho Escola de Engenharia on Overleaf

0 - Upload the template to your overlaf account (the zip template)

1 - In "Config/1_novathesis.tex" add/uncomment  
\ntsetup{school=uminho/ee}

2 - Setup **NewsGotT font**  
Download from: [https://github.com/joaomlourenco/novathesis-extras/raw/main/Fonts/NewsGotT.zip](https://github.com/joaomlourenco/novathesis-extras/raw/main/Fonts/NewsGotT.zip)  
Create the Folder "NOVAthesisFiles/FontStyles/**Fonts**/" and upload the ttf files there.

3 - Change the compiler to XeLaTeX
Open the template, goto the overleaf menu and change compiler to XeLaTeX

If you want tp disabel warning like
"_You have requested package 'NOVAthesisFiles/glossary-xltabular', but the package provides 'glossary-xltabular'._"  
Edit "novathesis.cls" and after "SOME ESSENTIAL PACKAGES" add:  
\usepackage{silence}  
\WarningFilter{latex}{You have requested package}  


