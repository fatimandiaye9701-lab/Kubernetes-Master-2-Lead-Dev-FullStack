# TP2 — Déploiements et Services
## Kubernetes Master 2 — Lead Développeur Full Stack

> **Durée :** 2h00  
> **Objectifs :** Deployments, rolling updates, rollback, Services (ClusterIP/NodePort), ConfigMaps, Secrets

---

## Checklist de fin de TP

- [ ] Deployment avec 3 réplicas et RollingUpdate configuré
- [ ] Rolling update observé en direct (maxUnavailable=0)
- [ ] Rollback effectué avec succès
- [ ] Service ClusterIP créé et DNS interne fonctionnel
- [ ] Service NodePort créé
- [ ] ConfigMap créée et injectée dans un Pod
- [ ] Secret créé et injecté dans un Pod
- [ ] Les valeurs sensibles n'apparaissent PAS dans les logs

---

## Partie 1 — Deployment et Rolling Update

### Étape 1.1 — Créer un Deployment avec stratégie RollingUpdate

> **Contexte :** Chez **Criteo**, des centaines de déploiements se font chaque semaine sans la moindre interruption. La clé : `maxUnavailable: 0` garantit qu'il y a toujours au moins N Pods disponibles pendant la mise à jour.

Créez le fichier `deployment-app.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: criteo-catalog
  labels:
    app: criteo
    component: catalog
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # Crée 1 Pod supplémentaire avant de supprimer un ancien
      maxUnavailable: 0  # Jamais de Pod indisponible pendant la mise à jour
  selector:
    matchLabels:
      app: criteo
      component: catalog
  template:
    metadata:
      labels:
        app: criteo
        component: catalog
        version: v1.0.0
    spec:
      containers:
      - name: catalog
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
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 15
          periodSeconds: 10
```

```bash
kubectl apply -f deployment-app.yaml
kubectl get pods -l app=criteo -w
```

**Résultat attendu :**

```
NAME                              READY   STATUS    RESTARTS   AGE
criteo-catalog-xxxxxxxxxx-xxxxx   1/1     Running   0          10s
criteo-catalog-xxxxxxxxxx-yyyyy   1/1     Running   0          10s
criteo-catalog-xxxxxxxxxx-zzzzz   1/1     Running   0          10s
```

**Vérifier la stratégie de déploiement :**

```bash
kubectl describe deployment criteo-catalog | grep -A5 "Strategy\|RollingUpdate"
```

**Résultat attendu :**

```
StrategyType:           RollingUpdate
RollingUpdateStrategy:  0 max unavailable, 1 max surge
```

---

### Étape 1.2 — Rolling Update (mise à jour sans interruption)

> **Contexte :** Chez **Criteo**, la mise à jour d'une image Docker se fait en production sans que les utilisateurs ne le remarquent. Pendant le rolling update, l'ancien et le nouveau Pod coexistent.

**Ouvrir un second terminal et surveiller les Pods en temps réel :**

```bash
kubectl get pods -l app=criteo -w
```

**Dans le premier terminal, déclencher la mise à jour :**

```bash
kubectl set image deployment/criteo-catalog catalog=nginx:1.24-alpine
```

**Résultat attendu dans le terminal de surveillance :**

```
criteo-catalog-old-xxxxx   1/1   Running             0   2m
criteo-catalog-new-aaaaa   0/1   ContainerCreating   0   2s
criteo-catalog-new-aaaaa   1/1   Running             0   8s
criteo-catalog-old-xxxxx   1/1   Terminating         0   2m
criteo-catalog-new-bbbbb   0/1   ContainerCreating   0   2s
...
```

> Un nouveau Pod est créé et passe **Running** avant que l'ancien ne soit supprimé. Résultat : **zéro downtime**.

**Vérifier la fin du rollout :**

```bash
kubectl rollout status deployment/criteo-catalog
```

**Résultat attendu :**

```
deployment "criteo-catalog" successfully rolled out
```

**Consulter l'historique des révisions :**

