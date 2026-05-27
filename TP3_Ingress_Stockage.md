# TP3 — Ingress et Stockage Persistant
## Kubernetes Master 2 — Lead Développeur Full Stack

> **Durée :** 2h00  
> **Objectifs :** Ingress Controller Nginx, routage HTTP par hôte et par chemin, TLS, PersistentVolumes, PVC, StorageClass, Health Probes

---

## Checklist de fin de TP

- [ ] Ingress Controller Nginx installé via Helm
- [ ] Routage par nom d'hôte fonctionnel (`api.airbnb.local`, `www.airbnb.local`)
- [ ] PersistentVolume statique créé et lié à un PVC (STATUS = Bound)
- [ ] Pod MySQL avec données persistantes
- [ ] StorageClass pour provisionnement dynamique
- [ ] Liveness et Readiness probes configurées et vérifiées
- [ ] Startup probe testée avec application lente

---

## Partie 1 — Ingress Controller Nginx

### Étape 1.1 — Installer l'Ingress Controller via Helm

> **Contexte :** Chez **Airbnb**, un seul Ingress Controller Nginx reçoit tout le trafic entrant et le distribue vers les centaines de microservices internes selon le nom d'hôte ou le chemin URL.

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --set controller.replicaCount=2
```

**Résultat attendu :**

```
NAME: ingress-nginx
LAST DEPLOYED: ...
NAMESPACE: ingress-nginx
STATUS: deployed
REVISION: 1
```

**Vérifier les Pods de l'Ingress Controller :**

```bash
kubectl get pods -n ingress-nginx
```

**Résultat attendu :**

```
NAME                                        READY   STATUS    RESTARTS   AGE
ingress-nginx-controller-xxxxxxxxxx-xxxxx   1/1     Running   0          30s
ingress-nginx-controller-xxxxxxxxxx-yyyyy   1/1     Running   0          30s
```

**Vérifier le Service de l'Ingress Controller :**

```bash
kubectl get svc -n ingress-nginx
```

**Résultat attendu :**

```
NAME                                 TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)
ingress-nginx-controller             LoadBalancer   10.96.xxx.xxx   <pending>     80:3xxxx/TCP,443:3yyyy/TCP
ingress-nginx-controller-admission   ClusterIP      10.96.yyy.yyy   <none>        443/TCP
```

---

### Étape 1.2 — Déployer deux applications de démonstration

**Application Backend API :**

```bash
kubectl create deployment api-v1 --image=nginx:alpine --port=80
kubectl expose deployment api-v1 --name=api-v1-service --port=80 --target-port=80

kubectl exec -it deployment/api-v1 -- sh -c \
  "echo '<h1>API v1 - Backend Airbnb</h1><p>Version 1.0.0 — Recherche de logements</p>' \
  > /usr/share/nginx/html/index.html"
```

**Résultat attendu :**

```
deployment.apps/api-v1 created
service/api-v1-service exposed
```

**Application Frontend :**

```bash
kubectl create deployment frontend --image=httpd:alpine --port=80
kubectl expose deployment frontend --name=frontend-service --port=80 --target-port=80

kubectl exec -it deployment/frontend -- sh -c \
  "echo '<h1>Frontend Airbnb</h1><p>Bienvenue sur la plateforme de réservation</p>' \
  > /usr/local/apache2/htdocs/index.html"
```

**Résultat attendu :**

```
deployment.apps/frontend created
service/frontend-service exposed
```

---

### Étape 1.3 — Créer l'Ingress avec routage par nom d'hôte

Créez le fichier `ingress-host.yaml` :

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: airbnb-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: api.airbnb.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-v1-service
            port:
              number: 80
  - host: www.airbnb.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-service
            port:
              number: 80
```

```bash
kubectl apply -f ingress-host.yaml
kubectl get ingress
```

**Résultat attendu :**

```
NAME             CLASS   HOSTS                              ADDRESS        PORTS   AGE
airbnb-ingress   nginx   api.airbnb.local,www.airbnb.local  192.168.x.x    80      10s
```

---

### Étape 1.4 — Tester le routage par hôte

**Récupérer l'IP de l'Ingress Controller :**

```bash
kubectl get svc -n ingress-nginx ingress-nginx-controller -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
# ou pour Kind :
kubectl get nodes -o wide | grep worker | awk '{print $6}' | head -1
```

**Tester le routing vers l'API :**

```bash
curl -H "Host: api.airbnb.local" http://<INGRESS_IP>
```

**Résultat attendu :**

```html
<h1>API v1 - Backend Airbnb</h1><p>Version 1.0.0 — Recherche de logements</p>
```

**Tester le routing vers le Frontend :**

