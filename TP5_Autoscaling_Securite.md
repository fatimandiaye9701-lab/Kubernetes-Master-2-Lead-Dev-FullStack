# TP5 — Autoscaling et Sécurité
## Kubernetes Master 2 — Lead Développeur Full Stack

> **Durée :** 2h00  
> **Objectifs :** HPA, RBAC (Roles, RoleBindings, ServiceAccounts), NetworkPolicies, Security Contexts, ResourceQuotas

---

## Checklist de fin de TP

- [ ] Metrics Server installé et `kubectl top nodes` fonctionnel
- [ ] HPA créé avec scale up observé en direct
- [ ] Scale down automatique observé après arrêt de la charge
- [ ] ServiceAccount créé
- [ ] Role avec permissions limitées créé et testé
- [ ] RoleBinding configuré
- [ ] `can-i` positif pour les actions autorisées, négatif pour les autres
- [ ] NetworkPolicy "deny all" testée (timeout)
- [ ] NetworkPolicy "allow specific" testée (succès)
- [ ] Security Context avec `runAsNonRoot` et `readOnlyRootFilesystem`
- [ ] ResourceQuota configuré et visible par namespace

---

## Partie 1 — Horizontal Pod Autoscaler (HPA)

### Étape 1.1 — Installer le Metrics Server

> **Contexte :** Le HPA a besoin de métriques CPU/mémoire en temps réel pour décider de scaler. Le Metrics Server collecte ces données auprès de chaque Kubelet.

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

**Pour Kind/Minikube, patcher pour désactiver la vérification TLS :**

```bash
kubectl patch deployment metrics-server -n kube-system \
  --type='json' \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

**Vérifier que le Metrics Server est Running :**

```bash
kubectl get pods -n kube-system | grep metrics
```

**Résultat attendu :**

```
metrics-server-xxxxxxxxxx-xxxxx   1/1     Running   0          30s
```

**Vérifier que les métriques remontent (attendre 1 minute) :**

```bash
kubectl top nodes
```

**Résultat attendu :**

```
NAME                    CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
master2-control-plane   150m         3%     1200Mi          15%
master2-worker          80m          2%     800Mi           10%
master2-worker2         75m          1%     750Mi           9%
```

```bash
kubectl top pods
```

**Résultat attendu :**

```
NAME                          CPU(cores)   MEMORY(bytes)
criteo-catalog-xxxxx          3m           8Mi
criteo-catalog-yyyyy          2m           7Mi
```

---

### Étape 1.2 — Déployer une application à scaler

> **Contexte :** Chez **Netflix**, le service de streaming scale automatiquement de quelques Pods le matin à des milliers le soir. Le HPA rend cela entièrement automatique.

Créez le fichier `deployment-hpa.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: netflix-streaming
  labels:
    app: netflix
    component: streaming
spec:
  replicas: 1
  selector:
    matchLabels:
      app: netflix
      component: streaming
  template:
    metadata:
      labels:
        app: netflix
        component: streaming
    spec:
      containers:
      - name: streaming
        image: nginx:alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "50m"      # 50 millicores = 0.05 vCPU
          limits:
            memory: "128Mi"
            cpu: "200m"
```

```bash
kubectl apply -f deployment-hpa.yaml
kubectl expose deployment netflix-streaming \
  --name=netflix-streaming-service \
  --port=80 \
  --target-port=80
```

**Résultat attendu :**

```
deployment.apps/netflix-streaming created
service/netflix-streaming-service exposed
```

---

### Étape 1.3 — Créer le HPA

```bash
kubectl autoscale deployment netflix-streaming \
  --cpu-percent=50 \
  --min=1 \
  --max=5
```

**Résultat attendu :**

```
horizontalpodautoscaler.autoscaling/netflix-streaming autoscaled
```

**Vérifier immédiatement après :**

```bash
kubectl get hpa
```

**Résultat attendu (première minute) :**

```
NAME                REFERENCE                      TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
netflix-streaming   Deployment/netflix-streaming   <unknown>/50%   1         5         1          10s
```

**Après 2 minutes (métriques collectées) :**

```bash
kubectl get hpa
```

**Résultat attendu :**

```
NAME                REFERENCE                      TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
netflix-streaming   Deployment/netflix-streaming   3%/50%    1         5         1          2m
```

> `TARGETS = 3%/50%` : utilisation CPU actuelle / seuil de scaling.

---

### Étape 1.4 — Tester le scale-up avec une charge artificielle

**Ouvrir un terminal dédié à la surveillance :**

```bash
kubectl get hpa netflix-streaming -w
```

**Dans un autre terminal, lancer le générateur de charge :**

```bash
kubectl run load-generator \
  --image=busybox:1.36 \
  --restart=Never \
  -- sh -c "while true; do wget -qO- http://netflix-streaming-service > /dev/null 2>&1; done"
