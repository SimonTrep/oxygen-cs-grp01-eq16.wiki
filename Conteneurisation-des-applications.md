Nous avons construit notre image docker à partir du fichier Dockerfile.

L'idée pour la construction de l'image est qu'on prend une image de base par déssus duquel on va ajouter des "niveaux" qui représentent des étapes qui permettent de rouler l'application dans un environnement conteneurisé. Ces "niveaux" représentent: 
1) la copie des fichiers nécessaires dans l'image pour exécuter l'application et du fichier `requirements.txt` (celui-ci contient des libraries réquises pour rouler l'application, en d'autres mots elles sont des dépendances de l'application)
2) la récupération des dépendances et du driver pour la base de données
3) l'installation des dépendances
4) la spécificaiton de commande à exécuter lorsque l'image construit sera exécuté.