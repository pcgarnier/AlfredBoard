# AlfredBoard
![Capture AlfredBoard](./assets/AlfredBoard_capture.png)
<p align="center">
  <img src="./assets/logo_alfred.svg" alt="Logo AlfredBoard" width="160">
</p>

<p align="center">
  <strong>Application pour Tableau Blanc Interactif (TBI) libre, gratuit et autonome dans un navigateur</strong><br>
  100 % local (fichier HTML) · Dessin vectoriel · Partage &amp; pilotage WebRTC P2P · Licence GNU AGPL-3.0
</p>

---

## Présentation

**AlfredBoard** est une application de tableau blanc interactif (TBI) gratuite et open source, conçue comme un fichier HTML autonome à ouvrir directement dans un navigateur web. Développée en 2026 par **Éric GARNIER**, elle réunit les outils essentiels pour utiliser efficacement le TBI à tous les niveaux et dans toutes les disciplines avec des outils dédiés aux mathématiques et aux sciences.

Parce qu'elle repose sur les standards du web, elle s'exécute **aussi bien en ligne qu’en local**, sur tous les appareils (ordinateur, tablette, smartphone) et **tous les systèmes d'exploitation** (Linux, Windows, macOS, Android, iOS/iPadOS).

---

## Points forts

* **Multi-plateforme et responsive** : fonctionne dans un navigateur moderne sur TBI, PC/Mac, tablette ou smartphone, quel que soit l'OS.
* **Dessin vectoriel pour TBI** : espace de travail vectoriel (SVG) pensé pour l'interaction tactile et au stylet, avec tracés nets et sensible à la pression (sur appareil compatible), zoom fluide et outils pédagogiques dédiés.
* **Partage et pilotage à distance en WebRTC (P2P)** : partagez l'écran du TBI ou pilotez-le à distance via Internet **sans câble** et **sans exiger d'être sur le même réseau local**, grâce au protocole pair-à-pair WebRTC.
* **Fonctionnement local sans réseau** : un simple fichier HTML suffit pour travailler en classe sans dépendance obligatoire au cloud.
* **Gratuit et open source** : diffusé sous licence **GNU AGPL-3.0** (avec exceptions documentées pour certains composants tiers).

---

## Fonctionnalités

### Tableau blanc vectoriel et navigation
* **Dessin vectoriel et texte** : tracés précis, annotation directe et saisie de texte sur le tableau.
* **Navigation fluide** : zoom à la molette ou au geste tactile à deux doigts.
* **Export** : sauvegarde et exportation du travail au format **PDF** (et échanges de session selon la version).

### Outils scientifiques et pédagogiques
* **Géométrie et repères** : instruments de géométrie, grilles, papiers quadrillés et logarithmiques.
* **Physique et électricité** : schémas de circuits électriques et d'optique.
* **Chimie et géographie** : matériel de chimie, classification périodique des éléments et fonds de carte.
* **Gestion de classe** : minuteur, tirage au sort et calculatrice **NumWorks** intégrée.

### Connectivité
* **Mode local / hors ligne** : utilisation complète sans connexion Internet.
* **Partage et pilotage P2P (WebRTC)** : contrôle et affichage déportés via Internet (nécessite un accès réseau et la signalisation/bibliothèques associées).

---

## Démarrage rapide

1. Téléchargez directement la dernière version de l’application AlfredBoard du dépot dans le dossier `apps` (par exemple `AlfredBoard_1.20.html`). 
2. Vous pouvez lancer directement ce fichier sur un navigateur ou le publier sur un site web pour contrôler le logiciel à distance. 
3. En salle de classe sans Internet, le tableau reste opérationnel en local ; activez le mode WebRTC uniquement lorsque vous souhaitez partager ou piloter l'écran à distance.

> **Navigateurs conseillés** : Google Chrome, Microsoft Edge, Chromium, Firefox ou Safari récents (les capacités tactiles et WebRTC peuvent varier selon l'OS et les politiques réseau de l'établissement).

---

## Structure du dépôt

```text
alfredboard/
├── apps/                  # Versions de l'application (ex. AlfredBoard_1.19.html)
├── assets/                # Logo, ressources graphiques et fonds de carte
├── licenses/              # Textes complets des licences tierces
├── index.html             # Page d'accueil et lanceur
├── LICENSE                # Licence GNU AGPL-3.0
├── LICENSE-EXCEPTION.md   # Exceptions à la licence AGPL-3.0
├── README.md              # Documentation du projet
└── THIRD-PARTY-NOTICES.md # Mentions des composants tiers
```

---

## Soutenir le projet

AlfredBoard est gratuit et libre. S’il vous est utile en classe, vous pouvez soutenir son développement :

* ☕ [Offrir un café](https://ko-fi.com/pcgarnier)
* 💬 [Échanger avec l’auteur](https://github.com/pcgarnier/alfredboard/discussions) : un retour d’usage ou une idée d’outil aide aussi le projet.