```

**Résultat attendu dans le terminal de surveillance (après 2-3 minutes) :**

```
NAME                REFERENCE                      TARGETS    MINPODS   MAXPODS   REPLICAS
netflix-streaming   Deployment/netflix-streaming   3%/50%     1         5         1
netflix-streaming   Deployment/netflix-streaming   82%/50%    1         5         1
netflix-streaming   Deployment/netflix-streaming   82%/50%    1         5         3
netflix-streaming   Deployment/netflix-streaming   54%/50%    1         5         3
```

> Le HPA a fait passer les réplicas de **1 à 3** automatiquement !

**Arrêter le générateur de charge :**

```bash
kubectl delete pod load-generator
```

**Observer le scale-down (après ~5 minutes) :**

```bash
kubectl get hpa netflix-streaming -w
```

**Résultat attendu :**

```
NAME                REFERENCE                      TARGETS   MINPODS   MAXPODS   REPLICAS
netflix-streaming   Deployment/netflix-streaming   2%/50%    1         5         3
netflix-streaming   Deployment/netflix-streaming   1%/50%    1         5         1
```

> Le scale-down est volontairement lent (5 minutes) pour éviter les oscillations.

---

## Partie 2 — RBAC — Contrôle d'Accès par Rôle

### Étape 2.1 — Créer un namespace et un ServiceAccount

> **Contexte :** Chez **Air France-KLM**, l'équipe Réservation a des permissions Kubernetes limitées : elle peut déployer ses applications, mais ne peut pas voir les Secrets de l'équipe Facturation ni supprimer des ressources critiques.

```bash
kubectl create namespace airfrance
kubectl create serviceaccount reservation-sa -n airfrance
```

**Résultat attendu :**

```
namespace/airfrance created
serviceaccount/reservation-sa created
```

**Vérifier :**

```bash
kubectl get serviceaccount -n airfrance
```

**Résultat attendu :**

```
NAME              SECRETS   AGE
default           0         1m
reservation-sa    0         30s
```

---

### Étape 2.2 — Créer un Role avec permissions limitées

Créez le fichier `role-reservation.yaml` :

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: reservation-manager
  namespace: airfrance
rules:
# Autorisations sur les Deployments
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "watch", "create", "update", "patch"]
  # Note : "delete" est intentionnellement absent
# Autorisations sur les Pods et leurs logs
- apiGroups: [""]
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]
# Autorisations sur les Services (lecture seule)
- apiGroups: [""]
  resources: ["services"]
  verbs: ["get", "list", "watch"]
```

```bash
kubectl apply -f role-reservation.yaml
kubectl get role -n airfrance
```

**Résultat attendu :**

```
NAME                   CREATED AT
reservation-manager    2024-01-01T00:00:00Z
```

**Inspecter le détail du Role :**

```bash
kubectl describe role reservation-manager -n airfrance
```

**Résultat attendu :**

```
Name:         reservation-manager
Labels:       <none>
PolicyRule:
  Resources         Non-Resource URLs  Resource Names  Verbs
  ---------         -----------------  --------------  -----
  deployments       []                 []              [get list watch create update patch]
  pods/log          []                 []              [get list watch]
  pods              []                 []              [get list watch]
  services          []                 []              [get list watch]
```

---

### Étape 2.3 — Lier le Role au ServiceAccount

Créez le fichier `rolebinding-reservation.yaml` :

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: reservation-binding
  namespace: airfrance
subjects:
- kind: ServiceAccount
  name: reservation-sa
  namespace: airfrance
roleRef:
  kind: Role
  name: reservation-manager
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f rolebinding-reservation.yaml
kubectl get rolebinding -n airfrance
```

**Résultat attendu :**

```
NAME                   ROLE                       AGE
reservation-binding    Role/reservation-manager   10s
```

---

### Étape 2.4 — Tester les permissions avec `kubectl auth can-i`

```bash
kubectl auth can-i get deployments -n airfrance \
  --as=system:serviceaccount:airfrance:reservation-sa
```

**Résultat attendu :** `yes`

```bash
kubectl auth can-i create deployments -n airfrance \
  --as=system:serviceaccount:airfrance:reservation-sa
