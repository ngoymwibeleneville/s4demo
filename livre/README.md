# Livre — Bonnes pratiques de développement de packages R

Manuscrit en trois formats :

- `livre-bonnes-pratiques-R.Rmd` : version R Markdown (RStudio, bookdown ou rmarkdown), avec `fontsize=12pt` pour le PDF via Pandoc ;
- `livre-bonnes-pratiques-R.tex` : version LaTeX avec classe `book` en **12 pt** (chapitres, table des matières, en-têtes) ;
- `livre-bonnes-pratiques-R.pdf` : version PDF générée par script pour lecture rapide ; la référence pour une édition professionnelle reste le `.tex` compilé avec XeLaTeX ou LuaLaTeX.

## Structure

11 chapitres numérotés :

1. Introduction et anatomie des packages R
2. Le fichier DESCRIPTION
3. Documentation et namespace avec roxygen2
4. Cycle de développement avec devtools et usethis
5. Formatage et analyse statique avec styler et lintr
6. Audit et couverture avec goodpractice et covr
7. Tests unitaires et avancés avec testthat
8. R CMD check et intégration continue
9. Documentation pkgdown et gestion des données
10. API stable et dépendances
11. Publication, maintenance et release

Annexes non numérotées : étude de cas `tempconvert`, références des fonctions et arguments, conclusion et bibliographie.

## Compiler le PDF LaTeX

Prérequis : une distribution LaTeX avec XeLaTeX ou LuaLaTeX (recommandé pour l'UTF-8), les paquets `fancyvrb`, `enumitem`, `titlesec`, `fancyhdr`, `hyperref`, `polyglossia`.

```bash
xelatex livre-bonnes-pratiques-R.tex
xelatex livre-bonnes-pratiques-R.tex
```

La double compilation génère la table des matières. Sous RStudio : ouvrir le `.tex` et utiliser *Knit as PDF* avec le moteur XeLaTeX.

## Rendre le Rmd

Ouvrir `livre-bonnes-pratiques-R.Rmd` dans RStudio puis *Knit* vers PDF (XeLaTeX) ou HTML. Le YAML demande `fontsize=12pt` via Pandoc.

## Pagination

Le nombre de pages exact dépend de la distribution LaTeX et de la mise en page. Le document est configuré en 12 pt ; pour ajuster le volume, modifier `\linespread{...}`, la taille de police ou les marges dans le préambule du `.tex`, puis recompiler.
