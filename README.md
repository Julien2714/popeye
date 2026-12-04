# Popeye — étape 1

Cette étape met en conteneurs la page de vote **Poll** et la file d’attente **Redis**. Le code fourni de Worker et Result se trouve déjà dans le dépôt, avec le schéma PostgreSQL. [Documentation de l’application](APPLICATION.md)

## Construire et démarrer

Installe Docker avec Docker Compose, démarre Docker, puis ouvre un terminal à la racine du dépôt.

```sh
docker compose config
docker compose build --no-cache
docker compose up -d
docker compose ps
```

La première commande affiche la configuration interprétée. La deuxième reconstruit l’image Poll en exécutant chaque étape du Dockerfile, comme demandé à la soutenance. Compose démarre ensuite les deux services en arrière-plan.

## Vérifier un vote

1. Ouvre [localhost:8080](http://localhost:8080) et clique sur une option.
2. Ouvre [localhost:8080/readyz](http://localhost:8080/readyz). La réponse attendue est `ok`, ce qui indique que Poll peut joindre Redis.
3. Lis les votes en attente avec `docker compose exec redis redis-cli LRANGE votes 0 -1`. Redis affiche un message JSON par vote, avec `voter_id` et `vote`. La valeur de `vote` est une lettre de `a` à `d`.

En cas d’erreur, `docker compose logs poll redis` affiche les journaux. Pour arrêter la démonstration, utilise `docker compose down`.

## Comprendre les choix

| Choix | Pourquoi |
|---|---|
| `python:3.14-slim` | L’application demande Python 3.14. La variante slim fournit une base plus légère. |
| Installation des dépendances avant la copie du code | Pendant les itérations, Docker peut réutiliser cette couche si seul le code change. |
| Gunicorn et utilisateur non privilégié | Gunicorn sert l’application Flask. Le port interne 8000 permet au processus de tourner avec un UID dédié. |
| `127.0.0.1:8080:8000` | Le navigateur utilise le port 8080 de la machine. Docker transmet la requête au port 8000 du conteneur Poll. |
| `REDIS_HOST: redis` | Sur le réseau Compose, le nom du service `redis` est l’adresse utilisée par Poll. Redis écoute sur le port 6379. |
| `redis-cli ping` et `service_healthy` | Compose attend que Redis réponde avant de lancer Poll. |

Redis utilise l’image officielle et son port reste accessible sur le réseau Compose. Cette démo locale fonctionne sans mot de passe. À l’étape suivante, PostgreSQL, Worker et Result liront un mot de passe fourni au lancement, par exemple depuis un fichier `.env` local ignoré par Git.

## Ce qui se passe après le clic

Le navigateur envoie une requête HTTP `POST /` à Poll. Flask lit l’option et l’identifiant du votant. Poll utilise `RPUSH` pour ajouter le message au bout de la liste Redis `votes`. Dans le déploiement complet, Worker lira cette liste avec `BLPOP` et enregistrera le vote dans PostgreSQL. Result interrogera ensuite PostgreSQL pour afficher les totaux.