```

**Résultat attendu :** `yes`

```bash
kubectl auth can-i delete deployments -n airfrance \
  --as=system:serviceaccount:airfrance:reservation-sa
```

**Résultat attendu :** `no`

```bash
kubectl auth can-i get secrets -n airfrance \
  --as=system:serviceaccount:airfrance:reservation-sa
```

**Résultat attendu :** `no`

```bash
kubectl auth can-i get pods -n default \
  --as=system:serviceaccount:airfrance:reservation-sa
```

**Résultat attendu :** `no`

> **Conclusion :** Le ServiceAccount peut lire et créer des Deployments dans `airfrance`, mais ne peut ni les supprimer, ni voir les Secrets, ni accéder à d'autres namespaces.

---

## Partie 3 — NetworkPolicies

### Étape 3.1 — Créer les namespaces et applications de test

> **Contexte :** Chez **Airbus**, des NetworkPolicies strictes empêchent les systèmes de divertissement des passagers de communiquer avec les systèmes de navigation du cockpit.

```bash
kubectl create namespace frontend
kubectl create namespace backend

kubectl create deployment web-front --image=nginx:alpine --port=80 -n frontend
kubectl expose deployment web-front --name=web-service --port=80 --target-port=80 -n frontend

kubectl create deployment api-back --image=nginx:alpine --port=80 -n backend
kubectl expose deployment api-back --name=api-service --port=80 --target-port=80 -n backend
```

**Résultat attendu :**

```
namespace/frontend created
namespace/backend created
deployment.apps/web-front created
service/web-service exposed
deployment.apps/api-back created
service/api-service exposed
```

**Tester la connectivité par défaut (doit fonctionner) :**

```bash
kubectl run test-pod --image=busybox:1.36 --rm -it --restart=Never -n frontend \
  -- wget -qO- --timeout=5 http://api-service.backend
```

**Résultat attendu :**

```html
<!DOCTYPE html>
<html>
...
```

---

### Étape 3.2 — Appliquer une politique "Deny All Ingress"

Créez le fichier `netpol-deny-all.yaml` :

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-ingress
  namespace: backend
spec:
  podSelector: {}     # S'applique à TOUS les Pods du namespace backend
  policyTypes:
  - Ingress           # Bloque tout le trafic entrant
```

```bash
kubectl apply -f netpol-deny-all.yaml
```

**Tester à nouveau (doit échouer) :**

```bash
kubectl run test-pod --image=busybox:1.36 --rm -it --restart=Never -n frontend \
  -- wget -qO- --timeout=5 http://api-service.backend
```

**Résultat attendu :**

```
wget: download timed out
```

> **La connexion est bloquée !** La NetworkPolicy a coupé tout le trafic entrant dans le namespace `backend`.

---

### Étape 3.3 — Autoriser uniquement le frontend à parler au backend

```bash
# Supprimer la politique "deny all"
kubectl delete networkpolicy deny-all-ingress -n backend

# Ajouter un label au namespace frontend (requis pour le namespaceSelecotr)
kubectl label namespace frontend name=frontend
```

Créez le fichier `netpol-allow-frontend.yaml` :

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-frontend
  namespace: backend
spec:
  podSelector:
    matchLabels:
      app: api-back       # S'applique uniquement aux Pods api-back
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: frontend  # Autorise uniquement le namespace frontend
    ports:
    - protocol: TCP
      port: 80
```

```bash
kubectl apply -f netpol-allow-frontend.yaml
```

**Test depuis le namespace frontend (doit réussir) :**

```bash
kubectl run test-pod --image=busybox:1.36 --rm -it --restart=Never -n frontend \
  -- wget -qO- http://api-service.backend
```

**Résultat attendu :**

```html
<!DOCTYPE html>
<html>
<head><title>Welcome to nginx!</title></head>
...
```

**Test depuis le namespace `default` (doit échouer) :**

```bash
kubectl run test-pod --image=busybox:1.36 --rm -it --restart=Never \
  -- wget -qO- --timeout=5 http://api-service.backend
