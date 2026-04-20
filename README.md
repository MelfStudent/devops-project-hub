# Exercices Docker — Formation pratique

Ce document regroupe les réponses aux exercices de la formation pratique Docker.

---

## Exercice 1 — Premier contact avec Docker

### 1.3 Vérification du conteneur
**Question :** Quelle commande permet de lister uniquement les conteneurs en cours d'exécution ?  
**Réponse :** `docker ps`

### 1.4 Accès local
**Question :** Ouvrez http://localhost:8080 dans votre navigateur (ou avec curl). Que voyez-vous ?  
**Réponse :** On voit la page d'accueil par défaut de Nginx ("Welcome to nginx!").


### 1.6 Arrêt et listing
**Question :** Arrêtez le conteneur mon-nginx sans le supprimer. Puis listez tous les conteneurs (y compris arrêtés). Quelle est la différence avec la commande de la question 1.3 ?  
**Réponse :** La commande `docker ps` n’affiche que les conteneurs actifs alors que la commande `docker ps -a` affiche tous les conteneurs existants, même ceux qui sont arrêtés.

### 1.8 Auto-suppression
**Question :** Quelle commande aurait permis de lancer le conteneur de façon à ce qu'il soit automatiquement supprimé à l'arrêt ?  
**Réponse :** `docker run -d --name mon-nginx --rm -p 8080:80 nginx:alpine`

---

## Exercice 2 — Construire sa première image avec un Dockerfile

### 2.5 Analyse de la taille
**Question :** Listez les images locales. Quelle est la taille de mon-site:v1 ? Comparez avec nginx:alpine.  
**Réponse :** La taille est pratiquement identique à celle de l'image source `nginx:alpine` grâce au système de **layers** :
- **Réutilisation** : L'image pointe vers les couches existantes de l'image de base.
- **Légèreté** : Seul le fichier `index.html` est ajouté (quelques octets).
- **Partage** : Plusieurs versions partagent la même base sur le disque.

### 2.6 Inspection des layers
**Question :** Inspectez les layers de l'image avec `docker history mon-site:v1`. Combien de layers ont été ajoutés par rapport à l'image de base ?  
**Réponse :** 2 layers ont été ajoutés :
1. Le layer `COPY` (~24.6 kB) : contient le fichier `index.html`.
2. Le layer `EXPOSE` (0 B) : définit le port sans poids additionnel.

### 2.7 Cache Docker
**Question :** Modifiez index.html. Reconstruisez l'image avec le tag `monsite:v2`. Quelle étape a été rechargée depuis le cache ? Quelle étape a été réexécutée ?  
**Réponse :** 
- **Cache utilisé** : `FROM nginx:alpine` (Step 1).
- **Réexécutée** : `COPY index.html ...` (Step 2) car Docker détecte la modification du fichier.

---

## Exercice 3 — Volumes et persistance des données

### 3.1 Éphémérité
**Question :** Créez un fichier dans un conteneur sans volume, quittez, et relancez. Le fichier existe-t-il ?  
**Réponse :** Non. Sans volume, le système de fichiers est éphémère. Le flag `--rm` supprime le conteneur et ses données à l'arrêt.

### 3.2 Bind Mount
**Question :** Montez un dossier local dans `/usr/share/nginx/html`. Modifiez le fichier sur l'hôte. Que constatez-vous ?  
**Réponse :** Le changement est visible immédiatement sans redémarrer ou reconstruire le conteneur.

### 3.5 Volumes nommés
**Question :** Lancez un nouveau conteneur avec le même volume. Le fichier existe-t-il ? Qu'est-ce que cela démontre ?  
**Réponse :** Oui. Cela démontre que les **volumes nommés** ont un cycle de vie indépendant des conteneurs.

### 3.6 Stockage physique
**Question :** Où Docker stocke-t-il physiquement les volumes sur Linux ?  
**Réponse :** Dans `/var/lib/docker/volumes/`.

### 3.7 Suppression de volume
**Question :** Quelle précaution faut-il prendre avant de supprimer un volume ?  
**Réponse :** S'assurer qu'aucun conteneur (même arrêté) n'est rattaché à ce volume.

---

## Exercice 4 — Réseaux Docker

### 4.1 Réseaux par défaut
**Question :** Quels sont les trois réseaux créés par défaut ?  
**Réponse :** `bridge`, `host`, et `none`.

### 4.4 DNS interne
**Question :** Pourquoi peut-on utiliser le nom `serveur-web` plutôt qu'une adresse IP ?  
**Réponse :** Sur un réseau bridge personnalisé, Docker active un **serveur DNS interne** permettant la résolution par nom de conteneur.

### 4.5 Isolation réseau
**Question :** Essayez de joindre `serveur-web` depuis un conteneur sur le réseau par défaut. Que se passe-t-il ?  
**Réponse :** La commande échoue (`bad address`). Le réseau par défaut n'a pas de DNS automatique et est isolé des réseaux personnalisés.

### 4.6 Connexion à chaud
**Question :** Quelle commande permet de connecter un conteneur à un réseau après son démarrage ?  
**Réponse :** `docker network connect mon-reseau client-externe`

---

## Exercice 5 — Containeriser un serveur Flask

