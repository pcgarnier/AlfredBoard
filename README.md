!(logo Alfred)[assets/logo_alfred.svg]

# AlfredBoard
Tableau Blanc Interactif pilotable à distance. 

Présentation
AlfredBoard est une application de tableau blanc interactif (TBI) conçue comme une simple page HTML à ouvrir dans un navigateur web. Développée en 2026 par Eric GARNIER, elle rassemble les outils essentiels pour l’utilisation au stylet d’un TBI.
Fonctionnalités (v1.15.5)
Tableau blanc complet : dessin libre et saisie de texte, zoom fluide à la molette ou à deux doigts.
Outils scientifiques & géométrie : instruments de géométrie, papiers quadrillés et logarithmiques, circuits électriques et schémas d'optique.
Chimie & Géographie : matériel de verrerie et de chimie, classification périodique des éléments, fonds de carte à colorier.
Outils de classe : tirage au sort, minuteur intégré et calculatrice NumWorks intégrée.
Flexibilité & Export : fonctionnement hors ligne, pilotage à distance et export au format PDF.
Utilisation
Navigateur recommandé : utilisez de préférence Google Chrome ou Microsoft Edge sur ordinateur afin de bénéficier de l'ensemble des fonctionnalités.
Mode hors ligne & pilotage à distance : l'application fonctionne hors ligne. Seule la fonctionnalité de pilotage à distance nécessite une connexion Internet (les bibliothèques associées sont chargées depuis `unpkg.com`).
Mentions & licences dans l'interface :
Dans AlfredBoard v1.15, il n'y a pas de pied de page. La mention complète (version, © 2026 Eric GARNIER, licence AGPL-3.0, code source) se trouve à la fin de la barre d'outils, et le logo Alfred est affiché dans son bandeau.
La licence de la calculatrice NumWorks s'affiche à l'ouverture de celle-ci.
Déploiement sur GitHub Pages
Pour héberger votre propre instance d'AlfredBoard en ligne :
Créez un dépôt public nommé `alfred` sur GitHub.
Téléversez le contenu décompressé du projet à la racine du dépôt.
Rendez-vous dans Settings > Pages > Deploy from a branch, sélectionnez la branche `main` et le dossier `/(root)`, puis cliquez sur Save.
Votre site sera accessible à l'adresse : `https://VOTRE-COMPTE.github.io/alfred/`.
Structure du dépôt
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
Licence et composants tiers
Licence principale : GNU AGPL-3.0
Copyright (c) 2026 Eric GARNIER
L'utilisation (y compris commerciale), la modification et la redistribution sont autorisées. Les versions modifiées distribuées ou proposées en ligne doivent rester sous licence AGPL-3.0, accompagnées de leur code source. Le logiciel est fourni sans garantie. Voir le fichier `LICENSE` pour le texte complet.
Composants tiers
Les détails des licences tierces sont disponibles dans `THIRD-PARTY-NOTICES.md` :
PDF.js — Licence Apache-2.0
PeerJS & qrcode-generator — Licence MIT
Bibliothèques Arduino — Licences propres
Exceptions à l'AGPL-3.0
Conformément au fichier `LICENSE-EXCEPTION.md`, les éléments suivants ne sont pas couverts par l'AGPL-3.0 mais peuvent être combinés avec AlfredBoard :
Fonds de carte : © AB Pictoris, données Natural Earth, versions simplifiées sous licence CC BY-NC 4.0 (pas d'usage commercial, mention obligatoire).
Émulateur NumWorks : intégré sous licence CC BY-NC-SA 4.0 (pas d'usage commercial).
