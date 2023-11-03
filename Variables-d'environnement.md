Pour que notre application soit plus flexible, nous avons utilisé des variables d'environnement suivants:
- `HOST` : Lien url vers le sitet de HVAC Simulator
- `TOKEN`: Token qui nous a été donné par le chargé de laboratoire
- `DATABASE_SERVER_NAME` : Nom de serveur de la base de données où on stocke les données réçu de HVAC Simulator
- `DATABASE_NAME` : Nom de la base de donnée
- `USER_NAME` : Nom de l'utilisateur de la base de données
- `USER_PASSWORD` : Mot de passe de la base de donnée de l'utilisateur
- `TICKETS` : La fréquence à laquelle on réçoit les données
- `T_MAX` : Température maximale que la pièce puisse atteindre
- `T_MIN` : Température minimale que la pièce puisse atteindre


Ces variables d'environnement ont été mis dans un fichier `.env`. Ce fichier n'est pas `push` sur GitHub pour des raisons de sécurité.

Pour pouvoir utiliser ces variables, on utilise dans le code une librarie `dotenv` dont la méthode `load_dotenv` qui permet de charger les variables trouvés dans `.env` pour que l'application puisse les utiliser par la suite. Lorsqu'ils ont chargés, l'application les récupère avec la méthode `os.getenv("NOM_DE_VARIABLE")`.


Avoir ces variables d'environnements nous permet aussi de rouler nos images Docker de façons différentes en passant un paramètre `--env=file` un fichier contenant des variables souhaités. Par exemple:
`docker run --env-file=.env oxygen-cs:latest`