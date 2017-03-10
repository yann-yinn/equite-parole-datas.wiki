# OBJECTIF CLEF DU SITE

Le site a pour objectif principal de rendre très facile à consommer par les développeurs et les journalistes / particuliers la multitudes de fichiers difficilement exploitables mis à disposition [Par le CSA ICI (http://www.csa.fr/Television/Le-suivi-des-programmes/Le-pluralisme-politique-et-les-campagnes-electorales/L-election-presidentielle-2017/Les-temps-de-parole-et-d-antenne). Ils seront rendus publics sur "https://equite-parole.github.io/"

## Création de consommables depuis "src" vers "dist"

L'objectif du projet est de compiler le contenu du dossier "**src**" (qui sont les sources récupérées sur le site du CSA) en une suite de fichers facilement **consommables** par les développeurs (en JSON) et les journalistes / blogueuses et blogueurs / particuliers ( fichiers CSV ). Ces fichiers consommables se retrouveront dans le fichier "**dist**"

Le fichier ./build.sh à la racine à pour objectif de lancer les différents "processeurs / builder" charger de compiler le contenu du dossier "**src**" en un consommable dans le fichier "**dist**"

## Format du fichier DIST

Le fichier "DIST" doit contenir deux dossiers, **qui pourront être copiés-collés tels quels** pour fournir les api et fichiers disponibles sur  https://equite-parole.github.io/

```
- dist
-- api ( les jsons)
-- csv (pas encore existant)
```

# BRANCHES & PULL REQUESTS

Les dev et les pull requests doivent être faites sur la branche **dev** ( la **master** étant réservée à la production )

# FORMAT DES JSON

Tous les JSON doivent être formatés de la même manière pour qu'ils soient consommable facilement. Voici les clefs à obligatoires et le nom à respecter pour ces clefs.

```json
  {
    "total_temps_de_parole": {
      "secondes": 1209,
      "pourcentage": "0%",
      "temps": "0h 20min 09s"
    },
    "candidat": {
      "secondes": 0,
      "pourcentage": "0%",
      "temps": "0h 00min 00s"
    },
    "total_temps_antenne": {
      "secondes": 1437,
      "pourcentage": "0%",
      "temps": "0h 23min 57s"
    },
    "antenne": {
      "secondes": 228,
      "pourcentage": "0%",
      "temps": "0h 03min 48s"
    },
    "soutiens": {
      "secondes": 1209,
      "pourcentage": "0%",
      "temps": "0h 20min 09s"
    }
  }
```