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
-- api ( les jsons et csv)
---v1
---- 2017-01-02--2017-26-02.json
----- chaines-generalistes.json
----- chaines-generalistes.csv
----- ...
---v2
```

## structure du dossier api

Le dossier api sert les fichiers json statiques depuis https://equite-parole.github.io/api
La structure doit être la suivante, avec des "namespaces" pour savoir si le fichier concerne les chaines généralistes, la radio ou bien tous les medias:

```
- 2017-02-01--2017-02-26 ( on classe tout par période de relevés)
--v1 (la version de l'api, pour la rétro-compatibilité si on fait de nouvelles version)
--- chaines-generalistes.json ( les totaux généraux des temps de paroles pour les chaines généralistes)
--- chaines-generalistes-candidats-chaines.json (total passé par chaine par candidat, classé par candidat au premier niveau)
--- chaines-generalistes-chaines-candidats.json (total passé par chaine par candidat, classé par chaine )
--- tous-les-medias.json : les totaux, tous médias confondus (toutes télés + radios)
--- tous-les-medias-xxxx.json (

```
Le premier étage de dossier doit correspondre à la période de relevé concernées "2017-02-01--2017-02-26"

# FORMAT DES JSON

Tous les JSON doivent être formatés de la même manière pour qu'ils soient consommables facilement pour la création de graphiques. Voici les clefs à obligatoires, le nom à respecter et valeur pour ces clefs

On s'inspire de la rfc suivante : http://jsonapi.org/

```json
{
  /* Contient notre collection de données */
  "data":[], 
  /* Meta ajout des informations pour décrire les données, affichables par un grapique*/
  "meta": {
    "title": "Temps d'antenne sur les chaînes généralistes du 1er Février 2017 au 26 Février 2017",
    "subtitle": "TF1, France 2, France 3, Canal +, France 5, M6, C8, France 4, France Ô, RMC Découverte", /*Ex : */
  },
}
```
La clef data est elle-même un array d'objet formaté comme suit : 

```json
  {
    "total_temps_de_parole": {
      "secondes": 1209, /* pour faciliter les graphiques avec une unité directement consommable */
      "pourcentage": "0%", /* pour pouvoir afficher directement le pourcentage sans traitement supplémentaire */
      "temps": "0h 20min 09s" /* pour pouvoir afficher directement le temps sans traitement sup.*/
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

#ROADMAP

La roadmap et objectifs du site sont consultables ici : https://github.com/equite-parole/equite-parole.github.io/projects/1