```bash
kubectl rollout history deployment/criteo-catalog
```

**Résultat attendu :**

```
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

---

### Étape 1.3 — Rollback

> **Contexte :** Chez **Back Market**, si une nouvelle version introduit un bug, le rollback Kubernetes permet de revenir en arrière en quelques secondes, sans reconstruire d'image.

```bash
kubectl rollout undo deployment/criteo-catalog --to-revision=1
kubectl rollout status deployment/criteo-catalog
```

**Résultat attendu :**

```
deployment "criteo-catalog" successfully rolled out
```

**Vérifier que l'image est revenue à la version 1 :**

```bash
kubectl describe deployment criteo-catalog | grep Image
```

**Résultat attendu :**

```
    Image:      nginx:1.25-alpine
```

---

## Partie 2 — Services

### Étape 2.1 — Service ClusterIP (communication interne)

> **Contexte :** Chez **Stripe**, les microservices internes (paiement → fraude → comptabilité) communiquent via des Services ClusterIP. Aucun de ces services n'est exposé à l'extérieur.

Créez le fichier `service-clusterip.yaml` :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: criteo-catalog-service
  labels:
    app: criteo
spec:
  type: ClusterIP
  selector:
    app: criteo
    component: catalog
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
      name: http
```

```bash
kubectl apply -f service-clusterip.yaml
kubectl get svc criteo-catalog-service
```

**Résultat attendu :**

```
NAME                     TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
criteo-catalog-service   ClusterIP   10.96.xxx.xxx   <none>        80/TCP    10s
```

**Vérifier les endpoints (Pods cibles du Service) :**

```bash
kubectl get endpoints criteo-catalog-service
```

**Résultat attendu :**

```
NAME                     ENDPOINTS                                         AGE
criteo-catalog-service   10.244.1.x:80,10.244.2.y:80,10.244.2.z:80        10s
```

> Les 3 IPs correspondent aux 3 Pods du Deployment. Le Service fait le load balancing automatiquement entre eux.

**Tester la résolution DNS interne :**

```bash
kubectl run test-dns --image=busybox:1.36 --rm -it --restart=Never -- nslookup criteo-catalog-service
```

**Résultat attendu :**

```
Server:    10.96.0.10
Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local

Name:      criteo-catalog-service
Address 1: 10.96.xxx.xxx criteo-catalog-service.default.svc.cluster.local
```

> **Important :** Le Service est accessible par son nom `criteo-catalog-service` depuis n'importe quel Pod du même namespace. Kubernetes gère le DNS automatiquement via CoreDNS.

---

### Étape 2.2 — Service NodePort (accès externe)

```bash
kubectl expose deployment criteo-catalog \
  --name=criteo-catalog-nodeport \
  --type=NodePort \
  --port=80 \
  --target-port=80
kubectl get svc criteo-catalog-nodeport
```

**Résultat attendu :**

```
NAME                      TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
criteo-catalog-nodeport   NodePort   10.96.xxx.xxx   <none>        80:3xxxx/TCP   5s
```

> Le port en `3xxxx` (ex: 30742) est le port statique ouvert sur chaque Worker Node. L'application est accessible sur `http://<IP_NODE>:30742`.

---

## Partie 3 — ConfigMaps et Secrets

### Étape 3.1 — Créer une ConfigMap

> **Contexte :** Chez **Spotify**, la configuration de chaque microservice (URLs, niveaux de log, feature flags) est dans un ConfigMap. Modifier la config ne nécessite pas de reconstruire l'image Docker.

```bash
kubectl create configmap criteo-config \
  --from-literal=DB_HOST=postgres-service \
  --from-literal=DB_PORT=5432 \
  --from-literal=LOG_LEVEL=info \
  --from-literal=MAX_CONNECTIONS=100
```

**Résultat attendu :**

```
configmap/criteo-config created
```

**Vérifier le contenu :**

```bash
kubectl get configmap criteo-config -o yaml
```

**Résultat attendu :**

