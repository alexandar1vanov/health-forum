# Health Forum - Startup Guide

## Prerequisites
- Docker Desktop running
- Minikube installed

---

## Every time you want to start the project

**1. Start minikube**
```powershell
minikube start
```

**2. Check everything is running**
```powershell
kubectl get pods -n health-forum
```
Wait until all pods show `Running`.

**3. Open a separate PowerShell window as Administrator and run the tunnel (keep it open)**
```powershell
minikube tunnel
```

**4. Open browser and go to:**
```
http://health-forum.local
```

---

## If the backend pods are crashing (CrashLoopBackOff)

This is the Flyway database issue. Wipe the DB and restart:
```powershell
kubectl delete statefulset postgres -n health-forum
kubectl delete pvc -n health-forum --all
kubectl apply -f k8s/
```

---

## If you pushed new code and want to redeploy
```powershell
# Build and push new images
docker build -t alexandar1vanov/health-forum-backend:latest ./backend
docker push alexandar1vanov/health-forum-backend:latest

docker build -t alexandar1vanov/health-forum-frontend:latest ./frontend
docker push alexandar1vanov/health-forum-frontend:latest

# Restart the deployments to pull new images
kubectl rollout restart deployment/backend -n health-forum
kubectl rollout restart deployment/frontend -n health-forum
```

---

## Useful debug commands
```powershell
kubectl get pods -n health-forum                # see pod status
kubectl logs <pod-name> -n health-forum         # see pod logs
kubectl describe pod <pod-name> -n health-forum # detailed pod info
```
