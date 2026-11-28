# Exercice 05 — Projet de synthèse : API de tâches multi-services

## Description

Cet exercice consiste à déployer une application multi-services avec Docker Compose. L'architecture est composée d'une API REST Flask exécutée avec Gunicorn, d'une base de données PostgreSQL, d'un reverse proxy Nginx et d'une interface d'administration Adminer.

L'objectif est de mettre en pratique la construction d'images, la persistance des données, l'isolation des réseaux, la gestion des dépendances et la disponibilité des services.

## Architecture

| Service | Technologie | Réseau | Port publié |
|---|---|---|---|
| proxy | Nginx | frontend | 8080:80 |
| api | Flask + Gunicorn | frontend, backend | Aucun |
| db | PostgreSQL | backend | Aucun |
| adminer | Adminer | backend | 8081:8080 |

## 1. Consultation des fichiers fournis

```bash
cd ~/tp-docker/ex5
ls -la
cat app/app.py
cat app/requirements.txt
cat db/init.sql
cat proxy/nginx.conf
```

Ces commandes permettent de consulter la structure du projet, le code de l'API, les dépendances Python, le script d'initialisation PostgreSQL et la configuration Nginx.

Résultat attendu : identification des différents composants de l'application.

## 2. Configuration des variables d'environnement

```bash
cp .env.example .env
```

Cette commande crée le fichier de configuration contenant les identifiants de la base de données à partir du modèle fourni.

Le fichier `.env` est exclu du dépôt Git afin de ne pas publier les identifiants.

## 3. Création des fichiers Docker

Les fichiers suivants ont été créés :

- `app/Dockerfile` : construction de l'image Python et lancement de Gunicorn.
- `docker-compose.yml` : définition des quatre services, des réseaux, du volume persistant et du healthcheck PostgreSQL.

Le projet Compose porte le nom `tp5`.

## 4. Validation et démarrage

```bash
docker compose config
docker compose up -d --build
docker compose ps
docker network ls
docker volume ls
```

Ces commandes permettent de valider la configuration, de construire l'image de l'API, de démarrer les services et de vérifier les ressources créées.

Résultat attendu : quatre conteneurs actifs, deux réseaux personnalisés et un volume PostgreSQL. La base de données doit atteindre l'état healthy avant le démarrage de l'API.

## 5. Test des opérations CRUD

### Affichage des tâches

```bash
curl http://localhost:8080/tasks
```

Résultat attendu : affichage des deux tâches initiales créées par le script SQL.

### Création d'une tâche

```bash
curl -X POST -H "Content-Type: application/json" -d '{"title":"Réviser Docker"}' http://localhost:8080/tasks
```

Cette commande crée une nouvelle tâche dans PostgreSQL.

Résultat attendu : retour de la tâche créée au format JSON.

### Modification d'une tâche

```bash
curl -X PUT http://localhost:8080/tasks/1/done
```

Cette commande marque la première tâche comme terminée.

Résultat attendu : la propriété done passe à true.

### Suppression d'une tâche

```bash
curl -X DELETE http://localhost:8080/tasks/2
```

Cette commande supprime la deuxième tâche.

Résultat attendu : réponse HTTP 204 sans contenu.

### Vérification

```bash
curl http://localhost:8080/tasks
```

Cette commande permet de vérifier les modifications effectuées dans la base.

## 6. Test de persistance

```bash
curl -X POST -H "Content-Type: application/json" -d '{"title":"Tester la persistance"}' http://localhost:8080/tasks
docker compose down
docker compose up -d
docker compose ps
curl http://localhost:8080/tasks
```

Ces commandes permettent de tester la conservation des données après la suppression et la recréation des conteneurs.

Résultat attendu : les tâches sont conservées grâce au volume PostgreSQL.

```bash
docker compose down -v
docker compose up -d
docker compose ps
curl http://localhost:8080/tasks
```

Cette seconde manipulation supprime également le volume.

Résultat attendu : les données précédentes disparaissent et les deux tâches initiales sont recréées par le script init.sql.

## 7. Test d'isolation des réseaux

```bash
docker run --rm --network tp5_frontend alpine ping -c 1 api
docker run --rm --network tp5_frontend alpine ping -c 1 db
docker run --rm --network tp5_backend alpine ping -c 1 proxy
```

Ces commandes vérifient la communication entre les services appartenant aux différents réseaux.

Résultats attendus :

| Test | Résultat |
|---|---|
| frontend vers api | Succès |
| frontend vers db | Échec |
| backend vers proxy | Échec |

## 8. Administration de la base de données

L'interface Adminer est accessible à l'adresse http://localhost:8081.

La connexion est effectuée avec PostgreSQL, le nom de serveur `db` et les identifiants définis dans le fichier `.env`.

Résultat attendu : accès à la table tasks et consultation des données.

## 9. Simulation d'une panne

```bash
docker compose stop db
docker compose ps -a
curl -i http://localhost:8080/tasks
```

Ces commandes permettent de simuler une indisponibilité de PostgreSQL.

Résultat attendu : réponse HTTP 503 indiquant que la base de données est indisponible.

```bash
docker compose start db
docker compose ps
curl -i http://localhost:8080/tasks
```

Ces commandes permettent de redémarrer PostgreSQL et de vérifier le rétablissement du service.

Résultat attendu : réponse HTTP 200 après le redémarrage de la base de données.

## 10. Améliorations supplémentaires

Les améliorations suivantes peuvent être apportées à l'architecture :

- Ajout d'un fichier `.dockerignore`.
- Exécution de l'API avec un utilisateur non root.
- Ajout d'un healthcheck au service API.

Commandes de vérification après application des améliorations :

```bash
docker compose up -d --build
docker compose ps
docker compose exec api whoami
curl http://localhost:8080/health
```

Résultat attendu : exécution de l'API avec l'utilisateur appuser et réponse positive de la route health.

## 11. Nettoyage

```bash
docker compose down -v
docker compose ps
docker network ls
docker volume ls
```

Ces commandes permettent de supprimer les conteneurs, les réseaux et le volume associés au projet, puis de vérifier leur suppression.

## Conclusion

Cet exercice a permis de déployer une architecture multi-services complète à l'aide de Docker Compose. Les tests réalisés permettent d'illustrer la persistance des données, l'isolation des réseaux, la communication entre services et la gestion des indisponibilités.

Docker Compose facilite ainsi le déploiement et la gestion d'une application conteneurisée composée de plusieurs services interdépendants.