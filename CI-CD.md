## Choix technologiques
Nous avons opté pour utiliser `GitHub Actions` pour lancer notre pipeline CI/CD. Cette choix technologique est convénient, puisque tout notre code ainsi que le tableau Kanban sont déjà hébergés sur GitHub, ce qui facilite la gestion de CI/CD qui se fait à partir du GitHub aussi. 

## Étapes pipeline

Notre pipeline est lancée sur GitHub Action à chaque fois qu'il y a un `push` dans la branche `main`. Mais étant donné que notre politique de branches ne permet pas aux collaborateurs de faire le faire sans avoir à passer par un `Pull Request` (PR), la pipeline est donc lancée à chaque fois qu'un PR est `merge`.

La pipeline comporte plusieurs étapes qu'elle fait en séquence:
1) elle installe les dépendences nécessaires pour faire la vérification de lynting et de formatage du code par la suite dans le même `workflow`. Elle installe aussi les dépendences pour Python et la base de données qui est testé dans la pipeline.

2) Elle installe un driver ODBC pour la base de données. Sans ce driver, il n'est pas possible de rouler nos tests.

3) Elle exécute les tests avec `unittest` et s'arrête dès que un test échoue.

4) Elle fait la vérification de lynting avec `pylint` et s'arrête si cette étape a échoué.

5) Elle fait la vérification de formatatge avec `black` et s'arrête si cette étape a échoué.

6) Elle construit l'image Docker. Cette étape est toujours en train d'être améliorée puisque à cette étape-ci on aimerait comprimer l'image après qu'il soit construit. **Par contre, lors de l'intégration de la fonctionnalité de la base de données dans l'application nous avons remarqué que le logiciel qui fait la compression (** `docker-slim` **) a enlevé le driver ODBC, ce qui a fait en sorte que l'image n'était plus fonctionnel.** Pour cette raison, nous avons enlevé la partie de compression et on travaille sur une solution alternative pour réduire la taille d'image sans le briser.

7) Elle s'authentifie dans DockerHub à partir de `username` et `token` de notre équipe.

8) Elle ionvoie l'image sur DockerHub lorsque toutes les étapes précédantes ont réussi.


## Amélioration continue - points à améliorer

### Récupération des secrets de GitHub
On aimerait mettre en place des bonnes pratiques de sécurité dans notre projet et donc utiliser les secrets définis dans notre dépôt GitHub dans notre pipeline. Les secrets récupérés doivent en théorie être utilisés à l'aide de commande `${{ secrets.NOM_DU_SECRET }}`, mais pour l'instant l'équipe investigue pourquoi on n'est pas capable de le faire.

### Lancement des tests après le `build` d'image Docker
On aimerait ajouter une étape des tests juste après que l'image Docker soit construit pour vérifier si l'image est fonctionnel. 
Cette amélioration sera très utile puisque ça permet de s'assurer que l'image construit peut être lancé. L'importance de cette étape vient du fait que l'équipe a dû faire une session de déboguage pour comprendre pourquoi l'image qui a été construit avec succès et déployé sur DockerHub manquait un driver pour pouvoir être roulé.
