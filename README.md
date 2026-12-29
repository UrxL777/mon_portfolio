# Portfolio d'Uriel Akpa

Le portfolio de développeur Data IA, en ligne sur https://urielak-portfolio.vercel.app

## Ce qu'il y a dedans

- `index.html` : la page entière (accueil, outils, projets, parcours, diplômes et certificats, contact).
- `assets/` : la photo, les captures des projets, les logos (`outils.js`).
- `documents/` : les certificats en PDF et la photo du certificat Simplon.

## Modifier le portfolio

Tout se trouve dans le script en bas de `index.html`, sous forme de listes :

- **ajouter un projet** : une ligne de plus dans la liste `P` (et sa capture dans `assets/`) ;
- **ajouter un certificat** : une ligne dans la liste `C` (et son PDF dans `documents/`) ;
- **ajouter une expérience ou une formation** : une ligne dans les listes passées à `acc(...)` ;
- **changer les outils qui défilent** : les listes `A` et `B` (le nom doit exister dans `assets/outils.js`) ;
- **changer le CV** : remplacer `documents/cv-uriel-akpa.pdf` (version web du CV, sans les numéros de téléphone ; la source est dans le dépôt privé mes-projets, dossier `cv/`).

Le site est hébergé sur Vercel : après fusion dans `main`, il se met à jour tout seul en une minute environ.
