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
