## Choix technologiques
Nous avons opté pour utiliser GitHub Actions pour lancer notre pipeline CI/CD. Cette choix technologique est convénient, puisque tout notre code ainsi que le tableau Kanban sont déjà hébergés sur GitHub, ce qui facilite la gestion de CI/CD qui se fait à partir du GitHub aussi. 

## Étapes pipeline

Notre pipeline est lancée sur GitHub Actions à chaque fois qu'il y a un `push` dans la branche `main`. Mais étant donné que notre politique de branches ne permet pas aux collaborateurs de faire le faire sans avoir à passer par un `Pull Request` (PR), la pipeline est donc lancée à chaque fois qu'un PR est `merge`.

La pipeline comporte plusieurs étapes qu'elle fait en séquence:
1) Elle installe les dépendences nécessaires pour faire la vérification de lynting et de formatage du code par la suite dans le même `workflow`. Elle installe aussi les dépendences pour Python et la base de données qui est testé dans la pipeline.

2) Elle installe un driver ODBC pour la base de données. Sans ce driver, il n'est pas possible de rouler nos tests.

3) Elle exécute les tests avec `unittest` et s'arrête dès que un test échoue. Voir section [Tests unitaires](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/wiki/CI-CD#tests-unitaires) pour plus d'informations.

4) Elle fait la vérification de lynting avec `pylint` et s'arrête si cette étape a échoué. Voir section [Analyse de code statique et de formatage](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/wiki/CI-CD#analyse-de-code-statique-et-de-formatage) pour plus d'informations.

5) Elle fait la vérification de formatatge avec `black` et s'arrête si cette étape a échoué. Voir section [Analyse de code statique et de formatage](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/wiki/CI-CD#analyse-de-code-statique-et-de-formatage) pour plus d'informations.

6) Elle construit l'image Docker. Cette étape est toujours en train d'être améliorée puisque à cette étape-ci on aimerait comprimer l'image après qu'il soit construit. **Par contre, lors de l'intégration de la fonctionnalité de la base de données dans l'application nous avons remarqué que le logiciel qui fait la compression (** `docker-slim` **) a enlevé le driver ODBC, ce qui a fait en sorte que l'image n'était plus fonctionnel.** Pour cette raison, nous avons enlevé la partie de compression et on travaille sur une solution alternative pour réduire la taille d'image sans le briser. Voir section [Construction de l'image Docker](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/wiki/CI-CD#construction-de-limage-docker) pour plus d'informations.

7) Elle s'authentifie dans DockerHub à partir de `username` et `token` de notre équipe. Voir section [Déploiement de l'image sur DockerHub](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/wiki/CI-CD#d%C3%A9ploiement-de-limage-sur-dockerhub) pour plus d'informations.

8) Elle ionvoie l'image sur DockerHub lorsque toutes les étapes précédantes ont réussi. Voir section [Déploiement de l'image sur DockerHub](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/wiki/CI-CD#d%C3%A9ploiement-de-limage-sur-dockerhub) pour plus d'informations.

## Déclenchement pipeline
#### `Push` sur une branche `remote` quelconque
La pipeline est déclenché à chaque fois qu'il y a un `push` sur n'importe quelle branche `remote`. Un job nommé `test` avec les étapes de Tests, Analyse de lynting et de formatage sont exécutés:
![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/776b4ba0-343e-41b4-b1a3-003114591e29)
![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/cf96b17e-d18f-4981-8a73-4d63db6b822d)
![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/6c0715cc-4006-49de-9cd7-0232a8b91b5b)

#### `Push` sur la branche `main` via un `Pull request`

Lorsqu'il y a un `push` sur la branche `main` via un `Pull request` (notre politique de branches ne permet pas de `push` directement sur `main` sauf si le `push` est fait par le `owner` de notre dépôt GitHub), deux jobs sont exécutés l'un après l'autre: 
- un job nommé `test` avec les étapes de Tests, Analyse de lynting et de formatage
- un job nommé `deploy` qui se déclenche lorsque le job `test` a réussi
![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/1907043b-e84f-4e36-89c9-7d56522a1088)
![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/1a72fc21-3ca0-456b-acfa-b3ec4317a192)
![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/a78cd65a-a6cf-4306-ad1a-b61f1e4f79af)


## Tests unitaires
Les tests sont lancés en premier dans le pipeline pour pouvoir donner la rétroaction aux développeurs le plus vite possible et arrêter la pipeline pour qu'elle ne roule pas inutilement. Lorsque cette étape réussit, un message OK est affiché:
![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/0e5f86fd-506a-477a-ae3f-05b005b00dc8)

## Analyse de code statique et de formatage
Lorsque les tests unitaires passent, cette étape lance le vérificateur de lynting et de formatage et finit  par afficher les messages de succès lorsque la vérification réussit:
![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/c27fbcd9-41d5-4e74-b25d-27c02dd265e5)
 

## Construction de l'image Docker
Lorsque les tests unitaires passent ainsi que l'analyse de code statique et de formatage réussissent, cette étape finit par le message `DONE`:
![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/04ff8df1-e329-4fab-9cae-e29460ffb4e9)


## Déploiement de l'image sur DockerHub
Lorsque l'image a été construit avec succès, la pipeline lance une requête vers DockerHub avec nos identifiants pour cette plateforme et y déploie notre image:
![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/da15f002-b516-4e80-a495-c35a6e5c3803)
![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/5d9a1f31-7ece-4438-901f-76ad639375a0)


L'url vers notre dépôt DockerHub où se trouvent nos images publiés : https://hub.docker.com/repository/docker/log680eq16/oxygen-cs-grp01-eq16/general

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/c112d240-6a77-4f9a-b5e0-5d657074aa09)

## Exemples des `workflows` au déclenchement de pipeline
`Workflow` réussi:

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/884f87c1-5aab-4411-8dfa-23b2cd86341a)

`Workflow` échoué:
![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/be5e70b9-9d14-4023-a648-9d79b2e3d3e8)
À l'aide des logs, on est capable de déboguer le problème survenu. Dans le cas de cet exemple, les tests échouent puisque dans le code des tests, il y a un appel vers la base de données pour faire la connexion, mais la pipeline n'a pas de driver pour la base de données, donc elle s'arrête là. Le fix est donc d'ajouter l'étape d'installation de driver dans pipeline.

## Amélioration continue - points à améliorer

### Récupération des secrets de GitHub
~~On aimerait mettre en place des bonnes pratiques de sécurité dans notre projet et donc utiliser les secrets définis dans notre dépôt GitHub dans notre pipeline. Les secrets récupérés doivent en théorie être utilisés à l'aide de commande `${{ secrets.NOM_DU_SECRET }}`, mais pour l'instant l'équipe investigue pourquoi on n'est pas capable de le faire.~~

Fix trouvé!

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/d0da3833-911e-4c2f-a3da-0b23c9f2f950)

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/619d4d7e-bb39-4f00-a752-784f80a726e7)

Il reste seuelement mettre à jour le reste des variables, comme les secrets pour la base de données pour ne pas avoir de mots de passe dans notre code.

### Lancement des tests après le `build` d'image Docker
On aimerait ajouter une étape des tests juste après que l'image Docker soit construit pour vérifier si l'image est fonctionnel. 
Cette amélioration sera très utile puisque ça permet de s'assurer que l'image construit peut être lancé. L'importance de cette étape vient du fait que l'équipe a dû faire une session de déboguage pour comprendre pourquoi l'image qui a été construit avec succès et déployé sur DockerHub manquait un driver pour pouvoir être roulé.

