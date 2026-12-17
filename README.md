# Carnet de muscu

Application web de suivi de séances de musculation, utilisable sur téléphone (pendant la séance) et sur ordinateur (pour étudier les stats).

- **Aujourd'hui** : la séance du jour selon le planning avec sa durée estimée, mode express « Pas le temps ? » (30, 45 ou 60 min max : repos raccourcis, séries en moins, puis derniers exercices retirés si besoin), échauffement général en début de séance (cardio léger avec chrono puis mobilité adaptée aux muscles du jour), exercices numérotés dans l'ordre d'exécution (2a / 2b pour un superset), séries à cocher, charges proposées d'après la dernière fois, historique de l'exercice dans sa carte (dernières séances, courbe, record), note par exercice rappelée à la séance suivante, RIR (répétitions en réserve) noté après chaque série et pris en compte dans les charges proposées, minuteur de repos avec bip, vibration et annonce vocale, calculateur de disques et séries d'échauffement proposées pour les exercices à la barre, remplacement d'un exercice (pour la séance du jour ou dans le programme), chrono pour les exercices en secondes (gainage…), bouton ■ pour arrêter, recommencer à zéro ou abandonner la séance, et bilan de fin de séance (durée, volume, records, muscles travaillés).
- **Stats** : vue d'ensemble avec carte des muscles (face et dos, homme ou femme selon le profil, colorée selon les séries de la semaine), détail d'une séance au choix (comparée à la précédente du même type, records, volume et séries par muscle), comparaison de deux semaines ; volume par semaine, régularité sur 12 semaines, progression et 1RM estimé par exercice, records, historique détaillé, poids et tour de taille.
- **Profil** : prénom, genre, date de naissance, taille, poids, poids visé, objectif et niveau, avec IMC, rapport tour de taille / taille, suivi de l'objectif de poids et force relative. On y règle aussi l'apparence et l'écran toujours allumé (jamais, pendant une séance, ou toujours quand l'appli est ouverte).
- **Bibliothèque d'exercices** (onglet Exercices) : créer et modifier un exercice (nom, groupe musculaire, unité, repos, palier, conseil) et choisir les séances où il apparaît. La bibliothèque contient d'origine plus de 80 exercices courants (ceux du programme et une cinquantaine d'autres, hors séance). Les exercices d'origine ne se suppriment pas : chacun peut être rétabli, ou tous d'un coup. Seuls les exercices que tu as créés se suppriment. Chaque exercice a son pictogramme, choisi selon son nom ou son groupe musculaire.
- **Programmes** : plusieurs programmes au choix (le programme d'origine « Muscu + vélo », Push / Pull / Legs 3, 4 (avec une séance full body + vélo) ou 5 jours, Haut / Bas, Full body, Force 5×5, 100 % cardio (endurance douce, fractionné, circuit au poids du corps, seuil), programmes pour un sport : course à pied, vélo, trail, natation, sports collectifs et raquette, ski, Hyrox, ou un programme vide à construire), avec objectif muscle ou force, une semaine réglable jour par jour (en changeant de programme, les jours d'entraînement déjà choisis sont gardés) (entraînement en rotation, séance précise, sport ou repos) et un questionnaire « Aide-moi à choisir ». Pour les programmes sport : jours de sport placés dans la semaine, muscu loin des sorties, exercices spécifiques (pliométrie, nordic curl, Copenhague, coiffe des rotateurs…) et réglage de la période (hors saison, en saison : −25 % de séries, semaine de compétition : moitié des séries). Séances chronométrées pour l'Hyrox et le cross-training : « pour le temps », EMOM (un atelier par minute) et AMRAP (le plus de tours possible), avec compte à rebours, bips, annonce vocale, résultat et meilleur précédent ; le format se choisit dans l'éditeur de séance. L'historique, les records et les stats suivent les exercices d'un programme à l'autre.
- **Programme modifiable** : exercices, séries, répétitions, repos, paliers de charge, supersets.
- **Import depuis la montre** : dans Stats › Historique, « Importer de la montre » lit un fichier FIT (exporté de l'app Suunto : ⋯ › Exporter › FIT ; marche aussi avec Garmin, Coros, Polar). Durée, distance, FC moyenne et max, puissance et calories. Une sortie vélo se range dans la séance du jour (le vélo prévu est remplacé par la vraie durée) ou à part ; une séance de muscu enregistrée à la montre se rattache à celle notée dans le carnet le même jour (les séries ne changent pas). Une même séance ne peut pas être importée deux fois.
- **Hors connexion** : une fois ouverte, l'application fonctionne sans réseau et peut s'installer comme une appli (écran d'accueil du téléphone, ou « Installer » dans Chrome/Edge sur l'ordinateur).

Tout tient dans un seul fichier `index.html`, sans dépendance ni étape de compilation.

## Données et synchronisation

Les données sont gardées dans le navigateur de chaque appareil (localStorage), et l'application marche sans réseau.

**Connexion Google** (Profil → Synchronisation et sauvegarde, une fois Firebase configuré) : chacun se connecte avec son compte Google, sans jeton à gérer. Un compte = un profil : les appareils connectés au même compte partagent séances, mesures et programmes, les autres sont simplement sauvegardés. Les données sont rangées dans Firestore sous `users/{uid}/data` (un document par année de séances, plus le profil), et seul le propriétaire du compte peut les lire.

Règles Firestore à utiliser :

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

**Autre méthode, synchronisation par jeton GitHub** : les données sont copiées dans un **gist secret** de ton compte GitHub (`carnet-muscu.json`).

1. Crée un jeton GitHub « classic » avec **uniquement la case `gist`** : https://github.com/settings/tokens/new?scopes=gist&description=Carnet%20de%20muscu
2. Colle-le dans l'application, sur chaque appareil. Le premier crée le gist, les suivants le retrouvent.

La synchro se fait toute seule après chaque séance ou mesure, à l'ouverture de l'appli, au retour du réseau et toutes les 2 minutes. Les séances des deux appareils sont fusionnées. Une suppression faite sur un appareil est appliquée sur l'autre.

**Plusieurs profils** : un seul jeton suffit pour toute la famille. Au moment de connecter un appareil, on choisit son profil ou on en crée un (un fichier `carnet-muscu-….json` par profil dans le même gist). Les appareils d'un même profil (téléphone et ordinateur) partagent séances, mesures et programmes ; un profil utilisé sur un seul téléphone est simplement sauvegardé. Si l'appareil a déjà des séances, on choisit de les ajouter au profil, d'en faire un nouveau profil ou de les effacer. Profil → Sauvegarde / Synchronisation permet aussi de changer de profil ou de le renommer.

Le jeton reste sur l'appareil et ne donne accès qu'à tes gists. Tu peux le révoquer à tout moment sur GitHub.

**Sauvegarde manuelle** : Profil → Sauvegarde → Exporter / Importer un fichier JSON.

## Déployer sur GitHub Pages

1. Pousse ce dossier sur la branche `main` du dépôt.
2. Sur GitHub : **Settings → Pages → Build and deployment → Source : Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
3. Après une minute, l'application est en ligne à `https://<ton-pseudo>.github.io/<nom-du-depot>/`.

## Lancer en local

```bash
python3 -m http.server 8000
```

puis ouvre http://localhost:8000.

## Crédits

- Carte des muscles (Stats) : illustration « Muscles front and back » d'OpenStax, Tomáš Kebert et umimeto.org, sous licence [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), source [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Muscles_front_and_back.svg). Modifiée : recoloriée en gris, muscles regroupés par groupe musculaire, version féminine obtenue en déformant les proportions. Cette illustration modifiée est diffusée sous la même licence.
- Pictogrammes d'exercices : dessins originaux du projet.
