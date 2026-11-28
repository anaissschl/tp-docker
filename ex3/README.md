# Exercice 03 — Les réseaux Docker

## Description

Cet exercice porte sur la communication par adresse IP et par nom, la création de réseaux personnalisés, la publication des ports et l’isolation entre conteneurs.

Environnement : Windows, WSL2 et Docker Desktop. Les commandes sont exécutées depuis la racine `~/tp-docker`, sauf indication contraire.

## Partie A — Découverte

### Lister et inspecter les réseaux

```bash
docker network ls
docker network inspect bridge
```

**Rôle :** Lister les réseaux et consulter la configuration du bridge par défaut.

**Résultat attendu :** Les réseaux bridge, host et none sont visibles, ainsi que le sous-réseau et la passerelle de bridge.

## Partie B — Bridge par défaut

### Créer deux conteneurs

```bash
docker run -dit --name c1 alpine
docker run -dit --name c2 alpine
docker ps
```

**Rôle :** Démarrer deux conteneurs Alpine sur le réseau bridge par défaut.

**Résultat attendu :** c1 et c2 sont actifs.

### Récupérer l’adresse IP

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' c2
```

**Rôle :** Afficher l’adresse IP interne de c2.

**Résultat attendu :** Une adresse IP est affichée, à utiliser dans le test suivant.

### Tester par IP puis par nom

```bash
docker exec c1 ping -c 2 <IP_DE_C2>
docker exec c1 ping -c 2 c2
```

**Rôle :** Remplacer <IP_DE_C2> par l’adresse obtenue, puis tester la résolution du nom c2.

**Résultat attendu :** Le ping par IP réussit ; le ping par nom échoue normalement avec bad address.

### Supprimer les conteneurs

```bash
docker rm -f c1 c2
```

**Rôle :** Libérer les noms des conteneurs avant leur recréation.

**Résultat attendu :** c1 et c2 sont supprimés.

## Partie C — Réseau personnalisé

### Créer le réseau

```bash
docker network create tp-net
docker network ls
```

**Rôle :** Créer un réseau bridge personnalisé et vérifier sa présence.

**Résultat attendu :** tp-net apparaît dans la liste.

### Connecter les deux conteneurs

```bash
docker run -dit --name c1 --network tp-net alpine
docker run -dit --name c2 --network tp-net alpine
docker ps
```

**Rôle :** Démarrer les deux conteneurs sur tp-net.

**Résultat attendu :** c1 et c2 sont actifs et connectés au réseau.

### Tester le DNS et inspecter le réseau

```bash
docker exec c1 ping -c 2 c2
docker network inspect tp-net
```

**Rôle :** Tester la communication par nom et consulter les conteneurs connectés.

**Résultat attendu :** Le ping réussit grâce au DNS intégré ; les deux adresses IP apparaissent dans l’inspection.

### Supprimer les conteneurs de test

```bash
docker rm -f c1 c2
```

**Rôle :** Supprimer les deux conteneurs sans supprimer tp-net.

**Résultat attendu :** Le réseau reste disponible.

## Partie D — Serveur web et client

### Lancer Nginx sans publication de port

```bash
docker run -d --name web --network tp-net -v "$(pwd)/ex3/web:/usr/share/nginx/html:ro" nginx
```

**Rôle :** Connecter Nginx à tp-net et monter la page locale en lecture seule.

**Résultat attendu :** Le serveur fonctionne sur son port interne 80.

### Tester depuis un conteneur client

```bash
docker run --rm --network tp-net alpine wget -qO- http://web
```

**Rôle :** Récupérer la page Nginx depuis un conteneur temporaire du même réseau.

**Résultat attendu :** Le HTML contenant Réponse du conteneur "web" s’affiche. Depuis Windows, http://localhost:8082 ne répond pas à ce stade.

### Publier le port du serveur

```bash
docker rm -f web
docker run -d --name web --network tp-net -p 8082:80 -v "$(pwd)/ex3/web:/usr/share/nginx/html:ro" nginx
```

**Rôle :** Recréer le serveur en associant le port 8082 de l’hôte au port 80 du conteneur.

**Résultat attendu :** La page devient accessible sur http://localhost:8082.

## Partie E — Isolation des réseaux

### Créer un second réseau et tester l’isolation

```bash
docker network create autre-net
docker run -dit --name intrus --network autre-net alpine
docker exec intrus ping -c 2 web
```

**Rôle :** Créer un conteneur sur un réseau distinct et tenter de joindre web par son nom.

**Résultat attendu :** Le ping échoue : les conteneurs ne partagent pas de réseau.

### Connecter intrus à tp-net

```bash
docker network connect tp-net intrus
docker exec intrus ping -c 2 web
```

**Rôle :** Ajouter une deuxième connexion réseau au conteneur intrus et retester.

**Résultat attendu :** Le ping réussit.

### Déconnecter intrus de tp-net

```bash
docker network disconnect tp-net intrus
docker exec intrus ping -c 2 web
```

**Rôle :** Retirer la connexion à tp-net et vérifier de nouveau la communication.

**Résultat attendu :** Le ping échoue à nouveau.

## Schéma des réseaux

```mermaid
flowchart LR
    subgraph T[tp-net]
        W[web - Nginx]
    end
    subgraph A[autre-net]
        I[intrus - Alpine]
    end
    I -.->|Avant et après déconnexion : échec| W
    I -->|Connexion supplémentaire à tp-net : succès| W
```

Le conteneur intrus reste sur autre-net pendant sa connexion supplémentaire à tp-net.

## Nettoyage

### Supprimer les ressources de l’exercice

```bash
docker rm -f web intrus c1 c2 2>/dev/null
docker network rm tp-net autre-net
docker ps
docker network ls
```

**Rôle :** Supprimer les conteneurs concernés et les deux réseaux personnalisés.

**Résultat attendu :** tp-net et autre-net disparaissent ; les réseaux par défaut et ceux des autres projets sont conservés.

## Conclusion

Les réseaux personnalisés facilitent la communication entre conteneurs grâce à la résolution des noms. La publication des ports rend les services accessibles depuis l’hôte, tandis que la séparation des réseaux permet de limiter les communications entre services.
