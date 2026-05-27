# TP1 — Installation et Manipulation de Pods
## Kubernetes Master 2 — Lead Développeur Full Stack

> **Durée :** 1h30  
> **Objectifs :** Installer un cluster Kubernetes, maîtriser les Pods, init containers, patterns sidecar, Ambassador et QoS Classes

---

## Checklist de fin de TP

- [ ] Cluster Kind créé avec 1 Control Plane + 2 Workers
- [ ] Pod avec init container créé et fonctionnel
- [ ] Pod avec pattern Sidecar (2 conteneurs) fonctionnel
- [ ] QoS Classes comprises (Guaranteed, Burstable, BestEffort)
- [ ] Pattern Ambassador implémenté

---

## Partie 1 — Installation de l'environnement

### Étape 1.1 — Installer Kind (Kubernetes IN Docker)

**Linux / macOS :**

```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

**Windows PowerShell :**

```powershell
curl.exe -Lo kind-windows-amd64.exe https://kind.sigs.k8s.io/dl/v0.20.0/kind-windows-amd64
Move-Item .\kind-windows-amd64.exe C:\kind.exe
```

**Vérification :**

```bash
kind version
```

**Résultat attendu :**

```
kind v0.20.0 go1.20.4 linux/amd64
```

---

### Étape 1.2 — Créer un cluster Kind multi-nœuds

```bash
cat > kind-config.yaml << 'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
EOF

kind create cluster --name master2 --config kind-config.yaml
```

**Résultat attendu :**

```
Creating cluster "master2" ...
 ✓ Ensuring node image (kindest/node:v1.28.0) 🖼
 ✓ Preparing nodes 📦 📦 📦
 ✓ Writing configuration 📜
 ✓ Starting control-plane 🕹️
 ✓ Installing CNI 🔌
 ✓ Installing StorageClass 💾
 ✓ Joining worker nodes 🚜
Set kubectl context to "kind-master2"
You can now use your cluster with:

kubectl cluster-info --context kind-master2
```

**Vérification :**

```bash
kubectl get nodes
```

**Résultat attendu :**

```
NAME                    STATUS   ROLES           AGE   VERSION
master2-control-plane   Ready    control-plane   2m    v1.28.0
master2-worker          Ready    <none>          1m    v1.28.0
master2-worker2         Ready    <none>          1m    v1.28.0
```

> **Explication :** Le cluster comporte 1 nœud Control Plane (API Server, etcd, Scheduler) et 2 Worker Nodes (exécution des Pods). Chez **Google**, un cluster GKE de production compte des dizaines de Worker Nodes répartis sur plusieurs zones géographiques.

---

## Partie 2 — Pods et Init Containers

### Étape 2.1 — Créer un Pod avec Init Container

> **Contexte :** Chez **Netflix**, avant de démarrer un microservice, on attend que la base de données soit disponible. L'init container garantit cet ordre de démarrage.

Créez le fichier `pod-init.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: netflix-service
  labels:
    app: netflix
    component: api
spec:
  initContainers:
  - name: wait-for-db
    image: busybox:1.36
    command: ['sh', '-c']
    args:
      - |
        echo "Attente de la base de données..."
        until nc -z mysql-service 3306 2>/dev/null; do
          echo "Base de données pas encore prête..."
          sleep 2
        done
        echo "Base de données prête !"
  containers:
  - name: api
    image: nginx:1.25-alpine
    ports:
    - containerPort: 80
    resources:
      requests:
        memory: "64Mi"
        cpu: "100m"
      limits:
        memory: "128Mi"
        cpu: "200m"
```

```bash
kubectl apply -f pod-init.yaml
kubectl get pods
kubectl logs netflix-service -c wait-for-db
```

**Résultat attendu — `kubectl get pods` :**

```
NAME              READY   STATUS    RESTARTS   AGE
netflix-service   0/1     Init:0/1  0          10s
```

> Le Pod reste en `Init:0/1` car `mysql-service` n'existe pas — l'init container attend indéfiniment. C'est le comportement voulu : le conteneur principal ne démarre **jamais** avant que l'init container ne réussisse.

**Résultat attendu — `kubectl logs netflix-service -c wait-for-db` :**

```
Attente de la base de données...
Base de données pas encore prête...
Base de données pas encore prête...
```

**Nettoyage :**

```bash
kubectl delete pod netflix-service
```

---

### Étape 2.2 — Pattern Sidecar — Collecteur de logs

> **Contexte :** Chez **Uber**, chaque microservice embarque un conteneur sidecar Fluentd qui collecte et centralise les logs vers Elasticsearch. L'application ne sait pas que ses logs sont collectés.

Créez le fichier `pod-sidecar.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: uber-service
  labels:
    app: uber
    component: ride-service
spec:
  containers:
  - name: app
    image: nginx:1.25-alpine
    ports:
    - containerPort: 80
    volumeMounts:
    - name: logs
      mountPath: /var/log/nginx
  - name: log-collector
    image: busybox:1.36
    command: ['sh', '-c']
    args:
      - |
        echo "Sidecar démarré - collecte des logs"
        while true; do
          if [ -f /var/log/nginx/access.log ]; then
            echo "--- Nouveaux logs détectés ---"
            tail -5 /var/log/nginx/access.log 2>/dev/null
          fi
          sleep 10
        done
    volumeMounts:
    - name: logs
      mountPath: /var/log/nginx
  volumes:
  - name: logs
    emptyDir: {}
