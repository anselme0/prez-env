# Consignes pour les IA

- Chaque partie ajoutée ou modifiée dans la présentation doit être travaillée dans une **nouvelle branche** (ex. `partie-ecocenter`, `partie-travaux-lies`), jamais directement sur `main`.
- Ne fusionner dans `main` qu'après validation de l'utilisateur.
- Au niveau du code, ne modifier que `src/content.tex` (ne pas toucher à `presentation.tex` ni `common.tex`).
- Une branche = une partie (ou une slide) : ne pas mélanger plusieurs parties.

## Projet

- Présentation Beamer : `src/presentation.tex` (style), `src/content.tex` (slides), `src/common.tex` (titre, auteurs, date).
- Compiler depuis `src/` : `pdflatex presentation.tex` (2 passes), puis copier `presentation.pdf` à la racine.
- Images dans `assets/` (`fig9.png` extraite du papier, `schema_ecocenter.png`). La racine ne contient que `presentation.pdf` et `AGENTS.md`.
