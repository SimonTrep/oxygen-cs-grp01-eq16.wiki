Les deux applications, Oxygène-CS et Métriques sont déployées dans un cluster Kubernetes.
Nous avons aussi déployé un cron job là-dedans.

Pour pouvoir visualiser la liste des déploiements, il suffit de taper dans l'invite de commande:
```kubectl get deploy```:

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/2c9c31a0-8ca5-4996-87de-3ecdb2200379)

Pour voir la liste des pods, il faut utiliser la commande ```kubectl get pods```:

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/8b1e375c-980c-42d2-88f1-7715cea72a4f)

On peut vérifier n'importe quand si les applications roulent bien dans le cloud en utilisant la commande pour décrire des logs ```kubectl logs -f nom_de_pod```, par exemple ```kubectl logs -f oxygen-app-6548789f6b-p7jlq```. Ainsi, on est capable de voir comment notre application s'exécute en temps réel:

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/f5eb6987-8a63-4a79-bcca-cfe4e1daae3b)

À noter que l'exécution de l'application Métriques en temps réel est légèrement différent, puisque l'application a besoin de savoir le mappage des ports. On vérifie le nom de service avec la commande ```kubectl get service```:
![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/2752f015-6a22-41b2-abab-067e5c088250)

Par la suite, on fait le port-forward ```kubectl port-forward svc/metrics-service 8000:6000```:

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/90b9a3ea-536c-453f-a1c8-e5d5c9f83bda)

Et on est capable de faire des requêtes:

![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/77163922/86fcfeb2-0b11-4986-8a86-0a3b0ce8fdaa)


