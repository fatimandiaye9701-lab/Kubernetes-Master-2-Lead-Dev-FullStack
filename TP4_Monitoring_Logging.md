# TP4 — Monitoring et Logging
## Kubernetes Master 2 — Lead Développeur Full Stack

> **Durée :** 2h00  
> **Objectifs :** Installer Prometheus et Grafana, créer des ServiceMonitors, écrire des requêtes PromQL, construire des dashboards, mettre en place Loki pour le logging centralisé

---

## Checklist de fin de TP

- [ ] Prometheus installé et accessible sur `localhost:9090`
- [ ] Grafana installé et accessible sur `localhost:8080`
- [ ] ServiceMonitor créé pour une application
- [ ] 6 requêtes PromQL exécutées avec succès
- [ ] Dashboard pré-configuré (ID 315) importé dans Grafana
- [ ] Dashboard personnalisé "Master2 Monitoring" créé
- [ ] Loki installé et configuré comme datasource dans Grafana
- [ ] Logs visualisés dans Grafana Explore

---

## Partie 1 — Installer Prometheus et Grafana via Helm

### Étape 1.1 — Ajouter le dépôt et installer le stack

> **Contexte :** Chez **Criteo**, l'ensemble du stack de monitoring (Prometheus, Grafana, Alertmanager) est déployé via `kube-prometheus-stack` — un Helm Chart qui installe et configure tout automatiquement.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set prometheus.service.type=NodePort \
  --set grafana.service.type=NodePort \
  --set grafana.adminPassword=Master2K8s2024
```

**Résultat attendu :**

```
NAME: monitoring
LAST DEPLOYED: ...
NAMESPACE: monitoring
STATUS: deployed
REVISION: 1
NOTES:
kube-prometheus-stack has been installed.
```

> L'installation prend 1 à 2 minutes. Patientez avant de vérifier.

**Vérifier que tous les Pods sont Running :**

```bash
kubectl get pods -n monitoring
```

**Résultat attendu :**

```
NAME                                                       READY   STATUS    RESTARTS   AGE
alertmanager-monitoring-kube-prometheus-alertmanager-0     2/2     Running   0          90s
monitoring-grafana-xxxxxxxxxx-xxxxx                        3/3     Running   0          2m
monitoring-kube-prometheus-operator-xxxxxxxxxx-xxxxx       1/1     Running   0          2m
monitoring-kube-state-metrics-xxxxxxxxxx-xxxxx             1/1     Running   0          2m
monitoring-prometheus-node-exporter-xxxxx                  1/1     Running   0          2m
monitoring-prometheus-node-exporter-yyyyy                  1/1     Running   0          2m
prometheus-monitoring-kube-prometheus-prometheus-0         2/2     Running   0          90s
```

---

### Étape 1.2 — Accéder aux interfaces

**Ouvrir Prometheus (dans un terminal dédié) :**

```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090 &
```

**Résultat attendu :**

```
Forwarding from 127.0.0.1:9090 -> 9090
Forwarding from [::1]:9090 -> 9090
```

Ouvrir : `http://localhost:9090`

**Ouvrir Grafana (dans un autre terminal dédié) :**

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 8080:80 &
```

**Résultat attendu :**

```
Forwarding from 127.0.0.1:8080 -> 3000
```

Ouvrir : `http://localhost:8080`
- **Login :** `admin`
- **Mot de passe :** `Master2K8s2024`

---

## Partie 2 — ServiceMonitor

### Étape 2.1 — Déployer une application instrumentée

> **Contexte :** Chez **Criteo**, chaque microservice expose un endpoint `/metrics` au format Prometheus. Le ServiceMonitor indique à Prometheus quels services scraper automatiquement.

```bash
kubectl create deployment criteo-metrics --image=nginx:alpine --port=80 --replicas=2
kubectl expose deployment criteo-metrics \
  --name=criteo-metrics-service \
  --port=80 \
  --target-port=80
```

**Résultat attendu :**

```
deployment.apps/criteo-metrics created
service/criteo-metrics-service exposed
```

---

### Étape 2.2 — Créer le ServiceMonitor