```bash
curl -H "Host: www.airbnb.local" http://<INGRESS_IP>
```

**Résultat attendu :**

```html
<h1>Frontend Airbnb</h1><p>Bienvenue sur la plateforme de réservation</p>
```

> **Explication :** Le même Ingress Controller reçoit les deux requêtes. Il lit l'en-tête HTTP `Host:` et route vers le bon Service. Chez **Airbnb**, des centaines de sous-domaines sont gérés par quelques Ingress Controllers.

---

## Partie 2 — Stockage Persistant

### Étape 2.1 — Créer un PersistentVolume statique

> **Contexte :** Chez **Doctolib**, les données médicales des patients (ordonnances, rendez-vous, historiques) sont stockées sur des volumes persistants. Si un Pod MySQL tombe, les données ne sont jamais perdues.

Créez le fichier `pv-static.yaml` :

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: doctolib-pv
  labels:
    type: local
    app: doctolib
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce      # Un seul nœud peut monter ce volume en écriture
  persistentVolumeReclaimPolicy: Retain   # Les données sont conservées après suppression du PVC
  hostPath:
    path: /tmp/doctolib-data
```

```bash
kubectl apply -f pv-static.yaml
kubectl get pv
```

**Résultat attendu :**

```
NAME           CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM   STORAGECLASS   AGE
doctolib-pv    1Gi        RWO            Retain           Available           manual         10s
```

> **STATUS = Available** : le PV existe mais n'est pas encore utilisé par un PVC.

---

### Étape 2.2 — Créer un PVC et un Pod MySQL

Créez le fichier `pvc-claim.yaml` :

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: doctolib-pvc
  labels:
    app: doctolib
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
```

```bash
kubectl apply -f pvc-claim.yaml
kubectl get pvc
```

**Résultat attendu :**

```
NAME           STATUS   VOLUME        CAPACITY   ACCESS MODES   STORAGECLASS   AGE
doctolib-pvc   Bound    doctolib-pv   1Gi        RWO            manual         20s
```

> **STATUS = Bound** : Kubernetes a trouvé un PV correspondant (500Mi demandés ≤ 1Gi disponible) et les a liés. Le PVC est prêt à être utilisé.

**Créer le Pod MySQL qui utilise ce PVC :**

Créez le fichier `pod-with-pvc.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: doctolib-db
  labels:
    app: doctolib
    component: database
spec:
  containers:
  - name: mysql
    image: mysql:8.0
    env:
    - name: MYSQL_ROOT_PASSWORD
      value: "rootpassword"
    - name: MYSQL_DATABASE
      value: "doctolib"
    ports:
    - containerPort: 3306
    volumeMounts:
    - name: mysql-data
      mountPath: /var/lib/mysql    # Dossier des données MySQL
  volumes:
  - name: mysql-data
    persistentVolumeClaim:
      claimName: doctolib-pvc     # Relie au PVC créé ci-dessus
```

```bash
kubectl apply -f pod-with-pvc.yaml
kubectl get pods -w
```

**Résultat attendu :**

```
NAME           READY   STATUS              RESTARTS   AGE
doctolib-db    0/1     ContainerCreating   0          5s
doctolib-db    1/1     Running             0          30s
```

**Vérifier que le PVC est bien monté dans le Pod :**

```bash
kubectl describe pod doctolib-db | grep -A5 "Volumes"
```

**Résultat attendu :**

```
Volumes:
  mysql-data:
    Type:       PersistentVolumeClaim (a reference to a PersistentVolumeClaim)
    ClaimName:  doctolib-pvc
    ReadOnly:   false
```

---

### Étape 2.3 — StorageClass et provisionnement dynamique

> **Contexte :** En production sur **AWS EKS**, vous ne créez jamais les PVs manuellement. La StorageClass `gp3` provisionne automatiquement un disque EBS Amazon dès qu'un PVC est créé.

