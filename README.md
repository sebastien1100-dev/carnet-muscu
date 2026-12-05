# Carnet de muscu

Application web de suivi de séances de musculation, utilisable sur téléphone (pendant la séance) et sur ordinateur (pour étudier les stats).

- **Aujourd'hui** : la séance du jour selon le planning, séries à cocher, charges proposées d'après la dernière fois, minuteur de repos avec bip, vibration et annonce vocale.
- **Stats** : volume par semaine, régularité sur 12 semaines, progression et 1RM estimé par exercice, records, historique détaillé, poids et tour de taille.
- **Programme modifiable** : exercices, séries, répétitions, repos, paliers de charge, supersets.
- **Hors connexion** : une fois ouverte, l'application fonctionne sans réseau et peut s'installer comme une appli (écran d'accueil du téléphone, ou « Installer » dans Chrome/Edge sur l'ordinateur).

Tout tient dans un seul fichier `index.html`, sans dépendance ni étape de compilation.

## Données

Les données restent **dans le navigateur de chaque appareil** (localStorage). Le téléphone et l'ordinateur ne se synchronisent pas tout seuls : utilise **Stats → Sauvegarde → Exporter** sur un appareil, puis **Importer** le fichier sur l'autre (les séances déjà présentes ne sont pas dupliquées).

Pense à exporter de temps en temps : vider les données du navigateur efface le carnet.

## Déployer sur GitHub Pages

1. Pousse ce dossier sur la branche `main` du dépôt.
2. Sur GitHub : **Settings → Pages → Build and deployment → Source : Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
3. Après une minute, l'application est en ligne à `https://<ton-pseudo>.github.io/<nom-du-depot>/`.

## Lancer en local

```bash
python3 -m http.server 8000
```

puis ouvre http://localhost:8000.
