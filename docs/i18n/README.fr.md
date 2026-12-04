<p align="center">
  <img src="../../docs/capa.webp" alt="Safelayer Creatives©" width="100%">
</p>

<p align="center">
  <a href="https://github.com/sfl-creatives/atualizacoes/releases/latest"><img alt="Version" src="https://img.shields.io/github/v/release/sfl-creatives/atualizacoes?label=version&style=flat-square&color=c6ff00&labelColor=0b0b0c"></a>
  <a href="https://github.com/sfl-creatives/atualizacoes/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/sfl-creatives/atualizacoes/total?label=downloads&style=flat-square&labelColor=0b0b0c"></a>
  <img alt="Windows 10 | 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-informational?style=flat-square&labelColor=0b0b0c">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-AppImage%20%7C%20.deb-informational?style=flat-square&labelColor=0b0b0c">
  <img alt="macOS beta" src="https://img.shields.io/badge/macOS-beta-informational?style=flat-square&labelColor=0b0b0c">
  <img alt="Free" src="https://img.shields.io/badge/price-free-8b5cf6?style=flat-square&labelColor=0b0b0c">
</p>

<p align="center">
  <a href="README.en.md">English</a> | <a href="README.ja.md">日本語</a> | <a href="README.zh-CN.md">简体中文</a> | <a href="README.zh-TW.md">繁體中文</a> | <a href="README.ko.md">한국어</a> | <a href="README.es.md">Español</a> | <b>Français</b> | <a href="README.it.md">Italiano</a> | <a href="README.vi.md">Tiếng Việt</a> | <a href="../../README.md">Português</a> | <a href="README.th.md">ไทย</a> | <a href="README.tr.md">Türkçe</a>
</p>

# Bienvenue sur le dépôt de Safelayer Creatives©

<details>
<summary><b>Sommaire</b></summary>

