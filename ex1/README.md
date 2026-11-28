# Exercice 01 — Docker simple et interaction

## Description

Cet exercice porte sur la prise en main de Docker : lancement de conteneurs interactifs et en arrière-plan, inspection de leur état, modification d’un serveur web et construction d’une image Python personnalisée.

Environnement : Windows, WSL2 et Docker Desktop. Les commandes sont exécutées depuis la racine `~/tp-docker`, sauf indication contraire.

## Partie A — Vérification de Docker

### Vérifier l’installation

```bash
docker --version
docker info
```

**Rôle :** Afficher la version du client et les informations du moteur Docker.

**Résultat attendu :** Le client et le serveur sont accessibles ; leurs versions sont affichées.

### Lancer un premier conteneur

```bash
docker run hello-world
```

**Rôle :** Télécharger l’image si nécessaire, créer un conteneur et exécuter son programme de test.

**Résultat attendu :** Le message `Hello from Docker!` apparaît puis le conteneur s’arrête.

## Partie B — Conteneur interactif

### Créer un conteneur Alpine

```bash
docker run -it --name alpine1 alpine sh
```

**Rôle :** Créer un conteneur nommé alpine1 et ouvrir un shell interactif.

**Résultat attendu :** Une invite de commande `/ #` apparaît.

### Explorer le conteneur et créer un fichier

```bash
cat /etc/os-release
hostname
whoami
ps
touch /fichier-test
ls /
exit
```

**Rôle :** Depuis le shell du conteneur : identifier le système, le nom d’hôte, l’utilisateur et les processus, créer un fichier, puis quitter.

**Résultat attendu :** Alpine est identifié, l’utilisateur est généralement root, le fichier apparaît et le conteneur s’arrête après exit.

### Lister les conteneurs

```bash
docker ps
docker ps -a
```

**Rôle :** Lister les conteneurs actifs, puis tous les conteneurs.

**Résultat attendu :** alpine1 apparaît dans la seconde liste avec un état arrêté.

### Redémarrer le même conteneur

```bash
docker start -ai alpine1
ls /
exit
```

**Rôle :** Redémarrer alpine1 en mode interactif, vérifier son contenu puis quitter.

**Résultat attendu :** Le fichier fichier-test est toujours présent.

### Supprimer et recréer le conteneur

```bash
docker rm alpine1
docker run -it --name alpine1 alpine sh
ls /
exit
```

**Rôle :** Supprimer l’ancien conteneur, en créer un nouveau avec la même image et vérifier son contenu.

**Résultat attendu :** Le fichier fichier-test a disparu.

### Tester un conteneur temporaire

```bash
docker run -it --rm alpine sh
exit
docker ps -a
```

**Rôle :** Lancer un conteneur supprimé automatiquement à la sortie du shell, puis vérifier la liste.

**Résultat attendu :** Le conteneur temporaire ne figure plus dans la liste.

## Partie C — Serveur web Nginx

### Démarrer le serveur

```bash
docker run -d --name web -p 8080:80 nginx
```

**Rôle :** Démarrer Nginx en arrière-plan et associer le port 8080 de l’hôte au port 80 du conteneur.

**Résultat attendu :** La page Welcome to nginx! est accessible sur http://localhost:8080.

### Suivre les journaux

```bash
docker logs -f web
```

**Rôle :** Afficher les nouvelles entrées des journaux pendant le rechargement de la page. Quitter avec Ctrl+C.

**Résultat attendu :** Les requêtes HTTP apparaissent dans le terminal ; le serveur reste actif.

### Modifier la page depuis le conteneur

```bash
docker exec -it web bash
echo "<h1>Bonjour TP Docker</h1>" > /usr/share/nginx/html/index.html
exit
```

**Rôle :** Ouvrir un shell dans web, remplacer sa page HTML puis quitter.

**Résultat attendu :** Après actualisation, le navigateur affiche Bonjour TP Docker.

### Inspecter les ressources et le réseau

```bash
docker top web
docker stats --no-stream
docker inspect web
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web
docker port web
```

**Rôle :** Consulter les processus, les ressources, les métadonnées, l’adresse IP interne et le mapping des ports.

**Résultat attendu :** Les processus Nginx, les statistiques, une IP interne et le mapping 8080:80 sont affichés.

### Tester la perte de la modification

```bash
docker stop web && docker rm web
docker run -d --name web -p 8080:80 nginx
```

**Rôle :** Arrêter et supprimer web, puis le recréer à partir de l’image originale.

**Résultat attendu :** La page Nginx d’origine réapparaît.

## Partie D — Construction d’une image Python

### Créer le Dockerfile

```bash
code ex1/app/Dockerfile
```

**Rôle :** Créer le fichier contenant les instructions FROM python:3.12-slim, WORKDIR /app, COPY hello.py . et CMD ["python", "hello.py"].

**Résultat attendu :** Le Dockerfile est enregistré à côté de hello.py.

### Construire et lister les images

```bash
docker build -t quiz:1.0 ex1/app
docker images
```

**Rôle :** Construire l’image à partir du Dockerfile et vérifier sa présence.

**Résultat attendu :** L’image quiz:1.0 apparaît dans la liste.

### Tester sans mode interactif

```bash
docker run quiz:1.0
docker ps -a
```

**Rôle :** Exécuter le quiz sans maintenir l’entrée standard ouverte, puis observer son état.

**Résultat attendu :** Le programme rencontre une EOFError lors de input() et le conteneur s’arrête.

### Exécuter le quiz interactif

```bash
docker run -it --rm quiz:1.0
```

**Rôle :** Permettre la saisie du nom et des réponses au quiz.

**Résultat attendu :** Le quiz affiche le mode dev et un score sur 3.

### Tester une variable d’environnement

```bash
docker run -it --rm -e APP_ENV=prod quiz:1.0
```

**Rôle :** Passer la variable APP_ENV au programme Python.

**Résultat attendu :** Le quiz affiche prod et le message de mode production en fin d’exécution.

## Nettoyage

### Supprimer les conteneurs de test

```bash
docker rm -f web alpine1 2>/dev/null
docker ps -a
```

**Rôle :** Supprimer les conteneurs nommés utilisés dans l’exercice et vérifier l’état final.

**Résultat attendu :** web et alpine1 ne figurent plus dans la liste ; les images restent disponibles.

## Conclusion

Cet exercice a permis de distinguer une image d’un conteneur, de manipuler leur cycle de vie et de construire une image personnalisée. Il a également mis en évidence la perte des modifications locales lors de la suppression d’un conteneur.
