# Kubernetes Exercise : Voting App

This repository contains a Kubernetes deployment of the **Example Voting App** (Vote / Result / Worker / Redis / Postgres).
The application is exposed using **NodePort**, **Ingress (NGINX)** and optionally **LoadBalancer** services.

---

## Project Files

- **all.yaml**
  - Creates the `voteapp` namespace
  - PersistentVolumeClaim for PostgreSQL
  - Deployments: `vote`, `result`, `worker`, `redis`, `db`
  - Services:
    - `vote` → NodePort `31000`
    - `result` → NodePort `31001`
    - `redis` → ClusterIP
    - `db` → ClusterIP

- **ingress.yaml**
  - Ingress resource using `ingress-nginx`
  - Host-based routing:
    - `vote.votingapp.com` → `vote` service
    - `result.votingapp.com` → `result` service

- **vote-lb.yaml / result-lb.yaml** (optional)
  - LoadBalancer services
  - `vote-lb`: port `9000`
  - `result-lb`: port `9001`

---

## Prerequisites

- A running Kubernetes cluster
- `kubectl` configured and working
- **ingress-nginx** installed in the cluster
- Local DNS resolution for ingress hostnames

### Windows hosts file
Edit as Administrator:
```
C:\Windows\System32\drivers\etc\hosts
```

Add:
```
127.0.0.1 vote.votingapp.com
127.0.0.1 result.votingapp.com
```

---

## Deploy the Application

### 1. Deploy all core components
```
kubectl apply -f all.yaml
```

Wait for all pods to be ready:
```
kubectl get pods -n voteapp -w
```

### 2. Deploy the Ingress
```
kubectl apply -f ingress.yaml
```

### 3. (Optional) Deploy LoadBalancer services
```
kubectl apply -f vote-lb.yaml
kubectl apply -f result-lb.yaml
```

---

## Verification Commands

```
kubectl get all -n voteapp
kubectl get svc -n voteapp
kubectl get ingress -n voteapp
kubectl describe ingress -n voteapp voting-domain
kubectl get pvc -n voteapp
```

---

## Access the Application

### NodePort access
- Vote: http://localhost:31000
- Result: http://localhost:31001

### Ingress access
- Vote: http://vote.votingapp.com
- Result: http://result.votingapp.com

### LoadBalancer access (optional)
```
kubectl get svc -n voteapp vote-lb result-lb -o wide
```

---

## Logs and Troubleshooting

```
kubectl logs -n voteapp deploy/vote
kubectl logs -n voteapp deploy/result
kubectl logs -n voteapp deploy/worker
kubectl logs -n voteapp deploy/redis
kubectl logs -n voteapp deploy/db
```

---

## Delete Everything

### Option 1 — Delete using YAML files
```
kubectl delete -f ingress.yaml
kubectl delete -f vote-lb.yaml
kubectl delete -f result-lb.yaml
kubectl delete -f all.yaml
```

### Option 2 — Delete the entire namespace
```
kubectl delete ns voteapp
```

Verify cleanup:
```
kubectl get ns
kubectl get all -n voteapp
```
