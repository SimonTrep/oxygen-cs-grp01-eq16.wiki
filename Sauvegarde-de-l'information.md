## Base de données

Comme pour la repository "metrics", nous utilisons la base de données Azure déjà mise en place.

Pour plus d'information sur cette base de données et la justification du choix de l'équipe [cliquez ici](https://github.com/SimonTrep/metrics-grp1-eq16-a23/wiki/Base-de-donn%C3%A9es) 

## Données sauvegardées

Comme exigée, une sauvegarde de la température ainsi qu'un timestamp est sauvegardé a chaque "tick".  Nous récupérons l'information provenant de l'API HVAC afin de la sauvegarder dans la base de données de l'équipe.
![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/58221264/f4fa6cf0-65e0-4846-bfe3-dd752aed33f9)

Une sauvegarde des actions posées est également faite quand un événement survient. Nous récupérons l'information provenant de l'API HVAC afin de la sauvegarder dans la base de données de l'équipe.
![image](https://github.com/SimonTrep/oxygen-cs-grp01-eq16/assets/58221264/74689d3c-74ce-410c-8e4e-01446b4cf509)

