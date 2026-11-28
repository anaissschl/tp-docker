# Exercice 04 — Docker Compose : premier projet

## Description

Cet exercice consiste à déployer une application multi-services à l'aide de Docker Compose. L'application est composée d'un serveur web Flask et d'une base de données Redis permettant de stocker un compteur de visites.

L'objectif est d'automatiser la création des conteneurs, la configuration du réseau et la persistance des données.

## 1. Consultation des fichiers fournis

```bash
cd ~/tp-docker/ex4
ls -R
cat app/app.py
cat app/requirements.txt
```

Ces commandes permettent de consulter la structure du projet, le code de l'application Flask et ses dépendances.

Résultat attendu : identification des fichiers sources et des bibliothèques Flask et Redis.

## 2. Création du Dockerfile

Création du fichier `app/Dockerfile` :

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 5000
CMD ["flask", "--app", "app", "run", "--host=0.0.0.0", "--port=5000"]
```

Ce fichier définit l'environnement Python, installe les dépendances et configure le démarrage du serveur Flask sur le port 5000.

## 3. Configuration Docker Compose

Création du fichier `docker-compose.yml` :

```yaml
services:
  web:
    build: ./app
    ports:
      - "5000:5000"
    environment:
      REDIS_HOST: redis
    depends_on:
      - redis

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis-data:/data

volumes:
  redis-data:
```

Cette configuration définit les deux services, leurs paramètres de démarrage, leur communication et le volume persistant utilisé par Redis.

## 4. Validation et démarrage

```bash
docker compose config
docker compose up -d --build
docker compose ps
```

- `docker compose config` : vérifie la configuration Compose.
- `docker compose up -d --build` : construit l'image et démarre les services en arrière-plan.
- `docker compose ps` : affiche l'état des services.

Résultat attendu : les services web et redis sont actifs.

## 5. Test de l'application

```bash
curl http://localhost:5000/
```

Cette commande envoie une requête HTTP au serveur Flask. Elle est exécutée trois fois afin de vérifier l'incrémentation du compteur.

Résultats attendus :

```text
Bonjour ! Cette page a été vue 1 fois.
Bonjour ! Cette page a été vue 2 fois.
Bonjour ! Cette page a été vue 3 fois.
```

## 6. Consultation des journaux et vérification de Redis

```bash
docker compose logs -f web
docker compose exec redis redis-cli GET visites
```

La première commande permet de consulter les journaux du serveur Flask en temps réel. La seconde permet de récupérer directement la valeur du compteur stockée dans Redis.

Résultat attendu : affichage des requêtes HTTP et de la valeur du compteur.

## 7. Test de persistance

### Arrêt sans suppression du volume

```bash
docker compose down
docker volume ls
docker compose up -d
curl http://localhost:5000/
```

Ces commandes permettent d'arrêter puis de recréer les services tout en conservant le volume Redis.

Résultat attendu : le compteur reprend à partir de sa valeur précédente.

### Arrêt avec suppression du volume

```bash
docker compose down -v
docker volume ls
docker compose up -d
curl http://localhost:5000/
```

L'option `-v` supprime également le volume associé au projet.

Résultat attendu : le compteur est réinitialisé et la première visite affiche la valeur 1.

## 8. Inspection du réseau

```bash
docker network ls
docker network inspect ex4_default
```

Ces commandes permettent d'identifier le réseau automatiquement créé par Docker Compose et de consulter les informations relatives aux conteneurs connectés.

Résultat attendu : les services web et redis appartiennent au même réseau Docker.

## 9. Nettoyage

```bash
docker compose down -v
docker compose ps
docker volume ls
docker network ls
```

Ces commandes permettent de supprimer les conteneurs, le réseau et le volume associés à l'exercice, puis de vérifier leur suppression.

## Conclusion

Cet exercice a permis de déployer une application composée de plusieurs services à l'aide de Docker Compose, d'automatiser leur configuration et de tester la persistance des données Redis. Docker Compose simplifie ainsi la gestion des applications conteneurisées en centralisant leur configuration dans un seul fichier YAML.