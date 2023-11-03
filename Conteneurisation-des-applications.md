Nous avons construit notre image docker à partir du fichier Dockerfile.

## Idée
L'idée pour la construction de l'image est qu'on prend une image de base par déssus duquel on va ajouter des "niveaux" qui représentent des étapes qui permettent de rouler l'application dans un environnement conteneurisé. Ces "niveaux" représentent: 
1) la copie des fichiers nécessaires dans l'image pour exécuter l'application et du fichier `requirements.txt` (celui-ci contient des libraries réquises pour rouler l'application, en d'autres mots elles sont des dépendances de l'application)
2) la récupération des dépendances et du driver pour la base de données
3) l'installation des dépendances
4) la spécificaiton de commande à exécuter lorsque l'image construit sera exécuté.

## Compression de l'image
Nous avons utilisé un outil `docker-slim` pour faire la compréssion de l'image. Après l'installation de ce logiciel (voir le [lien](https://github.com/slimtoolkit/slim)) il s'agit de lancer la commande `docker-slim` avec des paramètres souhaités et ceci va produire un image comprimé. Dans notre cas, nous avons roulé la commande suivante: 
![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/40e22f52-85e7-4fb0-994e-42dfc8cae7bc)

Donc en donnant l'image nommé `oxygen-cs:1`, cette commande va produire un image nommé: `oxygen-cs.slim:latest`. Un image qu'on produisait avec la compréssion était de l'ordre de 300 Mo, et `docker-slim` l'a compressé jusqu'à 8 Mo.

On a déployé cet image compressé sur DockerHub sous le nom `log680eq16/oxygen-cs:v1`:
- https://hub.docker.com/repository/docker/log680eq16/oxygen-cs/tags?page=1&ordering=last_updated
- `docker pull log680eq16/oxygen-cs:v1`
- `docker run --env-file=.env log680eq16/oxygen-cs:v1`

## Problèmes rencontrés

Nous avons dû enlever cette fonctionnalité temporairement de notre pipeline, puisqu'elle enlève certaines dépendances nécessaires pour communiquer avec la base de données à partir de l'application. En enlevant des appels vers la base de données et comprimant l'image construite, nous avons conclu que n'avions plus ce problème et l'application était fonctionnelle. Par contre, ceci ne constitue pas une solution acceptable pour le projet et on travaille actuellement sur une meilleure alternative pour pouvoir utiliser la base de données mais aussi compresser notre image. 