## Choix de la suite de test

Nous avons choisi d'utiliser le framework de test [unittest](https://docs.python.org/3/library/unittest.html) pour tester notre API. Nous avons choisi ce framework car il est intégré à Python et il est facile à utiliser. De plus, il permet de tester les routes de l'API en simulant des requêtes HTTP. Il est également possible d'intégrer la suite de test à un pipeline CI/CD.

Cette suite de test est également utilisée dans le repository [Metrics](https://github.com/SimonTrep/metrics-grp1-eq16-a23/wiki) pour tester les fonctions de calcul des métriques.

## Exécution des tests

Pour exécuter les tests, il faut exécuter la commande suivante dans le dossier `tests`:

```bash
python -m unittest
```

## Couverture de test

Aucun framework de couverture n'a été utilisé pour ce projet. Cependant, nous avons essayé de couvrir le plus de cas possibles. Nous avons également essayé de couvrir les cas d'erreurs.
Pour ce faire, nous avons utilisé les méthodes suivantes:

- `assertEqual`: pour vérifier que les valeurs retournées par les routes sont correctes
- `assertIsInstance`: pour vérifier que les valeurs retournées par les routes sont du bon type
- `assertRaises`: pour vérifier que les routes retournent une erreur lorsque les paramètres sont invalides
- `assertIn`: pour vérifier que les valeurs retournées par les routes sont dans une liste de valeurs attendues

## Stratégie de test

Pour chacune des routes nous avons testé les cas suivants:

- Cas nominal: les paramètres sont valides
- Cas d'erreur: les paramètres sont invalides

Pour les routes qui retournent des données, nous avons testé les cas suivants:

- Cas nominal: les paramètres sont valides
- Cas d'erreur: les paramètres sont invalides

Pour les routes qui sauvegardent des données, nous avons testé les cas suivants:

- Cas nominal: les paramètres sont valides
- Cas d'erreur: les paramètres sont invalides
- Cas d'erreur: les données sont invalides
- Cas d'erreur: injection SQL

Nous avons également fait des tests d'intégration pour vérifier que les routes fonctionnent correctement ensemble.