Créez le fichier `storageclass.yaml` :

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: rancher.io/local-path    # Provisioner local pour Kind
volumeBindingMode: WaitForFirstConsumer   # Attendre qu'un Pod réclame le volume
reclaimPolicy: Delete                      # Supprimer le PV quand le PVC est supprimé
```

```bash
kubectl apply -f storageclass.yaml
kubectl get storageclass
```

**Résultat attendu :**

```
NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      AGE
fast-ssd             rancher.io/local-path   Delete          WaitForFirstConsumer   10s
standard (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   1h
```

| StorageClass | Cloud | Stockage réel |
|---|---|---|
| `gp3` | AWS EKS | Disque EBS Amazon |
| `standard-rwo` | GCP GKE | Persistent Disk Google |
| `managed-premium` | Azure AKS | Azure Managed Disk |
| `fast-ssd` (ici) | Kind / local | Disque local du nœud |

---

## Partie 3 — Health Probes (Sondes de santé)

### Étape 3.1 — Liveness et Readiness Probes

> **Contexte :** Chez **Deezer**, si l'endpoint `/healthz` d'un microservice ne répond plus (deadlock, mémoire saturée), Kubernetes redémarre automatiquement le Pod sans intervention humaine.

Créez le fichier `deployment-probes.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deezer-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: deezer
      component: api
  template:
    metadata:
      labels:
        app: deezer
        component: api
    spec:
      containers:
      - name: api
        image: nginx:alpine
        ports:
        - containerPort: 80
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 30    # Attendre 30s avant la première vérification
          periodSeconds: 10          # Vérifier toutes les 10 secondes
          timeoutSeconds: 5          # Timeout après 5 secondes
          failureThreshold: 3        # Redémarrer après 3 échecs consécutifs
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5     # Vérifier plus tôt que la liveness
          periodSeconds: 5
          timeoutSeconds: 3
          successThreshold: 1
          failureThreshold: 3        # Retirer du load balancing après 3 échecs
```

```bash
kubectl apply -f deployment-probes.yaml
kubectl get pods -l app=deezer -w
```

**Résultat attendu :**

```
NAME                          READY   STATUS    RESTARTS   AGE
deezer-api-xxxxxxxxxx-xxxxx   1/1     Running   0          20s
deezer-api-xxxxxxxxxx-yyyyy   1/1     Running   0          20s
```

**Vérifier les probes configurées :**

```bash
kubectl describe pod -l app=deezer | grep -A5 "Liveness\|Readiness"
```

**Résultat attendu :**

```
Liveness:   http-get http://:80/ delay=30s timeout=5s period=10s #success=1 #failure=3
Readiness:  http-get http://:80/ delay=5s timeout=3s period=5s #success=1 #failure=3
```

| Probe | Rôle | Action si échec |
|---|---|---|
| **livenessProbe** | L'app est-elle vivante ? | Redémarre le conteneur |
| **readinessProbe** | L'app est-elle prête à recevoir du trafic ? | Retire le Pod du load balancer |
| **startupProbe** | L'app a-t-elle fini de démarrer ? | Désactive les deux autres probes |

---

### Étape 3.2 — Startup Probe pour application lente

> **Contexte :** Chez **Doctolib**, les applications Java (Spring Boot) mettent parfois 2 minutes à démarrer. Sans startup probe, la liveness probe redémarrerait le Pod avant qu'il ne soit prêt.

Créez le fichier `pod-startup.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: slow-app
spec:
  containers:
  - name: slow-start
    image: busybox:1.36
    command: ['sh', '-c']
    args:
      - |
        echo "Démarrage lent simulé (30 secondes)..."
        sleep 30
        touch /tmp/ready
        echo "Application prête !"
        while true; do
          sleep 10
          echo "Application en cours d'exécution..."
        done
    startupProbe:
      exec:
        command:
        - cat
        - /tmp/ready
      initialDelaySeconds: 0
      periodSeconds: 5
      failureThreshold: 12    # 12 x 5s = 60s maximum avant d'échouer
    livenessProbe:
      exec:
        command:
        - echo
        - "alive"
      initialDelaySeconds: 0
      periodSeconds: 10
```

```bash
kubectl apply -f pod-startup.yaml
kubectl get pods -w
```

**Résultat attendu :**

```
NAME       READY   STATUS    RESTARTS   AGE
slow-app   0/1     Running   0          10s
slow-app   0/1     Running   0          20s
slow-app   1/1     Running   0          35s
```

> Le Pod met 30 secondes à passer `1/1 Running` mais n'est **jamais redémarré** — la startup probe protège la liveness probe pendant l'initialisation.

**Nettoyage :**

```bash
kubectl delete pod slow-app doctolib-db
kubectl delete deployment api-v1 frontend deezer-api
kubectl delete svc api-v1-service frontend-service
kubectl delete pvc doctolib-pvc
kubectl delete pv doctolib-pv
kubectl delete ingress airbnb-ingress
```

---

## Récapitulatif des commandes clés

| Commande | Description |
|---|---|
| `helm repo add <nom> <url>` | Ajouter un dépôt Helm |
| `helm install <release> <chart> --namespace <ns> --create-namespace` | Installer un Chart Helm |
| `kubectl get ingress` | Lister les ressources Ingress |
| `kubectl get pv` | Lister les PersistentVolumes |
| `kubectl get pvc` | Lister les PersistentVolumeClaims |
| `kubectl get storageclass` | Lister les StorageClasses |
| `kubectl describe pod <nom> \| grep -A5 Liveness` | Vérifier les probes d'un Pod |
