# AlfredBoard
<img src='./assets/logo_alfred.svg' alt='logo Alfred' width=150>
![]()

## Présentation

**AlfredBoard** est une application de tableau blanc interactif (TBI) conçue comme une simple page HTML à ouvrir dans un navigateur web. Développée en 2026 par **Eric GARNIER**, elle rassemble les outils essentiels pour l'enseignement de la physique-chimie, des mathématiques et des sciences.
---

## Fonctionnalités (v1.15.5)

### Tableau blanc et navigation
* **Dessin et texte** : outils de dessin libre et saisie de texte directement sur le tableau.
* **Navigation fluide** : zoom à la molette ou à deux doigts sur écran tactile.
* **Export** : sauvegarde et exportation du travail au format **PDF**.

### Outils scientifiques et pédagogiques
* **Géométrie et repères** : instruments de géométrie, papiers quadrillés et logarithmiques.
* **Physique et électricité** : schémas de circuits électriques et d'optique.
* **Chimie et géographie** : matériel de chimie, classification périodique des éléments et fonds de carte à colorier.
* **Gestion de classe** : outil de tirage au sort, minuteur et calculatrice **NumWorks** intégrée.

### Connectivité
* **Mode hors ligne** : utilisation possible sans connexion Internet.
* **Pilotage à distance** : contrôle du tableau à distance (nécessite une connexion).

---

## Utilisation

### Prérequis
* **Navigateur recommandé** : utilisez de préférence **Google Chrome** ou **Microsoft Edge** sur ordinateur pour disposer de toutes les fonctionnalités.
* **Connexion Internet** : requise uniquement pour la fonctionnalité de *pilotage à distance* (les bibliothèques nécessaires sont chargées depuis `unpkg.com`).

### Mentions dans l'interface
* Dans **AlfredBoard v1.15**, il n'y a pas de pied de page.
* La mention complète (*version, © 2026 Eric GARNIER, licence AGPL-3.0, code source*) est située à la fin de la barre d'outils.
* Le logo Alfred est affiché dans son bandeau.
* La licence de la calculatrice **NumWorks** s'affiche à son ouverture.

---

## Déploiement sur GitHub Pages

* Créer un dépôt public nommé `alfred` sur GitHub.
* Décompresser l'archive du projet et téléverser son contenu à la racine du dépôt.
* Aller dans **Settings > Pages > Deploy from a branch**.
* Sélectionner la branche `main` et le dossier `/(root)`, puis cliquer sur **Save**.
* Accéder au site via l'adresse : `https://VOTRE-COMPTE.github.io/alfred/`.

---

## Structure du dépôt

```
alfred/
├── apps/
├── assets/
├── licenses/
├── index.html
├── LICENSE
├── LICENSE-EXCEPTION.md
├── README.md
└── THIRD-PARTY-NOTICES.md

```


* `apps/` — Applications
* `assets/` — Ressources graphiques (logo, images, fonds de carte)
* `licenses/` — Textes des licences tierces
* `index.html` — Page principale de l'application
* `LICENSE` — Texte complet de la licence GNU AGPL-3.0
* `LICENSE-EXCEPTION.md` — Exceptions à la licence AGPL-3.0
* `README.md` — Présentation du dépôt
* `THIRD-PARTY-NOTICES.md` — Mentions des composants tiers

---

## Licence et composants tiers

### Licence principale : GNU AGPL-3.0
* **Copyright (c) 2026 Eric GARNIER**
* L'utilisation (y compris commerciale), la modification et la redistribution sont permises.
* Les versions modifiées distribuées ou proposées en ligne doivent rester sous licence **AGPL-3.0**, accompagnées de leur code source.
* Le logiciel est fourni sans garantie. Voir le fichier [`LICENSE`](LICENSE) pour le texte complet.

### Composants tiers
* **PDF.js** — Licence Apache-2.0
* **PeerJS** et **qrcode-generator** — Licence MIT
* **Bibliothèques Arduino** — Licences propres
* Pour plus de détails, consulter [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).

### Exceptions à l'AGPL-3.0
Conformément au fichier [`LICENSE-EXCEPTION.md`](LICENSE-EXCEPTION.md), les éléments suivants ne sont pas couverts par l'AGPL-3.0 mais sont autorisés à être combinés avec AlfredBoard :
* **Fonds de carte** : © AB Pictoris, données Natural Earth, versions simplifiées sous licence **CC BY-NC 4.0** (pas d'usage commercial, mention obligatoire).
* **Émulateur NumWorks** : intégré sous licence **CC BY-NC-SA 4.0** (pas d'usage commercial).
