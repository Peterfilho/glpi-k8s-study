# GLPI + MySQL on Kubernetes (Kind)

This repository contains a lab for running **GLPI** and **MySQL** on a local Kubernetes cluster using **Kind (Kubernetes IN Docker)**.

The Kubernetes manifests are the YAML files in this repository (Deployments, Services and PVCs). Environment variables are loaded through **Secrets** created from `.env` files.

---

## Prerequisites

Before you start, make sure you have installed:

- Docker
- Kind
- kubectl

---

## 1. Create the Kubernetes cluster with Kind

Create a local cluster with Kind:

```bash
kind create cluster --name glpi-lab
kubectl cluster-info --context kind-glpi-lab
```

## 2. Configure environment variables

The project uses `.env` files to define sensitive variables, which are turned into Kubernetes Secrets.

Create the real files from the examples:

```bash
cp .env.mysql.example .env.mysql
cp .env.glpi.example .env.glpi
```

Edit the files as needed:

* `.env.mysql`: database settings (user, password, database name, etc.)
* `.env.glpi`: GLPI connection settings for MySQL

> ⚠️ Important: in `.env.glpi`, the database host must be `mysql`, which is the name of the MySQL Service in the cluster.

## 3. Create the Kubernetes Secrets

The Deployments use `envFrom.secretRef`, so the Secrets must exist before the manifests are applied.

```bash
kubectl create secret generic mysql-env --from-env-file=.env.mysql
kubectl create secret generic glpi-env --from-env-file=.env.glpi
```

Check:

```bash
kubectl get secrets
```

## 4. Create the PersistentVolumeClaims (PVCs)

MySQL and GLPI data are persisted through PVCs.

```bash
kubectl apply -f pvc-mysql.yaml
kubectl apply -f pvc-glpi.yaml
```

Check the status:

```bash
kubectl get pvc
```

## 5. Deploy MySQL and GLPI

Apply the Services and Deployments:

```bash
kubectl apply -f mysql-service.yaml
kubectl apply -f mysql-deployment.yaml

kubectl apply -f glpi-service.yaml
kubectl apply -f glpi-deployment.yaml
```

Watch the pods being created:

```bash
kubectl get pods
```

## 6. Access GLPI

The GLPI Service is of type ClusterIP. To access it locally, use port-forward:

```bash
kubectl port-forward svc/glpi 8080:80
```

Open in your browser:

```
http://localhost:8080
```

---

## Troubleshooting

GLPI logs:

```bash
kubectl get pods -l app=glpi
kubectl logs -l app=glpi --tail=200
```

MySQL logs:

```bash
kubectl logs -l app=mysql --tail=200
```

Services:

```bash
kubectl get svc
```

## Cleanup

Remove the Kubernetes resources:

```bash
kubectl delete -f glpi-deployment.yaml -f glpi-service.yaml
kubectl delete -f mysql-deployment.yaml -f mysql-service.yaml
kubectl delete -f pvc-glpi.yaml -f pvc-mysql.yaml
kubectl delete secret glpi-env mysql-env
```

Delete the Kind cluster:

```bash
kind delete cluster --name glpi-lab
```

---

## Configuration notes

### GLPI

* Deployment with 4 replicas
* Container port: 80
* Persistent volume mounted at `/var/glpi`
* Environment variables from the `glpi-env` Secret

### MySQL

* Deployment with 1 replica
* Container port: 3306
* Persistent volume mounted at `/var/lib/mysql`
* Environment variables from the `mysql-env` Secret
* `MYSQL_RANDOM_ROOT_PASSWORD=yes` enabled
