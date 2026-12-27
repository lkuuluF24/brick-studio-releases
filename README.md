# Brick Studio

Éditeur 3D pour assembler des briques, créer ses propres modèles et en tirer une notice de
montage et la liste des pièces à commander. Fonctionne sous Linux, Windows et macOS.

**➜ [Télécharger la dernière version](https://github.com/lkuuluF24/brick-studio-releases/releases/latest)**

![Brick Studio : bibliothèque de pièces, scène 3D, plan de montage et inventaire](docs/editeur.png)

## Installation

| Système | Fichier |
|---|---|
| Linux | `…-linux-amd64.deb` (`sudo apt install ./Brick-Studio-….deb`) ou `…-linux-x86_64.AppImage` (rendre exécutable puis lancer) |
| Windows | `…-win-x64.exe` (installeur) ou `…-win-x64.zip` (version portable) |
| macOS | `…-mac-arm64.dmg` (Apple Silicon) ou `…-mac-x64.dmg` (Intel) |

Au premier lancement, l'application télécharge la bibliothèque de pièces 3D
[LDraw](https://library.ldraw.org) (≈ 130 Mo, sans compte ni clé), une seule fois. Ensuite,
elle fonctionne sans connexion.

Les installeurs ne sont pas signés :
- **Windows** : SmartScreen → « Informations complémentaires » → « Exécuter quand même ».
- **macOS** : si l'application est dite « endommagée », lancer
  `xattr -cr "/Applications/Brick Studio.app"` puis l'ouvrir.

## Fonctionnement

L'écran a trois zones : la **bibliothèque** de pièces et la palette de couleurs à gauche, la
**scène 3D** au centre, le **plan de montage** et l'**inventaire** à droite.

### Choisir et poser une pièce

- La bibliothèque contient plus de 20 000 pièces, rangées par familles : briques, plates,
  tuiles, briques inclinées, Technic… Dans chaque famille, les pièces classiques sont triées
  par taille (1×1, 1×2, 1×3…), puis viennent les variantes. Les pièces imprimées sont
  masquées par défaut (case « imprimées »).
- La recherche accepte un numéro de pièce (`3001`), un nom (`brick 2 x 4`) ou un mot-clé.
- Choisissez une couleur dans la palette : « existantes » ne montre que les couleurs dans
  lesquelles la pièce est réellement produite.
- Cliquez sur une pièce : elle suit la souris, en transparence, calée sur les tenons.
  Visez le **dessus** d'une pièce pour l'emboîter dessus, le **dessous** pour l'accrocher
  en dessous, un **côté** pour la poser à côté. Clic = poser ; `R` = tourner de 90° ;
  `Échap` ou clic droit = arrêter. Une pièce rouge ne peut pas être posée à cet endroit.
- Faites glisser dans le vide pour tourner la vue, molette pour zoomer.

### Technic : axes, pins et trous

![Un axe traverse deux briques Technic, un engrenage à son bout ; un second axe porte un connecteur d'angle enfoncé à son extrémité](docs/technic.png)

- Un **axe** ou un **pin** amené près d'un trou s'aligne et s'y enfonce ; une pièce à trou
  (engrenage, poutre, connecteur, moyeu) amenée sur un axe s'y enfile. Un axe entre dans un
  trou rond ou en croix, un pin seulement dans un trou rond.
- Une fois emboîtée, la pièce **coulisse le long de l'axe** en suivant la souris, par pas d'un
  demi-tenon. `R` la fait tourner autour de l'axe, `Maj+R` passe au trou suivant de la
  pièce (connecteur à plusieurs trous, par exemple).
- Les collisions sont calculées sur la forme réelle des pièces : un axe peut traverser un trou
  ouvert des deux côtés (brique Technic, engrenage), mais il s'arrête au fond d'un trou fermé
  (bout d'un connecteur, trou borgne). Les déplacements au clavier et les rotations qui
  feraient entrer une pièce dans une autre sont refusés.
- Une pièce posée tenue par un axe ou un pin (ici le connecteur rouge) peut ensuite **tourner
  autour de cet axe**, affiché en orange : sélectionnez-la puis `R` / `Maj+R`, par pas de
  22,5° (trou rond) ou 90° (axe dans un trou en croix).

### Sélectionner, déplacer, grouper

- Clic = sélectionner une pièce ; `Ctrl+clic` en ajoute ou en retire ; `Ctrl+A` = tout.
- Glisser une pièce sélectionnée la déplace avec le reste de la sélection ; flèches du clavier
  = décalage d'un tenon, `Page↑` / `Page↓` = une plaque plus haut / plus bas ; `D` =
  dupliquer ; `Suppr` = supprimer.
- `Ctrl+G` **groupe** la sélection : le groupe se sélectionne, se déplace et tourne d'un bloc.
  `Ctrl+Maj+G` dégroupe.
- `Ctrl+Z` / `Ctrl+Y` : annuler / rétablir.

### Plan de montage et notice

![Une page de la notice : pièces de l'étape, nouvelles pièces entourées](docs/notice.png)

- Chaque pièce posée appartient à l'**étape** en cours. Le panneau de droite liste les
  étapes : « + Étape » en ajoute une, les flèches passent de l'une à l'autre, et vous pouvez
  déplacer la sélection vers une autre étape.
- Le bouton **Notice** produit la notice de montage : une couverture, puis une page par étape
  avec l'encadré des pièces à ajouter (miniatures et quantités) et la vue du modèle où les
  nouvelles pièces sont entourées, puis l'inventaire complet. **PDF / Imprimer** l'exporte.

### Inventaire et commandes

- L'inventaire compte les pièces par référence et par couleur, avec la référence d'élément
  quand elle existe.
- Exports : **CSV**, liste **Rebrickable** et **BrickLink XML**, à importer sur ces sites
  pour retrouver ou commander les pièces.

### Fichiers

Les modèles s'enregistrent au format LDraw `.mpd`, lisible par les autres logiciels LDraw
(LDCad, LeoCAD, Stud.io…). **Ouvrir** relit un `.mpd` ou un `.ldr`.

## Raccourcis

| Touche | Action |
|---|---|
| `R` / `Maj+R` | tourner (90°, ou autour de l'axe Technic) / sens inverse, trou suivant |
| `Échap`, clic droit | arrêter la pose, tout désélectionner |
| `Ctrl+clic` | ajouter / retirer de la sélection |
| `Ctrl+A` | tout sélectionner |
| `M` | déplacer la sélection (elle suit la souris) |
| flèches | décaler la sélection d'un tenon |
| `Page↑` / `Page↓` | monter / descendre la sélection d'une plaque |
| `D`, `Ctrl+D` | dupliquer la sélection |
| `Suppr` | supprimer la sélection |
| `Ctrl+G` / `Ctrl+Maj+G` | grouper / dégrouper |
| `Ctrl+Z` / `Ctrl+Y` (ou `Ctrl+Maj+Z`) | annuler / rétablir |

## Données

- Pièces 3D : bibliothèque [LDraw](https://library.ldraw.org) (CC BY 4.0).
- Catégories, couleurs et références : [Rebrickable](https://rebrickable.com).

Ce dépôt ne contient que les versions publiées de l'application.
