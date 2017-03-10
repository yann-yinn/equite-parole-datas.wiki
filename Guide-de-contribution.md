# BRANCHES

la branche **master** est réservée à la production; il faut faire les pull requests sur la branche **dev**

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