- [Ce que contient ce dépôt](#ce-que-contient-ce-dépôt)
- [Installer et lancer](#installer-et-lancer)
  - [Windows](#windows)
  - [Linux](#linux)
  - [macOS (en test)](#macos-en-test)
  - [Une version précise](#une-version-précise)
  - [Distributions](#distributions)
- [Comment ça marche](#comment-ça-marche)
- [Mises à jour](#mises-à-jour)
- [Questions fréquentes](#questions-fréquentes)
- [Ressources](#ressources)
- [Contribuer](#contribuer)
- [Parler à l'équipe](#parler-à-léquipe)
- [Sécurité](#sécurité)
- [Code de conduite](#code-de-conduite)
- [Licence](#licence)

</details>

## Ce que contient ce dépôt

Ce dépôt contient les **installateurs et les notes de version** de Safelayer Creatives©, la suite gratuite et open source pour les créatifs.

Aujourd'hui, **Safelayer Cut** est disponible, l'éditeur vidéo : une vraie timeline, avec des effets, des looks et des transitions sur chaque clip, des détourages par IA, des sous-titres automatiques, la traduction et l'export MP4 avec le son.

Les trois autres logiciels de la suite sont en préparation :

- **Safelayer Stroke :** trame de demi-teintes, threshold, bitmap, néon, glyphes et plus encore ; exporte en PNG et SVG au bon format pour l'impression.
- **Safelayer Motion :** marquez le début et la fin et l'effet s'anime tout seul ; courbes et export vidéo.
- **Safelayer Mark :** éléments de marque, comme le logo en 3D avec biseau, chrome, or et brillance, qui tourne en boucle ; exporte en PNG et en vidéo.

Sans abonnement et financée par les dons. Pourquoi elle existe : voir [notre vision](https://github.com/sfl-creatives).

L'application installée lit les versions publiées ici et se met à jour. Le code source est ouvert, sous licence GPL-3.0, et se trouve sur [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives).

> [!NOTE]
> L'application est disponible en portugais, en anglais et en espagnol. Les notes de version et les autres documents de ce dépôt sont rédigés en portugais.

---

## Installer et lancer

> [!NOTE]
> Safelayer Creatives© fonctionne sous **Windows 10 et 11** (64 bits) et sous **Linux** (64 bits). La version **macOS** est encore en test.

### Windows

#### Installateur (recommandé)

Téléchargez l'installateur et ouvrez-le :

**[⬇ Télécharger Safelayer Creatives© pour Windows](https://github.com/sfl-creatives/atualizacoes/releases/latest/download/safelayer-editor-instalador.exe)**

Il s'installe pour votre utilisateur seulement (sans droits d'administrateur), crée le raccourci dans le menu Démarrer et **se met à jour** à chaque nouvelle version. C'est la méthode que nous recommandons.

#### Portable

Pour l'utiliser sans installation (clé USB, ordinateur sans droit d'installer), téléchargez `sfl-creatives-<version>-windows-10-e-11-portatil.exe` sur la page de la [dernière version](https://github.com/sfl-creatives/atualizacoes/releases/latest), dans **Assets**, et ouvrez-le.

> [!IMPORTANT]
> La version portable **ne se met pas à jour** : elle vous prévient quand une nouvelle version sort et vous emmène à la page de téléchargement.

### Linux

Sur la page de la [dernière version](https://github.com/sfl-creatives/atualizacoes/releases/latest), dans **Assets**, choisissez l'un des deux :

#### AppImage (toutes distributions, recommandé)

Téléchargez `sfl-creatives-<version>-linux.AppImage`, rendez-le exécutable et ouvrez-le :

```sh
chmod +x *-linux.AppImage
./*-linux.AppImage
```

Vous pouvez aussi cocher **Autoriser l'exécution du fichier comme un programme** dans les propriétés du fichier et l'ouvrir d'un double-clic. L'AppImage **se met à jour**.

#### .deb (Ubuntu, Debian et dérivés)

Téléchargez `sfl-creatives-<version>-linux-ubuntu-e-debian.deb` et installez-le :

```sh
sudo apt install ./*-linux-ubuntu-e-debian.deb
```

L'application apparaît dans le menu des applications sous le nom **Safelayer Creatives©**. Le `.deb` vous prévient quand une nouvelle version sort, mais elle se télécharge et s'installe à la main, de la même façon.

### macOS (en test)

Nous testons Safelayer Creatives© sur Mac et n'avons pas encore publié de version pour tout le monde. Téléchargez le `.zip` dans **Assets**, sur la page du **[test pour Mac](https://github.com/sfl-creatives/atualizacoes/releases/tag/v1.0.57-mac-teste)** :

| Fichier | Pour quoi |
|---|---|
| `sfl-creatives-<version>-macos-arm64.zip` | Mac avec puce Apple (M1 et suivants) |
| `sfl-creatives-<version>-macos-x64.zip` | Mac avec processeur Intel |

> [!TIP]
> Vous ne savez pas lequel est le vôtre ? Cliquez sur le menu Pomme puis sur **À propos de ce Mac**. **Puce Apple M…** correspond à `arm64` ; **Processeur Intel** correspond à `x64`.

Comme l'application n'est pas encore notarisée par Apple, le Mac doit l'autoriser une fois :

1. Décompressez le `.zip` et faites glisser **safelayer editor** dans le dossier **Applications**.
2. Ouvrez le **Terminal** et lancez :

   ```sh
   xattr -cr "/Applications/safelayer editor.app"
   ```

3. Ouvrez l'application normalement.

Sans le Terminal : essayez d'ouvrir l'application une fois, allez dans **Réglages Système**, **Confidentialité et sécurité**, et cliquez sur **Ouvrir quand même**.

> [!IMPORTANT]
> Sur Mac, l'application **ne se met pas à jour** : elle vous prévient quand une nouvelle version sort et vous emmène à la page de téléchargement.

### Une version précise

Toutes les versions se trouvent dans [Releases](https://github.com/sfl-creatives/atualizacoes/releases). Ouvrez la version et téléchargez-la dans **Assets**.

### Distributions

| Distribution | Système | Mise à jour automatique | Lien |
|---|---|---|---|
| Installateur | Windows 10 et 11, x64 | Oui | [Télécharger](https://github.com/sfl-creatives/atualizacoes/releases/latest/download/safelayer-editor-instalador.exe) |
| Portable | Windows 10 et 11, x64 | Non (prévient seulement) | [Page de la version](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| AppImage | Linux, x64 | Oui | [Page de la version](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| .deb | Ubuntu, Debian et dérivés, x64 | Non (prévient seulement) | [Page de la version](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| .zip (en test) | macOS, puce Apple ou Intel | Non (prévient seulement) | [Test pour Mac](https://github.com/sfl-creatives/atualizacoes/releases/tag/v1.0.57-mac-teste) |

> [!TIP]
> Le lien de l'installateur ci-dessus ne change jamais : il télécharge toujours la dernière version. Vous pouvez l'envoyer à ceux qui n'ont pas encore l'application.

---

## Comment ça marche

Chaque effet prend une image, une vidéo ou un texte, propose des réglages fins et exporte le résultat, avec un aperçu dessiné par la carte graphique pour que le montage reste fluide. Chaque vidéo reçoit une version légère, créée sur votre ordinateur, pour que l'aperçu se lise et saute sans saccades ; l'export utilise toujours le fichier d'origine.

Tout fonctionne sur votre ordinateur. Les sous-titres automatiques, la traduction, Supprimer l'arrière-plan et le détourage d'objets utilisent l'IA **sur votre propre ordinateur** : chaque modèle n'est téléchargé que la première fois qu'on l'utilise et chaque fichier est vérifié avant de s'exécuter.

Vos travaux sont rangés dans **Projets** et s'enregistrent tout seuls à chaque modification. À la fermeture, l'application demande toujours avant. Fermer l'écran d'accueil avec la croix garde l'application dans la zone de notification, près de l'horloge ; pour la fermer complètement, utilisez **Quitter**.

---

## Mises à jour

La version installée cherche les mises à jour **à l'ouverture, toutes les 10 minutes et quand vous revenez sur l'application**. Quand une nouvelle version sort, le bouton **Ouvrir** de l'écran d'accueil devient **Mettre à jour** : elle se télécharge en arrière-plan pendant que vous continuez à travailler, puis il suffit d'appuyer sur **Redémarrer**. Vous pouvez désactiver la recherche dans **Paramètres**, **Mises à jour**, **Rechercher automatiquement**. La recherche ne communique qu'avec GitHub, en HTTPS, et n'envoie rien sur vous.

Chaque version est accompagnée de notes sur ce qui a changé, sur la page [Releases](https://github.com/sfl-creatives/atualizacoes/releases) et dans l'application.

---

## Questions fréquentes

### Windows a affiché « Windows a protégé votre ordinateur » à l'ouverture de l'installateur

**Cause :** l'installateur n'a pas encore de signature numérique, et SmartScreen avertit pour tout nouveau programme non signé.

**Solution :** cliquez sur **Informations complémentaires** puis sur **Exécuter quand même**. Téléchargez toujours depuis ce dépôt.

### Linux n'ouvre pas l'AppImage

**Cause :** le fichier n'est pas encore exécutable, ou il manque la bibliothèque FUSE, utilisée par l'AppImage.

**Solution :** lancez `chmod +x` sur le fichier (voir [Linux](#linux)). Si ça ne s'ouvre toujours pas, installez FUSE (sur Ubuntu 22.04 et suivants, `sudo apt install libfuse2`) ou utilisez le `.deb`.

### Le Mac dit que l'application « est endommagée » ou « ne peut pas être ouverte »

**Cause :** l'application n'a pas encore la signature d'Apple, et macOS bloque les applications téléchargées sans elle.

**Solution :** lancez la commande Terminal de [macOS (en test)](#macos-en-test) et rouvrez l'application, ou utilisez **Ouvrir quand même** dans Réglages Système, Confidentialité et sécurité.

### Les sous-titres automatiques (ou le détourage par IA) ont pris du temps la première fois

**Cause :** la première fois, l'application télécharge le modèle d'IA et vérifie chaque fichier.

**Solution :** attendez la fin ; les fois suivantes, il est déjà sur votre ordinateur et s'ouvre tout de suite.

### J'utilise la version portable et je n'ai pas reçu la nouvelle version

**Cause :** la version portable ne se met pas à jour.

**Solution :** téléchargez la nouvelle version sur la page [Releases](https://github.com/sfl-creatives/atualizacoes/releases/latest) ou passez à l'[installateur](#installateur-recommandé).

---

## Ressources

- [Notes de version](https://github.com/sfl-creatives/atualizacoes/releases) : ce qui a changé à chaque version.
- [Signaler un bug](https://github.com/sfl-creatives/atualizacoes/issues/new/choose).

---

## Contribuer

Chaque signalement et chaque suggestion nous font plaisir : c'est d'eux que naît chaque version.

**AVANT d'ouvrir une issue**, lisez le [guide de contribution](../../CONTRIBUTING.md) pour que votre signalement arrive avec tout ce dont nous avons besoin.

Vous voulez toucher au code ? Il se trouve sur [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives), et c'est là qu'arrivent les pull requests.

## Parler à l'équipe

Le moyen le plus simple de joindre l'équipe, ce sont les [issues](https://github.com/sfl-creatives/atualizacoes/issues).

Ouvrez-y vos signalements de bugs et vos suggestions, mais **cherchez d'abord si une issue identique existe déjà, ouverte ou fermée**.

- Renato Sousa, responsable du produit et du design : [@myangdae](https://github.com/myangdae)

## Sécurité

Ne signalez pas une faille de sécurité dans une issue publique. Voir comment la signaler dans [SECURITY.md](../../SECURITY.md).

---

## Code de conduite

Ce projet adopte le [Code de conduite](../../CODE_OF_CONDUCT.md) basé sur le Contributor Covenant.

## Licence

Safelayer Creatives© est **gratuite** et **open source**, sous [GPL-3.0](../../LICENSE) : vous pouvez l'utiliser, l'étudier, la modifier et la partager, à condition que la version que vous distribuez soit aussi open source et sous la même licence. Le code se trouve sur [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives).

Ce que vous créez avec l'application (images, vidéos, animations) vous appartient : nous ne revendiquons aucun droit dessus.

Le nom, les logos et l'artwork **ne font pas** partie de la licence : une version modifiée doit avoir son propre nom et sa propre identité visuelle. Voir [MARCAS.md](../../MARCAS.md).

<sub>Safelayer Creatives© est la marque propre du projet, un logiciel de Bingzhan Studio®, réalisé par l'équipe AUREA Studio.</sub>
