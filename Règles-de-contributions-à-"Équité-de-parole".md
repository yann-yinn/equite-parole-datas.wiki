# OBJECTIFS CLEFS DU PROJET

## mise à disposition de consommables et données ouvertes

Le site a pour objectif clef de rendre très facile à consommer par les développeurs et les journalistes / particuliers la multitudes de fichiers difficilement exploitables mis à disposition [Par le CSA ICI](http://www.csa.fr/Television/Le-suivi-des-programmes/Le-pluralisme-politique-et-les-campagnes-electorales/L-election-presidentielle-2017/Les-temps-de-parole-et-d-antenne). Ils seront rendus publics sur https://equite-parole.github.io/

## Génération automatique de données et de graphiques

Tout étant automatisé, on pourra afficher sur https://twitter.com/equiteparole pendant tout le mois de mars et jusqu'aux élections des graphiques à jour classés par période

## Création de consommables depuis "src" vers "dist"

L'objectif du projet est de compiler le contenu du dossier "**src**" (qui sont les sources récupérées sur le site du CSA) en une suite de fichers facilement **consommables** par les développeurs (en JSON) et les particuliers ( fichiers CSV ). Ces fichiers consommables se retrouveront dans le fichier "**dist**"

Le fichier ./build.sh à la racine à pour objectif de lancer les différents "processeurs / builder" charger de compiler le contenu du dossier "**src**" en consommables dans le fichier "**dist**"

## Format du fichier DIST

Le fichier "DIST" doit contenir deux dossiers, **qui pourront être copiés-collés tels quels** pour fournir les api et fichiers disponibles sur  https://equite-parole.github.io/

```
- dist
-- api ( les jsons)
-- csv (pas encore existant)
```

## structure du dossier api

Le dossier api sert les fichiers json statiques depuis https://equite-parole.github.io/api
La structure doit être la suivante, avec des "namespaces" pour savoir si le fichier concerne les chaines généralistes, la radio ou bien tous les medias:

```
- 2017-02-01--2017-02-26 ( on classe tout par période de relevés)
-- chaines-generalistes.json ( les totaux généraux des temps de paroles pour les chaines généralistes)
-- chaines-generalistes-par-chaines.json ( le total de temps de parole par chaine pour chaque candidats sur les chaines généralites )
-- chaines-generalistes-xxxx (etc ... : d'autres syntheses selon d'autres critères si besoin)
-- tous-les-medias.json : les totaux, tous médias confondus (toutes télés + radios)
-- tous-les-medias-xxxx.json (

```
Le premier étage de dossier doit correspondre à la période de relevé concernées "2017-02-01--2017-02-26"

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

# BRANCHES & PULL REQUESTS : à la git flow

Les dev et les pull requests doivent être faites sur la branche **dev** ( la **master** étant réservé à la production )
Des branches de features peuvent etre fait si cela est plus pertinent.

Git flow résumé par https://www.grafikart.fr/formations/git/git-flow
> Principes de base
> Le principe de base de fonctionnement est d'avoir 2 branches principales

> master, est la branche qui sera reliée à la mise en production de votre application.
> develop, est une branche sur laquelle tous les développeurs vont travailler.
> Mais si tout le monde commence à travailler sur la même branche, l'historique peut rapidement devenir fouilli et les modifications risquent de se court-circuiter. Ainsi on a second niveau de branche :

> Les branches feature/XXXX permettent de commencer à travailler sur une nouvelle fonctionnalité. On crée une nouvelle branche à partir de la branche develop, on fait nos commits dessus et quand on finit on fusionne sur la branche develop.
> Les branches release/XXXX permettent de faire la liaison entre la branche develop et la branche. En général cette branche contiendra des commits pour préparer une nouvelle release (on va changer le numéro de version dans le fichier readme par exemple).
> Les branches hotfix/XXXX permettent de publier rapidement une correction depuis la branche master. Une fois la correction validée nos modifications seront fusionnées sur la branche master et develop.

#ROADMAP

La roadmap et objectifs du site sont consultables ici : https://github.com/equite-parole/equite-parole.github.io/projects/1