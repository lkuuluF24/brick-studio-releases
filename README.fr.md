# Brick Studio

[English](README.md) · **Français** · [Español](README.es.md)

Éditeur 3D pour assembler des briques, créer ses propres modèles et en tirer une notice de
montage et la liste des pièces à commander. Fonctionne sous Linux, Windows et macOS, en
français, en anglais et en espagnol.

**➜ [Télécharger la dernière version](https://github.com/lkuuluF24/brick-studio-releases/releases/latest)**

![Brick Studio : bibliothèque de pièces, scène 3D, plan de montage et inventaire](docs/fr/editor.png)

## Installation

| Système | Fichier |
|---|---|
| Linux | `…-linux-amd64.deb` (`sudo apt install ./Brick-Studio-….deb`) ou `…-linux-x86_64.AppImage` (rendre exécutable puis lancer) |
| Windows | `…-win-x64.exe` (installeur) ou `…-win-x64.zip` (version portable) |
| macOS | `…-mac-arm64.dmg` (Apple Silicon) ou `…-mac-x64.dmg` (Intel) |

Au premier lancement, l'application télécharge la bibliothèque de pièces 3D
[LDraw](https://library.ldraw.org) (≈ 130 Mo, sans compte ni clé), une seule fois. Ensuite,
elle fonctionne sans connexion.

**Mises à jour** (à partir de la version 0.1.9) : au démarrage, l'application vérifie s'il
existe une version plus récente et l'annonce ; **À propos** montre l'état et un bouton de mise
à jour. Avec l'installeur Windows et l'AppImage Linux, la nouvelle version est téléchargée puis
installée au redémarrage ; sous macOS, avec le paquet `.deb` ou le zip, le bouton ouvre la page
de téléchargement.

Les installeurs ne sont pas signés :
- **Windows** : SmartScreen → « Informations complémentaires » → « Exécuter quand même ».
- **macOS** : si l'application est dite « endommagée », lancer
  `xattr -cr "/Applications/Brick Studio.app"` puis l'ouvrir.

## Fonctionnement

L'écran a trois zones : la **bibliothèque** de pièces et la palette de couleurs à gauche, la
**scène 3D** au centre, le **plan de montage** et l'**inventaire** à droite. Le menu
**Brick Studio ▾**, en haut à gauche, regroupe Nouveau, Ouvrir, Enregistrer, la notice, le
plein écran, la **langue** (FR / EN / ES) et « À propos » (version installée, lien vers les
nouvelles versions).

### Choisir et poser une pièce

- La bibliothèque contient plus de 20 000 pièces, rangées par familles : briques, plates,
  tuiles, briques inclinées, Technic… Dans chaque famille, les pièces classiques sont triées
  par taille (1×1, 1×2, 1×3…), puis viennent les variantes. Les pièces imprimées sont
  masquées par défaut (case « imprimées »).
- La recherche accepte un numéro de pièce (`3001`), un nom (`brick 2 x 4`) ou un mot-clé.
- Choisissez une couleur dans la palette : « existantes » ne montre que les couleurs dans
  lesquelles la pièce est réellement produite. Les couleurs que vous utilisez passent en
  tête de la palette ; à l'ouverture d'un modèle, ses couleurs y sont rangées de la plus
  utilisée à la moins utilisée.
- Cliquez sur une pièce : elle suit la souris, en transparence, calée sur les tenons.
  Visez le **dessus** d'une pièce pour l'emboîter dessus, le **dessous** pour l'accrocher
  en dessous, un **côté** pour la poser à côté. Clic = poser (autant de fois que voulu) ;
  `R` = tourner de 90° ; `Échap` ou clic droit = arrêter. Une pièce rouge ne peut pas être
  posée à cet endroit.
- La pièce s'emboîte sur les **vrais tenons** de la pièce visée, même quand celle-ci est
  tournée (tenue par un axe), décalée d'un demi-tenon (plate « jumper ») ou a des tenons sur
  le côté : la nouvelle pièce se couche alors dessus, et `R` la fait tourner autour du tenon.
- Un clic sur la palette **recolore** la sélection. La pipette (à gauche de « Couleur »,
  touche `I` ou `Alt+clic` sur une pièce) reprend la couleur d'une pièce.
- ☆ à côté d'une pièce l'ajoute à vos **favoris** : « ★ Favoris » et « Récentes » sont en
  tête de la liste des familles.
- **Remplacer** (ou `Alt+clic` dans la bibliothèque) remplace les pièces sélectionnées par la
  prochaine pièce choisie, sans les déplacer.
- Ou faites **glisser** une pièce de la liste jusqu'à la scène : elle est posée au
  relâchement (relâchée ailleurs, rien n'est posé).
- Faites glisser dans le vide pour tourner la vue, molette pour zoomer.
- `F` bascule la pièce de 90° vers l'avant (`Maj+F` : sur le côté ; deux fois : à l'envers).
  Sans pose en cours, `F` bascule la sélection sur place.

### Travailler dessous : sol et vue retournée

- Le sol n'est qu'un repère : il ne bloque rien, on peut donc accrocher des pièces sous le
  modèle, même en dessous de la hauteur 0. Sa grille s'agrandit avec le modèle. Vu d'en
  dessous, il devient presque transparent.
- **Retourner** (en haut à droite de la scène) fait passer la caméra sous le modèle, tête en
  bas, comme si vous le retourniez dans la main ; les pièces ne bougent pas. Visez le dessous
  d'une pièce pour y accrocher une pièce. Un second clic remet la vue à l'endroit.
- **Au sol** repose le modèle au sol : son point le plus bas revient à la hauteur 0.

### Technic : axes, pins et trous

![Un axe traverse deux briques Technic, un engrenage à son bout ; un second axe porte un connecteur d'angle enfoncé à son extrémité](docs/fr/technic.png)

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
  22,5° (trou rond) ou 90° (axe dans un trou en croix). Ou **faites glisser l'anneau orange** :
  la sélection tourne en direct, par pas de 5° (1° avec `Maj`, 90° pour un axe dans un trou en
  croix) ; relâcher valide, `Échap` annule. Un anneau rouge signale une collision.
- **Les engrenages s'entraînent** : tourner une pièce autour de son axe fait tourner les
  engrenages droits dont les dents sont en prise avec les siens, en sens inverse et dans le
  rapport des dents, avec leur groupe ou les pièces calées sur le même axe en croix, de proche
  en proche. Si un engrenage entraîné est tenu par le reste du modèle (axe calé dans une
  poutre…), la rotation est refusée. Les engrenages dont le trou en croix est dessiné en quatre
  quarts (16 dents) s'enfilent désormais sur les axes.

### Barres, clips et charnières

- Une **barre** (barre, poignée de plaque, antenne…) amenée sur un **clip** s'y prend, centrée,
  puis coulisse dans le clip ; un clip amené sur une barre s'y enfile. Une barre entre aussi
  dans un tenon creux, dans le tube sous une plate 1 × 2 ou dans une main de figurine.
- **Charnières** : le doigt simple d'une charnière à clic se loge entre les deux doigts de
  l'autre moitié ; les plaques à charnière classiques s'assemblent 2 doigts dans 3.
- Une pièce tenue par une barre ou une charnière tourne autour, comme sur un axe Technic
  (`R` ou l'anneau orange).

### Sélectionner, déplacer, grouper

- Clic = sélectionner une pièce ; `Ctrl+clic` en ajoute ou en retire ; `Ctrl+A` = tout.
- `Maj`+glisser dans le vide trace un **cadre de sélection** (`Ctrl` en plus : ajoute à la
  sélection). `C` ou un double-clic sélectionne **tout ce qui est relié** à la sélection
  (pièces réellement emboîtées, pas seulement posées côte à côte).
- `Ctrl+C` / `Ctrl+X` / `Ctrl+V` : copier / couper / coller ; les pièces collées gardent leur
  disposition et suivent la souris.
- **Miroir** (`S`) : pose une copie symétrique de la sélection ; `Maj+S` la retourne sur place.
  Les pièces qui existent en version gauche et droite (ailes, pentes) sont remplacées par leur
  pendant.
- Glisser une pièce sélectionnée la déplace avec le reste de la sélection ; flèches du clavier
  = décalage d'un tenon, `Page↑` / `Page↓` = une plaque plus haut / plus bas ; `D` =
  dupliquer ; `Suppr` = supprimer.
- `Ctrl+G` **groupe** la sélection : le groupe se sélectionne, se déplace et tourne d'un bloc.
  `Ctrl+Maj+G` dégroupe.
- `Ctrl+Z` / `Ctrl+Y` : annuler / rétablir. Le bouton ▾ à côté liste l'**historique** de vos
  actions : un clic sur l'une d'elles revient à ce moment (et on peut revenir en avant).

### Plan de montage et notice

![Une page de la notice : pièces de l'étape, nouvelles pièces entourées](docs/fr/instructions.png)

- Chaque pièce posée appartient à l'**étape** en cours. Le panneau de droite liste les
  étapes : « + Étape » en ajoute une, les flèches passent de l'une à l'autre, et vous pouvez
  déplacer la sélection vers une autre étape.
- **Redécouper les étapes** : sélectionnez des pièces puis « Sélection → nouvelle étape
  suivante » (touche `E`) : une étape est créée juste après l'étape active, les pièces y
  passent et les étapes suivantes sont décalées. Vous restez sur l'étape active, ce qui permet
  d'enchaîner : idéal pour reprendre un modèle découpé en trop peu d'étapes.
- Le bouton **Notice** produit la notice de montage : une couverture, puis une page par étape
  avec l'encadré des pièces à ajouter (miniatures et quantités) et la vue du modèle où les
  nouvelles pièces sont entourées, puis l'inventaire complet. **PDF / Imprimer** l'exporte.
- **📷 Angle** (outils de l'étape active) garde la vue 3D actuelle comme angle de la notice pour
  cette étape et les suivantes ; le 📷 de la liste ramène la vue 3D à cet angle.
- **Sous-assemblage** : cochez-le sur des étapes qui se suivent, et la notice les dessine dans
  un encadré numéroté (« construis d'abord ceci ») sur la page de l'étape où le sous-ensemble
  est posé.
- **Retourner le modèle** : cochez-le sur une étape, et la notice affiche sur sa page le
  pictogramme « retourner le modèle », puis montre le modèle retourné à partir de cette étape
  (jusqu'à la prochaine étape cochée, qui le remet à l'endroit).

### Inventaire et commandes

- L'inventaire compte les pièces par référence et par couleur, avec la référence d'élément
  quand elle existe.
- Exports : **CSV**, liste **Rebrickable** et **BrickLink XML**, à importer sur ces sites
  pour retrouver ou commander les pièces. **Copier → BrickLink** copie la wanted list et ouvre
  la page d'import de BrickLink : il ne reste qu'à coller.
- Les pièces ou couleurs sans correspondance sur ces sites sont marquées ⚠ dans l'inventaire
  (elles sont exportées sous leur numéro LDraw, à vérifier sur le site).

### Fichiers

Les modèles s'enregistrent au format LDraw `.mpd`, lisible par les autres logiciels LDraw
(LDCad, LeoCAD, Stud.io…). Le nom donné au fichier devient le nom du modèle (titre de la
notice, nom du PDF). **Ouvrir** relit un `.mpd` ou un `.ldr`.

Les noms des pièces et des couleurs viennent des catalogues LDraw et Rebrickable, qui sont en
anglais : ils restent en anglais quelle que soit la langue de l'application.

## Raccourcis

| Touche | Action |
|---|---|
| `Ctrl+N` / `Ctrl+O` / `Ctrl+S` | nouveau / ouvrir / enregistrer |
| `R` / `Maj+R` | tourner (90°, ou autour de l'axe Technic) / sens inverse, trou suivant |
| `F` / `Maj+F` | basculer de 90° vers l'avant / sur le côté |
| `Échap`, clic droit | arrêter la pose, tout désélectionner |
| `Ctrl+clic` | ajouter / retirer de la sélection |
| `Maj`+glisser | cadre de sélection |
| `C`, double-clic | sélectionner tout ce qui est relié |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | copier / couper / coller |
| `S` / `Maj+S` | copie miroir / miroir sur place |
| `I`, `Alt+clic` | pipette (reprendre la couleur d'une pièce) |
| `Ctrl+A` | tout sélectionner |
| `M` | déplacer la sélection (elle suit la souris) |
| flèches | décaler la sélection d'un tenon |
| `Page↑` / `Page↓` | monter / descendre la sélection d'une plaque |
| `D`, `Ctrl+D` | dupliquer la sélection |
| `Suppr` | supprimer la sélection |
| `E` | pousser la sélection dans une nouvelle étape suivante |
| `Ctrl+G` / `Ctrl+Maj+G` | grouper / dégrouper |
| `Ctrl+Z` / `Ctrl+Y` (ou `Ctrl+Maj+Z`) | annuler / rétablir |
| `F11` | plein écran |

## Données

- Pièces 3D : bibliothèque [LDraw](https://library.ldraw.org) (CC BY 4.0).
- Catégories, couleurs et références : [Rebrickable](https://rebrickable.com).

Ce dépôt ne contient que les versions publiées de l'application.
