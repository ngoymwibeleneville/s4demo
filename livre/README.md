# Livre — Bonnes pratiques de développement de packages R

Manuscrit complet en deux formats sources :

- `livre-bonnes-pratiques-R.Rmd` : version R Markdown (RStudio, bookdown ou rmarkdown) ;
- `livre-bonnes-pratiques-R.tex` : version LaTeX avec classe `book` (chapitres, table des matières, en-têtes) ;
- `livre-bonnes-pratiques-R.pdf` : version PDF générée par script (page de titre, sommaire, chapitres, blocs de code, pagination).

## Contenu

15 chapitres : anatomie d'un package, DESCRIPTION, roxygen2, NAMESPACE, devtools, usethis, styler, lintr, goodpractice, covr, testthat, R CMD check et intégration continue, vignettes et pkgdown, publication CRAN et maintenance — plus 4 annexes (étude de cas `tempconvert`, références des fonctions et arguments) et une bibliographie.

## Compiler le PDF LaTeX

Prérequis : une distribution LaTeX avec XeLaTeX ou LuaLaTeX (recommandé pour l'UTF-8), les paquets `fancyvrb`, `enumitem`, `titlesec`, `fancyhdr`, `hyperref`, `polyglossia`.

```bash
xelatex livre-bonnes-pratiques-R.tex
xelatex livre-bonnes-pratiques-R.tex
```

La double compilation génère la table des matières. Sous RStudio : ouvrir le `.tex` et utiliser *Knit as PDF* avec le moteur XeLaTeX.

## Rendre le Rmd

Ouvrir `livre-bonnes-pratiques-R.Rmd` dans RStudio puis *Knit* vers PDF (XeLaTeX) ou HTML. Pour une édition de type livre avec chapitres numérotés, configurer `bookdown::pdf_book` avec un fichier `_bookdown.yml`.

## Pagination

Le nombre de pages exact (cible : 180 pages) dépend de la mise en page à la compilation ; il peut être ajusté via la taille de police, les marges et l'interlignage dans le préambule du `.tex`.
