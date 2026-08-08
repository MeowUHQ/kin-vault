<p align="center">
  <img src="docs/banner.svg" alt="KinVault" width="100%" />
</p>

<p align="center">
  <img alt="platform" src="https://img.shields.io/badge/plateforme-Windows%20%7C%20macOS%20%7C%20Linux-c9a15a?style=flat-square&labelColor=131315">
  <img alt="license" src="https://img.shields.io/badge/licence-propriétaire%2C%20partage%20autorisé-c9a15a?style=flat-square&labelColor=131315">
  <img alt="local" src="https://img.shields.io/badge/données-100%25%20locales-c9a15a?style=flat-square&labelColor=131315">
</p>

<p align="center">
  <b>Le dossier de ta famille, organisé comme une carte d'enquête — chiffré, hors ligne, à toi seul.</b>
</p>

---

## Qu'est-ce que KinVault ?

KinVault est une application de bureau qui te permet de centraliser les
informations de ta famille — identité, coordonnées, adresses, véhicules,
documents sensibles — dans un **schéma visuel de fiches reliées entre
elles**, plutôt que dans un tableur austère ou des notes éparpillées.

Chaque personne est une fiche que tu places librement sur une carte,
que tu relies aux autres membres comme bon te semble, et que tu peux
enrichir avec **autant de champs personnalisés que tu veux** — pas de
formulaire figé, c'est ton dossier, à ta façon.

Tout tourne **exclusivement en local sur ta machine**. Aucun compte,
aucun serveur, aucune synchronisation cloud, aucune télémétrie.

<p align="center">
  <img src="docs/screenshot-board.png" alt="Carte des fiches familiales KinVault" width="100%" />
</p>

## Fonctionnalités

- 🗂️ **Carte interactive** — fiches déplaçables, connectables, organisables comme un tableau d'enquête.
- 🔗 **Connexions détachables** — relie deux fiches d'un clic, détache une connexion sans jamais supprimer une fiche.
- 👪 **Familles multiples** — crée, renomme et bascule entre autant de familles/dossiers indépendants que tu veux, depuis un seul menu.
- 🧩 **Champs 100% personnalisables** — au-delà des champs standards (identité, naissance, adresse, véhicule…), ajoute n'importe quel couple titre/valeur.
- 🔒 **Écran de verrouillage** — un mot de passe local protège l'accès à l'application.
- 🔐 **Export / import chiffrés** — sauvegarde ton dossier dans un fichier `.json` chiffré (AES-256-GCM + PBKDF2), à conserver où tu veux — clé USB, disque externe…
- 🔍 **Recherche instantanée** — retrouve un membre par nom ou ville en tapant simplement.
- 🎨 **Interface sombre et sobre** — pensée pour être lisible, rapide, sans fioritures.

<p align="center">
  <img src="docs/screenshot-editor.png" alt="Fiche membre détaillée" width="360" />
  &nbsp;&nbsp;
  <img src="docs/screenshot-lock.png" alt="Écran de verrouillage" width="480" />
</p>

## Comment c'est construit

KinVault est une application web packagée en application de bureau :

- **React + TypeScript + Vite** pour l'interface.
- **React Flow** pour la carte de fiches déplaçables et connectables.
- **Web Crypto API** (AES-256-GCM, dérivation PBKDF2) pour le chiffrement des exports/imports — tout se passe dans le navigateur embarqué, rien ne transite par un serveur.
- **Electron** pour l'empaqueter en vraie application de bureau (Windows, macOS, Linux), avec une icône, une fenêtre dédiée, et un fonctionnement 100 % hors ligne.
- Persistance locale des données (aucune base de données externe, aucun cloud).

## Sécurité — ce qu'il faut savoir

- L'écran de verrouillage protège l'**accès à l'application**, mais les
  données elles-mêmes sont stockées en clair sur ta machine tant que tu
  ne les as pas exportées.
- Le **fichier exporté**, lui, est réellement chiffré (AES-256-GCM) avec
  la phrase de passe de ton choix — c'est le format à utiliser pour toute
  sauvegarde durable ou tout déplacement du dossier (clé USB, etc.).
- Pour les mots de passe de tes proches, l'usage recommandé reste un vrai
  gestionnaire de mots de passe dédié (Bitwarden, KeePass…) ; KinVault
  n'a pas vocation à le remplacer pour cet usage précis.
- Aucune donnée ne quitte jamais ta machine : pas de compte, pas de
  cloud, pas d'analytics.

## Télécharger

Les exécutables (Windows / macOS / Linux) sont publiés dans l'onglet
**[Releases](../../releases)** de ce dépôt. Ce dépôt public ne contient
pas le code source de l'application — uniquement sa présentation, sa
licence et ses builds.

## Licence

KinVault est un logiciel **propriétaire à partage autorisé** :

- ✅ Tu peux le télécharger, l'utiliser librement et le partager tel quel.
- ❌ Tu ne peux pas le faire passer pour ta propre création, le rebrander,
  le revendre, ou le modifier puis le redistribuer sans autorisation.

Le détail complet des conditions est dans [`LICENSE.md`](./LICENSE.md).

## Crédits

Conçu et développé par **Meow**.

<p align="center">
  <sub>KinVault — ton dossier de famille, chez toi, pour toi.</sub>
</p>
