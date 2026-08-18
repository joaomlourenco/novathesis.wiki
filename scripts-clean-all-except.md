# clean-all-except.sh

The template ships with the customization files of every supported school and every supported
language. Once you know which school and languages you are writing for, `clean-all-except.sh` strips
out all the rest, leaving a much smaller project.

**The script lives in the extras repository, which is where you should always get it from:**

### → **[novathesis-extras / Scripts](https://github.com/joaomlourenco/novathesis-extras/tree/main/Scripts)**

Download [`clean-all-except.sh`](https://github.com/joaomlourenco/novathesis-extras/raw/main/Scripts/clean-all-except.sh)
and run it **in the template's root folder** — the one containing `template.tex`.

## Usage

```terminal
Usage: [-f] clean-all-except.sh [-l lang1[,lang2,…]] university[/school]
               -f => remove 'original' figures from 5-Figures.
                     NOTICE that the original example chapters will not
                     compile anymore. It is rather safe to use this option
                     once you have your own document and have no need for
                     the original figures.
               -l => receives a list of languages to keep (separated by commas)…
                     all the files pertaining to other languages are removed.
       university => remove all customization files
                     except for those of the given 'university'.
                     (keeps all schools of the university)
university/school => remove all customization files
                     except for those of the given 'university/school'.
```

Keep Portuguese and English, and only the NOVA FCT customization:

```terminal
bash clean-all-except.sh -l pt,en nova/fct
```

Keep every school of the University of Minho, Portuguese only:

```terminal
bash clean-all-except.sh -l pt uminho
```

## Before you run it

* **It deletes files.** Run it on a fresh copy, or commit your work first — there is no undo.
* **Do it once, early**, when you have settled on your school and languages. Running it is not part
  of a normal workflow.
* **`-f` is one-way.** Removing the original figures means the example chapters shipped with the
  template no longer compile. Only use it once your own text has replaced them.

## Also in that folder

**[`ntcleanbib.py`](https://github.com/joaomlourenco/novathesis-extras/raw/main/Scripts/ntcleanbib.py)**
— cleans up BibTeX files exported from Mendeley or Zotero, which tend to carry fields that break the
build. It reads from a file or standard input (`-i`/`-o`), and `-k` replaces parentheses in citation
keys with underscores. See also [Cleaning up the bibliography](cleaning-the-bibliography).
