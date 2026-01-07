# Laboratório Kubernetes – Persistência de Dados com MySQL no Minikube

## 🎯 Objetivo
Demonstrar como garantir a persistência de dados em uma aplicação MySQL executando em Kubernetes, utilizando PersistentVolume (PV) e PersistentVolumeClaim (PVC), evitando perda de dados durante a recriação de Pods.

---

## 🧱 Ambiente
- Sistema operacional: Linux
- Kubernetes local: Minikube
- Driver: Docker
- Banco de dados: MySQL 8.0
- Orquestração: Kubernetes
- Namespace: default

---

## ⚙️ Preparação do Cluster

O cluster apresentou limitação de memória inicialmente, impedindo o agendamento dos Pods. Após ajuste da capacidade do Minikube para o máximo suportado pelo host, o cluster foi recriado com sucesso.

```bash
minikube stop
minikube delete
minikube start --memory=2972mb --cpus=2

📦 Criação do PersistentVolumeClaim

O PVC é responsável por solicitar armazenamento persistente para o MySQL.

apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi

Aplicação:

kubectl apply -f mysql-pvc.yaml

🐬 Deployment do MySQL

O MySQL foi configurado para utilizar o PVC como volume persistente em /var/lib/mysql.
A injeção automática do Istio foi desativada para reduzir o consumo de recursos.

apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
      annotations:
        sidecar.istio.io/inject: "false"
    spec:
      containers:
        - name: mysql
          image: mysql:8.0
          ports:
            - containerPort: 3306
          env:
            - name: MYSQL_ROOT_PASSWORD
              value: rootpassword
            - name: MYSQL_DATABASE
              value: techsafe
          volumeMounts:
            - name: mysql-storage
              mountPath: /var/lib/mysql
      volumes:
        - name: mysql-storage
          persistentVolumeClaim:
            claimName: mysql-pvc

Aplicação:

kubectl apply -f mysql-deployment.yaml

🌐 Service do MySQL

O Service permite a comunicação interna com o banco de dados.

apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  selector:
    app: mysql
  ports:
    - port: 3306
      targetPort: 3306

Aplicação:

kubectl apply -f mysql-service.yaml

🔍 Validação

Verificação dos recursos criados:

kubectl get pods
kubectl get pvc
kubectl get svc

O Pod do MySQL permaneceu em estado Running e o PVC em Bound, garantindo a persistência dos dados mesmo após a recriação do Pod.