Créez le fichier `servicemonitor.yaml` :

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: criteo-monitor
  namespace: monitoring
  labels:
    release: monitoring    # Doit correspondre au label que l'Operator scrape
spec:
  selector:
    matchLabels:
      app: criteo-metrics  # Sélectionne le Service par ses labels
  namespaceSelector:
    matchNames:
    - default
  endpoints:
  - port: http
    path: /metrics         # Endpoint exposant les métriques Prometheus
    interval: 30s          # Fréquence de collecte
```

```bash
kubectl apply -f servicemonitor.yaml
kubectl get servicemonitor -n monitoring
```

**Résultat attendu :**

```
NAME              AGE
criteo-monitor    20s
```

**Vérifier dans Prometheus :** Aller sur `http://localhost:9090/targets` — votre service doit apparaître.

---

## Partie 3 — Requêtes PromQL

### Étape 3.1 — Requêtes à exécuter dans Prometheus

Accéder à `http://localhost:9090` et tester ces requêtes dans l'onglet **Graph** :

---

**Requête 1 — Pods actifs :**

```promql
up
```

**Résultat attendu :** Une valeur `1` pour chaque cible scrapée par Prometheus (Nodes, Pods, etc.).

---

**Requête 2 — Utilisation CPU par Pod :**

```promql
rate(container_cpu_usage_seconds_total{namespace="default"}[5m])
```

**Résultat attendu :** Un graphique montrant la consommation CPU en vCPU pour chaque conteneur du namespace `default`.

---

**Requête 3 — Mémoire utilisée par Pod :**

```promql
sum(container_memory_usage_bytes{namespace="default"}) by (pod)
```

**Résultat attendu :** Un tableau avec la mémoire consommée (en bytes) pour chaque Pod. Diviser par `1048576` pour obtenir des Mo.

---

**Requête 4 — Réplicas disponibles par Deployment :**

```promql
kube_deployment_status_replicas_available
```

**Résultat attendu :** Une valeur numérique par Deployment (ex: `criteo-metrics → 2`).

---

**Requête 5 — Nombre de Pods par namespace :**

```promql
count(kube_pod_info) by (namespace)
```

**Résultat attendu :** Un tableau listant chaque namespace et son nombre de Pods.

---

**Requête 6 — Pods en état non-Running :**

```promql
kube_pod_status_phase{phase!="Running", phase!="Succeeded"}
```

**Résultat attendu :** Liste des Pods en erreur ou en attente — très utile pour les alertes.

> **Explication :** Chez **Criteo**, cette requête est la base d'une alerte Alertmanager qui notifie l'équipe dès qu'un Pod reste plus de 5 minutes en état `Pending` ou `Failed`.

---

## Partie 4 — Dashboards Grafana

### Étape 4.1 — Importer un dashboard pré-configuré

1. Dans Grafana, aller dans le menu gauche → **Dashboards → Import**
2. Dans le champ **"Import via grafana.com"**, entrer : `315`
3. Cliquer **Load**
4. Dans **Prometheus**, sélectionner le datasource **Prometheus**
5. Cliquer **Import**

**Résultat attendu :** Un dashboard avec les métriques CPU, mémoire, réseau et I/O disque du cluster s'affiche.

---

### Étape 4.2 — Créer un dashboard personnalisé

**Créer un nouveau dashboard :**
1. Menu gauche → **Dashboards → New → New Dashboard**
2. Cliquer **Add visualization**

---

**Panel 1 — CPU Usage par Pod :**

- **Query :** `sum(rate(container_cpu_usage_seconds_total{namespace="default"}[5m])) by (pod)`
- **Visualization :** Time series
- **Title :** `CPU Usage par Pod (namespace default)`
- Cliquer **Apply**

---

**Panel 2 — Pods Ready :**

- Cliquer **Add panel**
- **Query :** `count(kube_pod_status_ready{namespace="default", condition="true"} == 1)`
- **Visualization :** Stat
- **Title :** `Pods Ready`
- **Unit :** None (entier)
- **Color scheme :** Green-Yellow-Red (seuil 1)
- Cliquer **Apply**

---

**Panel 3 — Mémoire par Pod :**

