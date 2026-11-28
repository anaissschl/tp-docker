# Exercice 02 — Les volumes Docker

## Description

Cet exercice étudie la persistance des données à travers les volumes nommés, le partage de fichiers entre conteneurs, les bind mounts et la sauvegarde d’une base PostgreSQL.

Environnement : Windows, WSL2 et Docker Desktop. Les commandes sont exécutées depuis la racine `~/tp-docker`, sauf indication contraire.

## Partie A — Sans volume

### Créer une donnée locale

```bash
docker run --name sans-volume alpine sh -c "echo 'donnée importante' > /data.txt && cat /data.txt"
```

**Rôle :** Créer et lire un fichier dans la couche modifiable d’un conteneur.

**Résultat attendu :** Le texte donnée importante est affiché.

### Supprimer et vérifier

```bash
docker rm sans-volume
docker run --rm alpine cat /data.txt
```

**Rôle :** Supprimer le conteneur et tenter de lire le fichier depuis un nouveau conteneur.

**Résultat attendu :** Erreur attendue : No such file or directory.

## Partie B — Volume nommé

### Créer et inspecter le volume

```bash
docker volume create mes-donnees
docker volume ls
docker volume inspect mes-donnees
```

**Rôle :** Créer un espace de stockage géré par Docker, le lister et consulter ses métadonnées.

**Résultat attendu :** Le volume mes-donnees apparaît avec son nom et son Mountpoint.

### Écrire puis relire depuis un autre conteneur

```bash
docker run --rm -v mes-donnees:/data alpine sh -c "echo 'persistant' > /data/message.txt"
docker run --rm -v mes-donnees:/data alpine cat /data/message.txt
```

**Rôle :** Monter le même volume dans deux conteneurs temporaires successifs.

**Résultat attendu :** Le second conteneur affiche persistant.

### Partager le volume simultanément

```bash
docker run -dit --name container-a -v mes-donnees:/data alpine
docker run -dit --name container-b -v mes-donnees:/data alpine
docker ps
```

**Rôle :** Démarrer deux conteneurs qui montent le même volume. Les noms container-a et container-b remplacent a et b, refusés par le moteur Docker utilisé.

**Résultat attendu :** Les deux conteneurs apparaissent actifs.

### Écrire depuis A et lire depuis B

```bash
docker exec container-a sh -c "echo 'écrit par a' > /data/from-a.txt"
docker exec container-b cat /data/from-a.txt
```

**Rôle :** Tester le partage de fichiers entre les deux conteneurs.

**Résultat attendu :** Le second conteneur affiche écrit par a.

## Partie C — Bind mount

### Servir le dossier local avec Nginx

```bash
docker run -d --name site -p 8081:80 -v "$(pwd)/ex2/site:/usr/share/nginx/html:ro" nginx
```

**Rôle :** Monter le dossier local ex2/site en lecture seule et publier le serveur sur le port 8081.

**Résultat attendu :** La page est accessible sur http://localhost:8081.

### Modifier la page locale

```bash
code ex2/site/index.html
```

**Rôle :** Modifier le titre dans VS Code, enregistrer et actualiser le navigateur (Ctrl+F5).

**Résultat attendu :** La modification apparaît sans redémarrer Nginx.

### Tester la lecture seule

```bash
docker exec site sh -c "echo test > /usr/share/nginx/html/test.txt"
```

**Rôle :** Tenter une écriture depuis le conteneur dans le dossier monté avec :ro.

**Résultat attendu :** Erreur attendue : Read-only file system.

## Partie D — Persistance PostgreSQL

### Démarrer PostgreSQL

```bash
docker run -d --name pg -e POSTGRES_PASSWORD=secret -v pgdata:/var/lib/postgresql/data postgres:16-alpine
docker ps
docker volume ls
docker exec pg pg_isready -U postgres
```

**Rôle :** Démarrer PostgreSQL 16 avec un volume de données et vérifier sa disponibilité. Le mot de passe est celui de démonstration du TP.

**Résultat attendu :** pg est actif, pgdata existe et PostgreSQL indique accepting connections lorsqu’il est prêt.

### Ouvrir une session SQL

```bash
docker exec -it pg psql -U postgres
```

**Rôle :** Se connecter au client PostgreSQL dans le conteneur.

**Résultat attendu :** L’invite postgres=# apparaît.

### Créer la table et insérer les données

```sql
CREATE TABLE etudiants (id SERIAL PRIMARY KEY, nom TEXT);
INSERT INTO etudiants (nom) VALUES ('Amine'), ('Lina');
SELECT * FROM etudiants;
\q
```

**Rôle :** Depuis psql, créer la table, insérer deux étudiants, afficher les lignes puis quitter.

**Résultat attendu :** La table affiche Amine et Lina avec leurs identifiants.

### Recréer PostgreSQL et vérifier la persistance

```bash
docker rm -f pg
docker volume ls
docker run -d --name pg -e POSTGRES_PASSWORD=secret -v pgdata:/var/lib/postgresql/data postgres:16-alpine
docker exec pg pg_isready -U postgres
docker exec -it pg psql -U postgres -c "SELECT * FROM etudiants;"
```

**Rôle :** Supprimer puis recréer le conteneur avec le même volume ; attendre que PostgreSQL soit prêt avant la requête.

**Résultat attendu :** Le volume reste présent et les deux étudiants sont retrouvés.

### Inspecter le stockage

```bash
docker volume inspect pgdata
docker volume inspect -f '{{.Mountpoint}}' pgdata
```

**Rôle :** Afficher les métadonnées et le chemin du volume.

**Résultat attendu :** Le chemin est généralement /var/lib/docker/volumes/pgdata/_data, dans l’environnement Linux du moteur Docker Desktop.

## Partie E — Sauvegarde

### Arrêter la base et créer une archive

```bash
docker stop pg
docker run --rm -v pgdata:/data:ro -v "$(pwd):/backup" alpine tar -czf /backup/pgdata-backup.tgz -C /data .
```

**Rôle :** Arrêter PostgreSQL pour obtenir une sauvegarde physique cohérente, monter le volume en lecture seule et compresser son contenu dans le dossier du TP.

**Résultat attendu :** Le fichier pgdata-backup.tgz est créé.

### Vérifier la sauvegarde

```bash
ls -lh pgdata-backup.tgz
tar -tzf pgdata-backup.tgz | head -20
```

**Rôle :** Vérifier la présence et la taille de l’archive et afficher les premières entrées.

**Résultat attendu :** L’archive existe et contient les fichiers PostgreSQL.

## Nettoyage

### Supprimer les ressources de l’exercice

```bash
docker rm -f pg site container-a container-b
docker volume rm mes-donnees pgdata
docker ps -a
docker volume ls
```

**Rôle :** Supprimer les conteneurs puis les volumes du TP et vérifier l’état final.

**Résultat attendu :** Les ressources concernées disparaissent ; l’archive locale reste disponible et est ignorée par Git.

## Conclusion

Les volumes nommés permettent de conserver des données indépendamment des conteneurs. Les bind mounts facilitent le développement en partageant directement les fichiers locaux. La sauvegarde du volume permet de conserver une copie des données avant le nettoyage.