```

**Résultat attendu :**

```
wget: download timed out
```

> **Résultat :** Seul le frontend peut parler au backend. Tout autre namespace est bloqué.

---

## Partie 4 — Security Context

### Étape 4.1 — Pod sécurisé (non-root, filesystem en lecture seule)

> **Contexte :** Chez **BNP Paribas**, tous les Pods de production sont soumis à un audit de sécurité. Aucun Pod ne peut tourner en `root`. Le système de fichiers est en lecture seule pour limiter l'impact d'une intrusion.

Créez le fichier `pod-secure.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
spec:
  securityContext:
    runAsUser: 1000             # UID non-root
    runAsGroup: 3000            # GID
    runAsNonRoot: true          # Interdit de tourner en root
    fsGroup: 2000               # GID pour les volumes montés
  containers:
  - name: app
    image: nginx:alpine
    securityContext:
      allowPrivilegeEscalation: false    # Impossible d'obtenir plus de privilèges
      readOnlyRootFilesystem: true       # Système de fichiers racine en lecture seule
      capabilities:
        drop:
        - ALL                            # Retirer toutes les capabilities Linux
        add:
        - NET_BIND_SERVICE               # Autoriser uniquement l'écoute sur port < 1024
```

```bash
kubectl apply -f pod-secure.yaml
kubectl get pod secure-pod
```

**Résultat attendu :**

```
NAME         READY   STATUS    RESTARTS   AGE
secure-pod   1/1     Running   0          10s
```

**Vérifier que le Pod tourne bien en non-root :**

```bash
kubectl exec secure-pod -- id
```

**Résultat attendu :**

```
uid=1000 gid=3000 groups=2000,3000
```

**Vérifier que le filesystem est en lecture seule :**

```bash
kubectl exec secure-pod -- touch /test-file
```

**Résultat attendu :**

```
touch: /test-file: Read-only file system
```

**Nettoyage :**

```bash
kubectl delete pod secure-pod
```

---

## Partie 5 — ResourceQuotas

### Étape 5.1 — Limiter les ressources d'un namespace

> **Contexte :** Chez **Air France**, chaque équipe a un budget de ressources Kubernetes fixe. L'équipe Réservation ne peut pas monopoliser tous les CPU du cluster au détriment de l'équipe Facturation.

Créez le fichier `resourcequota.yaml` :

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: airfrance-quota
  namespace: airfrance
spec:
  hard:
    requests.cpu: "4"
    requests.memory: "8Gi"
    limits.cpu: "8"
    limits.memory: "16Gi"
    pods: "20"
    services: "10"
    persistentvolumeclaims: "5"
```

```bash
kubectl apply -f resourcequota.yaml
kubectl get resourcequota -n airfrance
```

**Résultat attendu :**

```
NAME               AGE   REQUEST                                                              LIMIT
airfrance-quota    10s   requests.cpu: 0/4, requests.memory: 0/8Gi, pods: 0/20,              limits.cpu: 0/8, limits.memory: 0/16Gi
                         services: 0/10, persistentvolumeclaims: 0/5
```

**Inspecter le détail :**

```bash
kubectl describe resourcequota airfrance-quota -n airfrance
```

**Résultat attendu :**

```
Name:                    airfrance-quota
Namespace:               airfrance
Resource                 Used   Hard
--------                 ----   ----
limits.cpu               0      8
limits.memory            0      16Gi
persistentvolumeclaims   0      5
pods                     0      20
requests.cpu             0      4
requests.memory          0      8Gi
services                 0      10
```

**Nettoyage global :**

```bash
kubectl delete deployment netflix-streaming
kubectl delete svc netflix-streaming-service
kubectl delete hpa netflix-streaming
kubectl delete namespace airfrance frontend backend
```

---

## Récapitulatif des commandes clés

| Commande | Description |
|---|---|
| `kubectl top nodes` | Consommation CPU/RAM des nœuds |
| `kubectl top pods` | Consommation CPU/RAM des Pods |
| `kubectl autoscale deployment <nom> --cpu-percent=<seuil> --min=<N> --max=<N>` | Créer un HPA |
| `kubectl get hpa -w` | Surveiller le HPA en temps réel |
| `kubectl auth can-i <verbe> <ressource> -n <ns> --as=<sa>` | Tester les permissions d'un ServiceAccount |
| `kubectl create serviceaccount <nom> -n <ns>` | Créer un ServiceAccount |
| `kubectl apply -f role.yaml` | Créer un Role |
| `kubectl apply -f rolebinding.yaml` | Créer un RoleBinding |
| `kubectl apply -f networkpolicy.yaml` | Appliquer une NetworkPolicy |
| `kubectl get networkpolicies -n <ns>` | Lister les NetworkPolicies |
| `kubectl describe resourcequota -n <ns>` | Voir l'utilisation du quota |
