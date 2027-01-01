# Horizon

Launcher alternatif BlablaFantasy/Retro Blablaland.
Attention: Ce projet est indépendant. Il n'est ni affilié à BlablaFantasy, ni à Blablaland/Niveau99, ni à quelconque rétro.

## Installer

| Système | Téléchargement | Mises à jour |
| --- | --- | --- |
| Windows | **[Horizon-Setup.exe](https://github.com/Voltingg/horizon/releases/latest/download/Horizon-Setup.exe)** | automatiques |
| Mac à puce Apple (M1 et suivants) | **[Horizon-Mac.dmg](https://github.com/Voltingg/horizon/releases/latest/download/Horizon-Mac.dmg)** | automatiques |
| Mac à processeur Intel | **[Horizon-Mac-Intel.dmg](https://github.com/Voltingg/horizon/releases/latest/download/Horizon-Mac-Intel.dmg)** | automatiques |
| Linux (toutes distributions) | **[Horizon.AppImage](https://github.com/Voltingg/horizon/releases/latest/download/Horizon.AppImage)** | automatiques |
| Linux (Debian, Ubuntu) | **[Horizon.deb](https://github.com/Voltingg/horizon/releases/latest/download/Horizon.deb)** | automatiques, avec votre mot de passe |

Les versions précédentes et leurs notes sont dans les [releases](https://github.com/Voltingg/horizon/releases).

### Windows

Lancer le fichier téléchargé : l'installation se fait pour l'utilisateur, sans droits administrateur. Windows peut afficher un avertissement, [voir plus bas](#-windows-a-protégé-votre-ordinateur-).

### Mac

macOS 13 ou plus récent, ou macOS 12 (Monterey) sur un Mac Intel. Pour savoir quel fichier prendre : menu Pomme > À propos de ce Mac, ligne « Puce » (Apple) ou « Processeur » (Intel).

1. Ouvrir le fichier téléchargé et glisser Horizon dans le dossier **Applications** (les mises à jour automatiques en ont besoin).
2. Lancer Horizon : macOS refuse de l'ouvrir, car il ne peut pas vérifier son auteur. Fermer ce message.
3. Ouvrir **Réglages Système > Confidentialité et sécurité**, descendre jusqu'à Horizon et cliquer sur **Ouvrir quand même**.

Sous macOS 12 : clic droit sur Horizon > **Ouvrir**, puis encore **Ouvrir**, à la place des étapes 2 et 3.

C'est à faire une seule fois : les mises à jour s'installent ensuite toutes seules, sans avertissement. La raison est la même que sous Windows : la signature reconnue par Apple est payante.

### Linux

Merci à Maxwell pour la version Linux !

AppImage : rendre le fichier exécutable (clic droit > Propriétés, ou `chmod +x Horizon.AppImage`), puis le lancer. Sur Ubuntu, il faut parfois installer `libfuse2` (`libfuse2t64` depuis Ubuntu 24.04).

.deb : `sudo apt install ./Horizon.deb`

Sous Wayland, Horizon passe par XWayland, présent sur presque toutes les distributions.

## « Windows a protégé votre ordinateur »

Au premier lancement de l'installeur, Windows SmartScreen peut afficher un écran bleu « Windows a protégé votre ordinateur ». Pour continuer :

1. Cliquer sur **Informations complémentaires** (sous le texte).
2. Vérifier que l'application s'appelle bien `Horizon-Setup.exe` (l'éditeur affiché est « Éditeur inconnu » : c'est normal, voir plus bas).
3. Cliquer sur **Exécuter quand même**.

Si le navigateur bloque le téléchargement (Edge : « n'est pas fréquemment téléchargé »), ouvrir le menu `...` du téléchargement, puis **Conserver**, puis **Afficher plus** et **Conserver quand même**.

### Pourquoi cet avertissement ?

SmartScreen ne dit pas qu'Horizon est dangereux : il dit qu'il ne le connaît pas. Windows juge un programme sur deux choses :

- **Sa signature numérique.** Pour qu'un programme soit « reconnu », son auteur doit acheter un certificat de signature de code auprès d'une autorité reconnue par Microsoft, après vérification de son identité. Ces certificats coûtent plusieurs centaines d'euros par an (et la version qui supprime l'avertissement immédiatement, dite « EV », encore plus, avec une clé matérielle). Pour un launcher gratuit, fait sur du temps libre, ce n'est pas raisonnable.
- **Sa réputation.** Sans signature, SmartScreen attend qu'un grand nombre de personnes aient téléchargé et lancé le fichier sans problème. Chaque nouvelle version repart de zéro, donc l'avertissement revient régulièrement.

Les mises à jour automatiques, elles, s'installent sans cet écran.

Horizon est publié uniquement ici, sur ce dépôt. Ne téléchargez pas d'installeur venant d'ailleurs.