### 5.3 Optimisation du cache
**Question :** Pourquoi copier `requirements.txt` avant les sources ?  
**Réponse :** Pour maximiser l'utilisation du cache Docker. Les dépendances changent moins souvent que le code ; ainsi, `pip install` n'est réexécuté que si les dépendances sont modifiées.

### 5.6 Variables d'environnement
**Question :** Quelle valeur s'affiche sans passer `APP_ENV` ? D'où vient-elle ?  
**Réponse :** "développement". Elle provient de la valeur par défaut définie dans le code Python : `os.environ.get("APP_ENV", "développement")`.

### 5.7 Réduction de taille
**Question :** Comment réduire la taille de l'image (2 pistes) ?  
**Réponse :**
1. Utiliser une base plus légère comme `python:3.12-alpine`.
2. Supprimer les fichiers inutiles (`.pyc`, `__pycache__`) lors du build.

---

## Exercice 6 — Docker Compose : stack multi-services

### 6.5 Démarrage de la stack
**Question :** Démarrez la stack en arrière-plan avec une seule commande. Quelle est-elle ?  
**Réponse :** `docker compose up -d`

### 6.6 Interaction avec Redis
**Question :** Le compteur s'incrémente-t-il ? Que se passe-t-il sur `/reset` ?  
**Réponse :** Le compteur s'incrémente bien car Flask communique avec Redis. Le `/reset` remet la valeur à zéro dans la base Redis.

### 6.7 Persistance Compose
**Question :** Après un `down` puis `up`, le compteur repart-il de zéro ?  
**Réponse :** Non, le compteur ne repart pas de zéro car le volume `redis-data` est stocké sur l'hôte et est remonté dans le nouveau conteneur Redis.

### 6.8 Logs en temps réel
**Question :** Quelle commande affiche les logs en temps réel de tous les services de la stack ?  
**Réponse :** `docker compose logs -f`

### 6.9 Shell interactif via Compose
**Question :** Quelle commande permet d'entrer dans le conteneur web pour y ouvrir un shell interactif via Compose ?  
**Réponse :** `docker compose exec web sh`

### 6.10 Nettoyage complet
**Question :** Quelle commande arrête et supprime les conteneurs, réseaux et volumes de la stack ?  
**Réponse :** `docker compose down -v`

---

## Exercice 7 — Variables d'environnement et configuration

### 7.2 Sécurité Git
**Question :** Pourquoi est-il primordial d'exclure le `.env` via `.gitignore` ?  
**Réponse :** Pour éviter de pousser des secrets (mots de passe, clés API) sur un dépôt Git, protégeant ainsi le projet contre les fuites de données.

### 7.3 Modèle d'environnement
**Question :** Quel est le rôle du fichier `.env.example` ?  
**Réponse :** Il sert de modèle aux autres développeurs en indiquant les variables nécessaires sans révéler les vraies valeurs sensibles.

### 7.6 Débogage Compose
**Question :** Quelle commande permet d'afficher le fichier Compose après interpolation des variables ?  
**Réponse :** `docker compose config`

### 7.7 Surcharge Shell
**Question :** Sur quel port Nginx sera-t-il accessible si on surcharge `APP_PORT=9999` ?  
**Réponse :** Le port **9999**. La variable passée en ligne de commande écrase celle du fichier `.env`.

### 7.8 Priorité des variables
**Question :** Quelle est la priorité entre Shell, `.env`, et `compose.yaml` ?  
**Réponse :** 
1. **Le Shell** (Priorité maximale)
2. Le fichier **.env**
3. Le fichier **compose.yaml**

### 7.9 Secrets en production
**Question :** Citez deux méthodes plus sécurisées que les variables d'environnement en clair pour PostgreSQL.  
**Réponse :**
1. **Docker Secrets** : Utiliser `docker stack deploy` ou des fichiers secrets montés.
2. **Fichiers de secrets (_FILE)** : Utiliser `POSTGRES_PASSWORD_FILE` qui pointe vers un fichier contenant le mot de passe.

---

## Exercice 8 — Optimisation d'image avancée

### 8.1 Analyse naïve
**Question :** Notez la taille de l'image `app-naive:v1`.  
**Réponse :** L’image fait **1.62 GB** (Disk Usage) et **416 MB** (Content Size).

### 8.2 Dockerignore
**Question :** Pourquoi exclure `tests/` du contexte de build de production ?  
**Réponse :** Pour alléger l'image finale et renforcer la sécurité en évitant d'embarquer du code ou des outils inutiles à la production.

### 8.4 Gain d'optimisation
**Question :** Quel est le gain entre l'image naïve et l'image optimisée ?  
**Réponse :** 
- Taille Naïve : **416 MB**
- Taille Optimisée : **44.8 MB**
- **Gain** : Environ 371.2 Mo (l'image est 10x plus légère).

### 8.6 Risque du mode Root
**Question :** Pourquoi faire tourner un conteneur en root est un risque ?  
**Réponse :** Si l'application est compromise, les privilèges root pourraient permettre à un attaquant de sortir du conteneur pour prendre le contrôle de la machine hôte.

### 8.7 Listing par taille
**Question :** Quelle commande liste les images locales triées du plus lourd au plus léger ?  
**Réponse :** `docker images --format "{{.Size}}\t{{.Repository}}" | sort -h -r`