```

```bash
kubectl apply -f pod-sidecar.yaml
kubectl get pods
```

**Résultat attendu :**

```
NAME           READY   STATUS    RESTARTS   AGE
uber-service   2/2     Running   0          15s
```

> **READY = 2/2** : le Pod contient 2 conteneurs, tous les deux sont prêts.

**Vérifier les logs du sidecar :**

```bash
kubectl logs uber-service -c log-collector -f
```

**Résultat attendu :**

```
Sidecar démarré - collecte des logs
--- Nouveaux logs détectés ---
```

**Générer du trafic pour déclencher des logs :**

```bash
kubectl exec -it uber-service -c app -- wget -qO- http://localhost
```

**Nettoyage :**

```bash
kubectl delete pod uber-service
```

---

## Partie 3 — QoS Classes et Ressources

### Étape 3.1 — Comparer les trois classes QoS

> **Contexte :** Chez **BNP Paribas**, tous les Pods de production sont en classe **Guaranteed** pour garantir leur stabilité même sous pression mémoire.

**`qos-guaranteed.yaml`** — requests = limits :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: qos-guaranteed
spec:
  containers:
  - name: nginx
    image: nginx:alpine
    resources:
      requests:
        memory: "128Mi"
        cpu: "100m"
      limits:
        memory: "128Mi"
        cpu: "100m"
```

**`qos-burstable.yaml`** — requests < limits :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: qos-burstable
spec:
  containers:
  - name: nginx
    image: nginx:alpine
    resources:
      requests:
        memory: "64Mi"
        cpu: "50m"
      limits:
        memory: "256Mi"
        cpu: "200m"
```

**`qos-besteffort.yaml`** — aucune ressource définie :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: qos-besteffort
spec:
  containers:
  - name: nginx
    image: nginx:alpine
```

```bash
kubectl apply -f qos-guaranteed.yaml -f qos-burstable.yaml -f qos-besteffort.yaml
kubectl describe pod qos-guaranteed | grep "QoS Class"
kubectl describe pod qos-burstable | grep "QoS Class"
kubectl describe pod qos-besteffort | grep "QoS Class"
```

**Résultat attendu :**

```
QoS Class:  Guaranteed
QoS Class:  Burstable
QoS Class:  BestEffort
```

| Classe | Condition | Priorité de survie | Usage |
|---|---|---|---|
| **Guaranteed** | requests = limits | Tué en dernier | Production critique |
| **Burstable** | requests < limits | Tué si besoin | Workloads variables |
| **BestEffort** | Aucune ressource | Tué en premier | Tâches non critiques |

**Nettoyage :**

```bash
kubectl delete pod qos-guaranteed qos-burstable qos-besteffort
```

---

## Partie 4 — Pattern Ambassador

> **Contexte :** Chez **Airbnb**, le pattern Ambassador est utilisé pour que les microservices internes se connectent à des APIs externes sans gérer eux-mêmes l'authentification ou le routage. L'Ambassador agit comme un proxy intelligent.

Créez le fichier `pod-ambassador.yaml` :

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: ambassador-config
data:
  default.conf: |
    server {
        listen 8080;
        location / {
            return 200 "Réponse du service externe via Ambassador\n";
            add_header Content-Type text/plain;
        }
    }
---
apiVersion: v1
kind: Pod
metadata:
  name: ambassador-pod
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ['sh', '-c']
    args:
      - |
        echo "Application démarrée"
        while true; do
          echo "Application: tentative de connexion au proxy..."
          wget -qO- http://localhost:8080 2>/dev/null || echo "Proxy pas encore prêt"
          sleep 15
        done
  - name: ambassador
    image: nginx:alpine
    ports:
    - containerPort: 8080
    volumeMounts:
    - name: nginx-config
      mountPath: /etc/nginx/conf.d
  volumes:
  - name: nginx-config
    configMap:
      name: ambassador-config
```

```bash
kubectl apply -f pod-ambassador.yaml
kubectl get pods
```

**Résultat attendu :**

```
NAME               READY   STATUS    RESTARTS   AGE
ambassador-pod     2/2     Running   0          15s
```

**Vérifier les logs de l'application :**

```bash
kubectl logs ambassador-pod -c app -f
```

**Résultat attendu :**

```
Application démarrée
Application: tentative de connexion au proxy...
Réponse du service externe via Ambassador
```

**Nettoyage :**

```bash
kubectl delete pod ambassador-pod
kubectl delete configmap ambassador-config
```

---

## Récapitulatif des commandes clés

| Commande | Description |
|---|---|
| `kind create cluster --name <nom> --config <fichier>` | Créer un cluster Kind |
| `kubectl get pods` | Lister les Pods |
| `kubectl get pods -w` | Surveiller les Pods en temps réel |
| `kubectl logs <pod> -c <conteneur>` | Logs d'un conteneur spécifique |
| `kubectl exec -it <pod> -c <conteneur> -- sh` | Shell dans un conteneur |
| `kubectl describe pod <pod> \| grep "QoS Class"` | Afficher la classe QoS |
| `kubectl delete pod <pod>` | Supprimer un Pod |