- **Query :** `sum(container_memory_usage_bytes{namespace="default"}) by (pod) / 1048576`
- **Visualization :** Bar gauge
- **Title :** `Mémoire par Pod (Mo)`
- **Unit :** `megabytes`
- Cliquer **Apply**

---

**Sauvegarder le dashboard :**

1. Cliquer l'icône **Save** (disquette) en haut à droite
2. Nom : `Master2 Monitoring — Default Namespace`
3. Cliquer **Save**

---

## Partie 5 — Logging centralisé avec Loki

### Étape 5.1 — Installer Loki via Helm

> **Contexte :** Chez **la SNCF**, des centaines de microservices génèrent des millions de logs par heure. Loki permet de les centraliser et de les rechercher en quelques secondes.

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

helm install loki grafana/loki-stack \
  --namespace logging \
  --create-namespace \
  --set fluent-bit.enabled=true \
  --set grafana.enabled=false \
  --set prometheus.enabled=false
```

**Résultat attendu :**

```
NAME: loki
LAST DEPLOYED: ...
NAMESPACE: logging
STATUS: deployed
REVISION: 1
```

**Vérifier les Pods Loki :**

```bash
kubectl get pods -n logging
```

**Résultat attendu :**

```
NAME                           READY   STATUS    RESTARTS   AGE
loki-0                         1/1     Running   0          30s
loki-fluent-bit-ds-xxxxx       1/1     Running   0          30s
loki-fluent-bit-ds-yyyyy       1/1     Running   0          30s
```

> Fluent Bit tourne sur **chaque Worker Node** (DaemonSet) et collecte les logs de tous les Pods automatiquement.

---

### Étape 5.2 — Configurer Loki comme datasource dans Grafana

1. Dans Grafana → **Configuration → Data Sources**
2. Cliquer **Add data source**
3. Choisir **Loki**
4. **URL :** `http://loki.logging:3100`
5. Cliquer **Save & Test**

**Résultat attendu :**

```
✓ Data source connected and labels found.
```

---

### Étape 5.3 — Explorer les logs dans Grafana

1. Dans Grafana → menu gauche → **Explore**
2. Sélectionner **Loki** comme datasource (en haut)
3. Dans le champ de requête, entrer :

```logql
{app="criteo-metrics"}
```

4. Cliquer **Run query**

**Résultat attendu :** Les logs des Pods `criteo-metrics` apparaissent dans l'interface.

**Requêtes LogQL supplémentaires à tester :**

```logql
# Tous les logs d'un namespace
{namespace="default"}

# Logs contenant le mot "error" (insensible à la casse)
{namespace="default"} |~ "(?i)error"

# Compter les erreurs par Pod
count_over_time({namespace="default"} |~ "error" [5m])
```

> **Explication :** LogQL est à Loki ce que PromQL est à Prometheus — un langage de requête pour filtrer et analyser les logs. **Chez la SNCF**, une requête LogQL permet de retrouver l'origine d'un incident en quelques secondes parmi des millions de lignes de logs.

**Nettoyage :**

```bash
kubectl delete deployment criteo-metrics
kubectl delete svc criteo-metrics-service
kubectl delete servicemonitor criteo-monitor -n monitoring
```

---

## Récapitulatif des commandes clés

| Commande | Description |
|---|---|
| `helm install monitoring prometheus-community/kube-prometheus-stack` | Installer Prometheus + Grafana + Alertmanager |
| `kubectl port-forward -n monitoring svc/monitoring-grafana 8080:80 &` | Exposer Grafana en local |
| `kubectl get servicemonitor -n monitoring` | Lister les ServiceMonitors |
| `kubectl get pods -n monitoring` | Vérifier le stack de monitoring |
| `kubectl get pods -n logging` | Vérifier le stack de logging |

## Référence PromQL

| Requête | Description |
|---|---|
| `up` | Targets actives |
| `rate(container_cpu_usage_seconds_total[5m])` | Taux CPU sur 5 min |
| `sum(...) by (pod)` | Agréger par Pod |
| `count(kube_pod_info) by (namespace)` | Pods par namespace |
| `kube_deployment_status_replicas_available` | Réplicas disponibles |
| `histogram_quantile(0.95, rate(...[5m]))` | Latence p95 |
