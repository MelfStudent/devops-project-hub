# TP Observabilité - Exercice 1

## Objectif
Installer Prometheus avec Docker et vérifier l'auto-surveillance.

## Actions
- Commande : `docker run -d --name prometheus -p 9090:9090 prom/prometheus:latest`
- Accès à l'interface sur le port 9090.

## Preuves (Screenshots)
1. **Screenshot Targets** : ![TARGET UP](image.png)
2. **Screenshot Logs** : ![Résultat commande "docker logs prometheus"](image-1.png)

## Ce que j'ai appris
Prometheus est capable de se surveiller lui-même par défaut. Il récupère des métriques sur sa propre santé via son endpoint `/metrics`.

# TP Observabilité - Exercice 2

## Objectif
Personnaliser la configuration de Prometheus via un fichier `prometheus.yml` et activer le rechargement à chaud.

## Actions
- Création du fichier `prometheus.yml` avec `scrape_interval: 10s`.
- Montage du fichier dans le conteneur avec l'option `-v`.
- Activation de l'API de contrôle avec `--web.enable-lifecycle`.

## Preuves (Screenshots)
1. **Screenshot Configuration** : ![Status > Configuration](image-2.png)
2. **Screenshot Terminal (Curl)** : ![Résultat de la commande "curl -X POST"](image-3.png)

## Ce que j'ai appris
L'option `--web.enable-lifecycle` est cruciale en production pour modifier la surveillance sans couper le service. Le montage de volume (`-v`) permet de garder la main sur la config depuis l'hôte Debian.

# TP Observabilité - Exercice 3

## Objectif
Récupérer les métriques matérielles du serveur Debian via `node_exporter`.

## Actions
- Lancement de l'agent `node_exporter` sur le port 9100.
- Identification de l'IP du conteneur via `docker inspect`.
- Ajout du job `node` dans la configuration de Prometheus.
- Test de la requête PromQL `node_cpu_seconds_total`.

## Preuves (Screenshots)
1. **Screenshot Targets** : ![Target NODE UP](image-4.png)
2. **Screenshot Graph** : ![Résultat de la requete "node_cpu_seconds_total"](image-5.png)

## Ce que j'ai appris
Sur Linux, la communication entre conteneurs nécessite de connaître l'IP du réseau Docker ou d'utiliser un réseau personnalisé. `node_exporter` est indispensable pour surveiller la santé physique/virtuelle d'une machine.

# TP Observabilité - Exercice 4

## Objectif
Mettre en place la découverte de services par fichier (File Service Discovery).

## Actions
- Création d'un fichier `targets.json` contenant les adresses des cibles.
- Configuration de Prometheus pour surveiller `/etc/prometheus/sd/*.json`.
- Utilisation de `refresh_interval: 5s` pour une détection rapide.

## Preuves (Screenshots)
1. **Screenshot Targets (Init)** : ![Cible détectée via un fichier json](image-6.png)
2. **Screenshot Modification** : ![Label mit à jour sans necéssite de redémarrer le readme](image-7.png)

## Ce que j'ai appris
Le Service Discovery permet de découpler la configuration de Prometheus de l'inventaire des machines. C'est l'étape préliminaire avant de passer à Kubernetes où Prometheus interroge directement l'API de K8s pour trouver ses cibles.

# TP Observabilité - Exercice 5

## Objectif
Optimiser Prometheus en créant des "Recording Rules" pour pré-calculer des requêtes gourmandes.

## Actions
- Création d'un fichier de règles `rules/api_rules.yml`.
- Configuration de Prometheus pour charger les fichiers du répertoire `/etc/prometheus/rules`.
- Définition d'une règle de calcul de taux (rate) sur 5 minutes.

## Preuves (Screenshots)
1. **Screenshot Rules Status** : ![ Résultat du status de la règle active](image-8.png)
2. **Screenshot Nouvelle Métrique** : ![Résultats du Graph montrant la métrique de job:node_cpu:rate5m](image-9.png)

## Ce que j'ai appris
Les Recording Rules permettent d'économiser les ressources du CPU de Prometheus lors de la consultation de dashboards complexes (Grafana). On transforme une requête dynamique coûteuse en une série temporelle statique facile à lire.

# TP Observabilité - Exercice 6 : Alerting

## Objectif
Mettre en place une chaîne d'alerte automatique entre Prometheus et Alertmanager.

## Actions
- Déploiement du conteneur `alertmanager`.
- Création de `api_alerts.yml` avec une règle de seuil critique.
- Configuration du bloc `alerting` dans Prometheus.