```yaml
apiVersion: v1
data:
  DB_HOST: postgres-service
  DB_PORT: "5432"
  LOG_LEVEL: info
  MAX_CONNECTIONS: "100"
kind: ConfigMap
metadata:
  name: criteo-config
```

---

### Étape 3.2 — Créer un Secret

> **Contexte :** Chez **BNP Paribas**, les mots de passe de bases de données ne sont jamais écrits en clair dans les fichiers de configuration. Ils transitent uniquement par des Secrets Kubernetes.

```bash
kubectl create secret generic criteo-db-secret \
  --from-literal=username=criteo_app \
  --from-literal=password='Sup3rS3cur3P@ss!'
```

**Résultat attendu :**

```
secret/criteo-db-secret created
```

**Vérifier (valeurs encodées en Base64) :**

```bash
kubectl get secret criteo-db-secret -o yaml
```

**Résultat attendu :**

```yaml
apiVersion: v1
data:
  password: U3VwM3JTM2N1cjNQQHNzIQ==
  username: Y3JpdGVvX2FwcA==
kind: Secret
type: Opaque
```

> Les valeurs sont encodées en Base64, jamais en clair dans les fichiers YAML versionnés.

---

### Étape 3.3 — Injecter ConfigMap et Secret dans un Deployment

Créez le fichier `deployment-with-config.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: criteo-catalog-configured
spec:
  replicas: 1
  selector:
    matchLabels:
      app: criteo
      component: catalog-configured
  template:
    metadata:
      labels:
        app: criteo
        component: catalog-configured
    spec:
      containers:
      - name: app
        image: busybox:1.36
        command: ['sh', '-c']
        args:
          - |
            echo "=== Configuration de l'application ==="
            echo "DB_HOST     : $DB_HOST"
            echo "DB_PORT     : $DB_PORT"
            echo "LOG_LEVEL   : $LOG_LEVEL"
            echo "DB_USER     : $DB_USER"
            echo "======================================"
            sleep 3600
        env:
        - name: DB_HOST
          valueFrom:
            configMapKeyRef:
              name: criteo-config
              key: DB_HOST
        - name: DB_PORT
          valueFrom:
            configMapKeyRef:
              name: criteo-config
              key: DB_PORT
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: criteo-config
              key: LOG_LEVEL
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: criteo-db-secret
              key: username
```

```bash
kubectl apply -f deployment-with-config.yaml
kubectl logs -l component=catalog-configured
```

**Résultat attendu :**

```
=== Configuration de l'application ===
DB_HOST     : postgres-service
DB_PORT     : 5432
LOG_LEVEL   : info
DB_USER     : criteo_app
======================================
```

> Notez que `DB_USER` affiche bien `criteo_app` mais le mot de passe n'est jamais loggé — bonne pratique.

**Nettoyage :**

```bash
kubectl delete deployment criteo-catalog criteo-catalog-configured
kubectl delete svc criteo-catalog-service criteo-catalog-nodeport
kubectl delete configmap criteo-config
kubectl delete secret criteo-db-secret
```

---

## Récapitulatif des commandes clés

| Commande | Description |
|---|---|
| `kubectl apply -f <fichier>.yaml` | Créer ou mettre à jour une ressource |
| `kubectl set image deployment/<nom> <conteneur>=<image>` | Déclencher un rolling update |
| `kubectl rollout status deployment/<nom>` | Suivre l'avancement du déploiement |
| `kubectl rollout history deployment/<nom>` | Historique des révisions |
| `kubectl rollout undo deployment/<nom> --to-revision=<N>` | Rollback vers une révision |
| `kubectl expose deployment <nom> --type=<type> --port=<port>` | Créer un Service rapidement |
| `kubectl get endpoints <service>` | Voir les Pods ciblés par un Service |
| `kubectl create configmap <nom> --from-literal=<clé>=<valeur>` | Créer une ConfigMap |
| `kubectl create secret generic <nom> --from-literal=<clé>=<valeur>` | Créer un Secret |
