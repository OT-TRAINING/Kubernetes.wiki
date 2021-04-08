# Kubernetes Deployment Strategies LAB
>##  Prerequisites
* Minikube (if you don't have any cloud access)
* helm (version 3 and above)
Before performing direct deployments first we will set up Prometheus and grafana so that we can monitor what's happening as well as from visuals we will be having a clear idea of Deployment Strategies.


**1. Add helm table repo**
```
$ helm repo add stable https://charts.helm.sh/stable
```
**2. Create a namespace**
```
$ kubectl create ns monitoring
```
**3. Install Prometheus**
```
$ helm install prometheus\
    --namespace=monitoring \
    stable/prometheus
``` 
**4. Install Grafana**
```
$ helm install grafana\
    --namespace=monitoring \
    --set=adminUser=admin \
    --set=adminPassword=admin \
    --set=service.type=NodePort \
    stable/grafana
```
**5. See the Pods are running or not**
```
$ kubectl get pods -n monitoring
```
**6. For viewing the grafana dashboard**

```
$ minikube service grafana -n monitoring
```
 Setup your account according to your preference.

**7. Inside Grafana you have to configure Prometheus as its data sources so for that you need to follow the below steps:**
```
Name: prometheus
Type: Prometheus
Url: http://prometheus-server
Access: Server
```

Save and test the connection established in grafana.

## 1. Recreate Deployment

We will work with 2 deployment files with different application versions (V1 & V2)

First, you need to apply the below deployment and along with that go to your grafana dashboard add a panel to see the visuals of your deployment in progress and for that edit the panel select visualization as bar graph and use the below query to see all the deployment strategies one by one.

* Query
```
sum(http_requests_total{app="my-app"}) by (version)

```

* Save the below YAML with the name app-v1.yaml and then apply it
 
`$ kubectl apply -f app-v1.yaml`

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  labels:
    app: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
        version: v1.0.0
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "9101"
    spec:
      containers:
      - name: my-app
        image: containersol/k8s-deployment-strategies
        ports:
        - name: http
          containerPort: 8080
        - name: probe
          containerPort: 8086
        env:
        - name: VERSION
          value: v1.0.0
        livenessProbe:
          httpGet:
            path: /live
            port: probe
          initialDelaySeconds: 5
          periodSeconds: 5
        readinessProbe:
          httpGet:
            path: /ready
            port: probe
          periodSeconds: 5
---
apiVersion: v1 
kind: Service
metadata:
  name: my-app
  labels:
    app: my-app
spec:
  type: NodePort
  ports:
  - name: http
    port: 80
    targetPort: http
  selector:
    app: my-app

```
* Now see the pods are running or not

```
$ kubectl get pods
```

* if the pods are up and running test the deployment is successful or not

```
$ curl $(minikube service my-app --url)
```

* Test the deployment progress by hitting  a URL loop
```
$ service=$(minikube service my-app --url)
$ while sleep 0.1; do curl "$service"; done
```
* See the visuals in grafana as they will be start getting generated for version 1.

* After 1 minute or 40 seconds apply the second YAML file (app-v2.yaml)

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  labels:
    app: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
        version: v2.0.0
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "9101"
    spec:
      containers:
      - name: my-app
        image: containersol/k8s-deployment-strategies
        ports:
        - name: http
          containerPort: 8080
        - name: probe
          containerPort: 8086
        env:
        - name: VERSION
          value: v2.0.0
        livenessProbe:
          httpGet:
            path: /live
            port: probe
          initialDelaySeconds: 5
          periodSeconds: 5
        readinessProbe:
          httpGet:
            path: /ready
            port: probe
          periodSeconds: 5

```
* Now see the pods are running or not

```
$ kubectl get pods
```

* if the pods are up and running test the deployment is successful or not

```
$ curl $(minikube service my-app --url)
```

* Test the deployment progress by hitting  a URL loop
```
$ service=$(minikube service my-app --url)
$ while sleep 0.1; do curl "$service"; done
```
* See the visuals in grafana as they will be start getting generated for version 2.

> **from the visuals you will see a small downtime when switching the application from version(v1) to v2.**


