## Configuration

Pour pouvoir utiliser Kubernetes, il faut suivre les étapes suivantes:

- installer kubectl
- setter la variable d'environnement KUBECONFIG avec le chemin où vous avez mis le fichier kubeconf.yaml donné par le chargé de TP sur discord. Dans l'exemple ci-dessous, j'ai renommé ce fichier en ```config.yaml``` et l'avais mis dans le répertoire ```~/.kube/```:

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/d1a2f0c1-e178-4193-9a81-b654fab25069)

- valider que c'est bien installé avec ```kubectl config view```:

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/317a6db8-e14e-405d-b52d-1aee48ea49ef)

### Base de données

Aucune installation ou déploiement n'est nécéssaire pour la base de données. Celle-ci a été déployé lors du premier laboratoire sur la plateforme infonuagique Azure. Elle est disponible a travers une chaine de connexion SQL contenant les identifiants de la base de données.

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/58221264/89ffb3d3-9be2-429a-814a-55850f784e8d)



## Utilisation

Les deux applications, Oxygène-CS et Métriques sont déployées dans un cluster Kubernetes.
Nous avons aussi déployé un cron job là-dedans.

Pour pouvoir visualiser la liste des déploiements, il suffit de taper dans l'invite de commande:
```kubectl get deploy```:

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/2c9c31a0-8ca5-4996-87de-3ecdb2200379)

Pour voir la liste des pods, il faut utiliser la commande ```kubectl get pods```:

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/8b1e375c-980c-42d2-88f1-7715cea72a4f)

On peut vérifier n'importe quand si les applications roulent bien dans le cloud en utilisant la commande pour décrire des logs ```kubectl logs -f nom_de_pod```, par exemple ```kubectl logs -f oxygen-app-6548789f6b-p7jlq```. Ainsi, on est capable de voir comment notre application s'exécute en temps réel:

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/f5eb6987-8a63-4a79-bcca-cfe4e1daae3b)

À noter que l'exécution de l'application Métriques en temps réel est légèrement différente, puisque l'application a besoin de savoir le mappage des ports. On vérifie le nom de service avec la commande ```kubectl get service```:
![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/2752f015-6a22-41b2-abab-067e5c088250)

Par la suite, on fait le port-forward ```kubectl port-forward svc/metrics-service 8000:6000```:

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/90b9a3ea-536c-453f-a1c8-e5d5c9f83bda)

On est capable d'interagir avec l'application:

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/86fcfeb2-0b11-4986-8a86-0a3b0ce8fdaa)

## Automatisation

### Tâche chronique

L'équipe avait également comme mandat d'ajouter une tâche chronique pour sauvegarder l'état du tableau Kanban du projet Oxygen-cs. Pour se faire, nous avons dû modifier légèrement le code fourni qui décrit le "cron-job" pour avoir le résultat suivant:

`* * * * * sh /home/cronjob.sh http://metrics-service.team16-namespace.svc.microk8s:8000/snapshot/2 > /var/log/cron`

Les 5 * signifient que la tâche sera faite a chaque jour de la semaine. Le script bash contenue dans cronjob.sh et le "end-point" http://metrics-app:8000/snapshot/2 sera également appelé.

Une fois déployé nous pouvons observer le résultat suivant:

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/58221264/805847db-ea76-4e15-aa94-3bea01b630dc)

Le snapshot est correctement sauvegardé dans la base de données.

### Solution initiale 
Pour mettre en place la partie d'automatisation du déploiement de dernier image sur Kubernetes, nous avons d'abord créé une étape dans notre pipeline de déploiement qui se déclenchait après que les tests ont été exécutés avec succès et que la nouvelle version d'image a été mise dans DockerHub:

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/8f3d0842-ce76-41da-aa63-a07b01a3c8fc)

Par contre, nous nous sommes rendus compte que le GitHub Actions runner ne peut pas parler à notre cluster Kubernetes puisque ce dernier est seulement accessible à travers le VPN de l'ÉTS. Nous avons compris ainsi que cette solution ne peut pas être mise en place, puisque le GitHub runner reçoit toujours une erreur de _timeout_ du serveur:

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/d4ccfafd-7bdd-4ed1-a251-cca8418e684e)

### Solution finale 

Pour cette raison, nous avons implémenté une autre solution qui s'agit d'un script qui demande à chaque 10 secondes à DockerHub s'il y avait une nouvelle version de l'image qui a été _push_ dans le dépôt. La détection d'une nouvelle version se fait à travers la comparaison de sha:

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/9becc356-bb06-4cda-8ee6-9e348a30a1f8)

Si une nouvelle version d'image a été détectée dans le dépôt, le script tue le pod Kubernetes. Par la suite, Kubernetes part de nouveau un pod automatiquement (puisque dans le fichier YAML nous avons établit le nombre de ```replicas``` à 1):

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/5844d113-b1c1-479a-a7db-aa0bf931bfb8)

Ensuite, Kubernetes _pull_ l'image Docker puisque c'est comme ça qu'on a configuré notre _Deployment_, à l'aide de champ ```imagePullPolicy: Always```:

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/eea95f32-5b0a-4de6-b8f7-9149608b0e2f)

## Ressources

Pour se conformer aux exigences du laboratoire, nous avons ajouté des restrictions en termes de CPU et de mémoire dans _Deployment_ Kubernetes:
  
![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/a6cacc4f-20da-4d90-b03d-85434a2e1e95)

On est ainsi en dessous des limites établies dans le laboratoire, qui sont de 500Mi pour la mémoire et 500m pour le CPU.✅ 