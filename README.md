# GLPI + MySQL em Kubernetes (Kind)

Este repositório contém um laboratório para subir **GLPI** e **MySQL** em um cluster Kubernetes local usando **Kind (Kubernetes IN Docker)**.

Os manifests Kubernetes ficam nos arquivos YAML do repositório (Deployments, Services e PVCs). As variáveis de ambiente são carregadas via **Secrets**, criados a partir de arquivos `.env`.

---

## Pré-requisitos

Antes de iniciar, certifique-se de ter instalado:

- Docker
- Kind
- kubectl

---

## 1. Criar o cluster Kubernetes com Kind

Crie um cluster local usando o Kind:

```bash
kind create cluster --name glpi-lab
kubectl cluster-info --context kind-glpi-lab
```

## 2. Configurar variáveis de ambiente

O projeto utiliza arquivos .env para definir variáveis sensíveis, que são convertidas em Secrets no Kubernetes.

Crie os arquivos reais a partir dos exemplos:

```bash
cp .env.mysql.example .env.mysql
cp .env.glpi.example .env.glpi
```

Edite os arquivos conforme necessário:

* .env.mysql: configurações do banco (usuário, senha, nome do banco, etc.)
* .env.glpi: configurações de conexão do GLPI com o MySQL

>⚠️ Importante: no .env.glpi, o host do banco deve ser mysql, que é o nome do Service do MySQL no cluster.

## 3. Criar Secrets no Kubernetes

Os Deployments utilizam envFrom.secretRef. Portanto, os Secrets devem ser criados antes de aplicar os manifests.

```bash
kubectl create secret generic mysql-env --from-env-file=.env.mysql
kubectl create secret generic glpi-env --from-env-file=.env.glpi
```

Verifique:

```bash
kubectl get secrets
```

## Criar os PersistentVolumeClaims (PVCs)

Os dados do MySQL e do GLPI são persistidos via PVCs.

```bash
kubectl apply -f pvc-mysql.yaml
kubectl apply -f pvc-glpi.yaml
```

Verifique o status:

```bash
kubectl get pvc
```

## 5. Subir MySQL e GLPI

Aplique os Services e Deployments:

```bash
kubectl apply -f mysql-service.yaml
kubectl apply -f mysql-deployment.yaml

kubectl apply -f glpi-service.yaml
kubectl apply -f glpi-deployment.yaml
```

Acompanhe a criação dos pods:

```bash
kubectl get pods
```

## 6. Acessar o GLPI

O Service do GLPI é do tipo ClusterIP. Para acessar localmente, utilize port-forward:

```bash
kubectl port-forward svc/glpi 8080:80
```

Acesse no navegador:

```bash
http://localhost:8080
```

----

## Troubleshooting

Ver logs do GLPI
```bash
kubectl get pods -l app=glpi
kubectl logs -l app=glpi --tail=200
```

Ver logs do MySQL
```bash
kubectl logs -l app=mysql --tail=200
```

Ver Services
```bash
kubectl get svc
```

## Limpeza do ambiente

Remover recursos do Kubernetes

```bash
kubectl delete -f glpi-deployment.yaml -f glpi-service.yaml
kubectl delete -f mysql-deployment.yaml -f mysql-service.yaml
kubectl delete -f pvc-glpi.yaml -f pvc-mysql.yaml
kubectl delete secret glpi-env mysql-env
```
Remover o cluster Kind

```bash
kind delete cluster --name glpi-lab
```
----

## Observações sobre a configuração

### GLPI

* Deployment com 4 réplicas

* Porta do container: 80

* Volume persistente montado em /var/glpi

* Variáveis de ambiente via Secret glpi-env

### MySQL

* Deployment com 1 réplica

* Porta do container: 3306

* Volume persistente montado em /var/lib/mysql

* Variáveis de ambiente via Secret mysql-env

* MYSQL_RANDOM_ROOT_PASSWORD=yes habilitado