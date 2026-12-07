# Œil de Parent Collège by ProCampus

Plateforme de révision du post-primaire au Burkina Faso (6e, 5e, 4e et 3e, jusqu'au BEPC), avec le suivi des parents. Un produit Pro Campus, séparé de l'application du primaire (Œil de Parent, de la petite section au CM2).

**Adresse de l'application :** https://igbcenter-boop.github.io/oeil-de-parent-college/

## Les classes et les matières

| Groupe | Matières |
|---|---|
| Lettres et langues | Français, Anglais |
| Sciences | Mathématiques, Physique-chimie (4e et 3e), Sciences de la vie et de la Terre |
| Sciences humaines | Histoire-géographie |

Chaque enfant est inscrit dans une classe. Les fichiers s'appellent `matieres/<classe>-<matière>.js` (par exemple `matieres/3e-maths.js`). Une matière n'apparaît comme disponible que lorsque son fichier existe.

## Codes d'activation

Un code par classe : il ouvre toutes les matières de cette classe, sur un seul téléphone. Le code est la signature, par la clé privée de Pro Campus (la même que pour le primaire), du texte `PRODUIT|code du téléphone` :

| Classe | Produit à signer |
|---|---|
| 6e | `PC6E` |
| 5e | `PC5E` |
| 4e | `PC4E` |
| 3e | `PC3E` |

Les codes du primaire n'ouvrent pas le collège, et inversement. Le générateur de codes est un outil privé de Pro Campus : il ne doit jamais être déposé dans ce dépôt.

## Mettre à jour

Après chaque changement, changer le nom de version dans `sw.js` (`const CACHE = "oeil-college-..."`) et `APP_VERSION` dans `matieres/catalogue.js`. Les données et la mémoire hors connexion sont propres à cette application (`oeil_parent_college_v1`, caches `oeil-college-*`) : elles ne touchent pas à celles du primaire.
