# Brick Studio — téléchargements

Éditeur 3D pour assembler des briques, créer ses propres modèles et produire des notices de montage.

**➜ [Télécharger la dernière version](https://github.com/lkuuluF24/brick-studio-releases/releases/latest)**

| Système | Fichier |
|---|---|
| Linux | `.deb` (`sudo apt install ./Brick-Studio-….deb`) ou `.AppImage` (rendre exécutable puis lancer) |
| Windows | `…-win-x64.exe` (installeur) ou `…-win-x64.zip` (portable) |
| macOS | `…-mac-arm64.dmg` (Apple Silicon) ou `…-mac-x64.dmg` (Intel) |

Au premier lancement, l'application télécharge la bibliothèque de pièces 3D [LDraw](https://library.ldraw.org) (≈ 130 Mo), une seule fois.

Les installeurs ne sont pas signés :
- **Windows** : SmartScreen → « Informations complémentaires » → « Exécuter quand même ».
- **macOS** : si l'application est dite « endommagée », lancer `xattr -cr "/Applications/Brick Studio.app"`.

Données des pièces : [LDraw](https://library.ldraw.org) (CC BY 4.0) et [Rebrickable](https://rebrickable.com).
Ce dépôt ne contient que les versions publiées.