## Preuves (Screenshots)
1. **Screenshot Alerts Prometheus** : ![Status de la règle](image-10.png)
2. **Screenshot Interface Alertmanager** : ![Preuve que l'interface Alertmanager est fonctionnel](image-11.png)

## Ce que j'ai appris
La directive `for: 2m` est essentielle pour éviter les "alertes fantômes" dues à des pics de charge très brefs. Alertmanager permet de décorréler la détection (Prometheus) de la notification (Email/Slack).

# TP Observabilité - Exercice 7 : Bases de PromQL

## Objectif
Comprendre la manipulation des différents types de données dans Prometheus.

## Réponses aux questions

1. **Requête : `demo_http_requests_total`**
   - **Type :** Instant Vector.
   - **Observation :** Renvoie la valeur actuelle la plus récente pour chaque série (ex: status 200, status 500). C'est ce type de donnée qui est utilisé pour générer des graphiques.

2. **Requête : `demo_http_requests_total[1m]`**
   - **Type :** Range Vector (Vecteur de plage).
   - **Observation :** Affiche une liste d'échantillons horodatés pour la dernière minute (ex: 33 @ 1778...). Ce format ne peut pas être tracé directement.

3. **Requête : `rate(demo_http_requests_total[1m])`**
   - **Explication :** Transforme le vecteur de plage en vecteur instantané en calculant le taux d'accroissement par seconde. On observe ici environ 1.02 req/s pour l'endpoint /api/users.

4. **Requête : `scalar(sum(demo_http_requests_total))`**
   - **Type :** Scalar (Scalaire).
   - **Observation :** Agrège toutes les séries en une somme unique et supprime tous les labels pour n'afficher qu'un nombre pur (ex: 338).

## Preuves (Screenshots)
1. **Screenshot Range Vector** : ![Range Vector demo_http_requests_total[1m]](image-14.png)
2. **Screenshot Scalar** : ![Résultat unique scalar(sum(demo_http_requests_total))](image-15.png)

# TP Observabilité - Exercice 8 : Agrégations et Jointures

## Objectif

Calculer des indicateurs complexes (KPI) en agrégeant plusieurs séries temporelles à l'aide de fonctions mathématiques.

## Réponses aux questions
1. **Requête : `sum by (endpoint) (rate(demo_http_requests_total[2m]))`**
   - **Objectif :** Calculer le taux de requêtes total par endpoint.
   - **Observation :** Cette requête permet de voir le volume de trafic (en requêtes/seconde) arrivant sur chaque route, sans distinction de statut HTTP. On identifie clairement les routes les plus sollicitées.

2. **Requête : `sum by (endpoint) (rate(demo_http_requests_total{status=~"5.."}[2m])) / sum by (endpoint) (rate(demo_http_requests_total[2m]))`**
   - **Objectif :** Calculer le ratio d'erreurs par endpoint.
   - **Observation :** En divisant le taux d'erreurs (statuts 5xx) par le trafic total, on obtient un ratio. Sur /api/orders, on observe un ratio proche de 0.1, confirmant que 10% des requêtes échouent.

3. **Requête : `topk(3, sum by (instance) (rate(demo_http_requests_total[2m])))`**
   - **Objectif :** Afficher le top 3 des instances par taux de requêtes.
   - **Observation :** La fonction topk filtre les résultats pour ne garder que les 3 séries ayant les valeurs les plus élevées. Dans mon environnement, elle permet d'isoler l'instance de l'API la plus active.

## Preuves (Screenshots)
1. **Screenshot Ratio Erreur** : ![Résultat de la commande "sum by (endpoint) (rate(demo_http_requests_total{status=~"5.."}[2m])) / sum by (endpoint) (rate(demo_http_requests_total[2m]))"](image-16.png)
2. **Screenshot TopK** :  ![Résultat de la commande "topk(3, sum by (instance) (rate(demo_http_requests_total[2m])))"](image-17.png)

# TP Observabilité - Exercice 9 : PromQL avancé : histogrammes et quantiles

## Objectif
Calculer la latence ressentie par les utilisateurs (quantile p95) et réaliser une prédiction statistique du trafic à venir.

## Réponses aux questions
1. **Requête : `histogram_quantile(0.95, sum by (le, endpoint) (rate(demo_http_request_duration_seconds_bucket[5m])))`**
   - **Type :** Instant Vector.
   - **Observation :** Cette requête calcule le 95ème percentile de la latence sur une fenêtre glissante de 5 minutes.
        - Pour /api/users, le p95 est d'environ 0.41s.
        - Pour /api/orders, il est d'environ 0.86s.
   - **Analyse :** Cela signifie que 95% des requêtes vers les commandes sont traitées en moins de 860ms. C'est l'indicateur le plus fiable pour mesurer la performance réelle du service.

2. **Requête : `predict_linear(demo_http_requests_total[1h], 3600)`**
   - **Type :** Instant Vector (Prédiction).
   - **Observation :** En utilisant une régression linéaire sur l'historique d'une heure, Prometheus estime la valeur future du compteur.*
        - Prédiction pour /api/users (200 OK) : ~2080 requêtes.
        - Prédiction pour /api/orders (500 Error) : ~206 requêtes.
   - **Utilité :** Cette fonction est cruciale pour le "Capacity Planning" et l'alerte proactive (ex: prédire qu'un disque sera plein dans 4 heures).

## Preuves (Screenshots)
1. **Screenshot Latence p95** : ![Latence p95](image-18.png)
2. **Screenshot Prédiction** : ![Prédiction](image-19.png)

## Ce que j'ai appris
J'ai appris que pour obtenir un résultat de quantile fiable via un rate, il faut un flux de données constant. Les histogrammes sont puissants car ils ne se contentent pas de donner une moyenne (souvent trompeuse), mais permettent de voir précisément les latences les plus élevées subies par une minorité d'utilisateurs. La fonction predict_linear, quant à elle, ajoute une dimension temporelle prédictive à la surveillance.