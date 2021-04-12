## 1. Recreate Deployment with manifest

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
`$ kubectl apply -f app-v2.yaml`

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

# 2. Recreate Deployment with Script

Make sure all the previous replica-set and services are deleted.

1. Start with deploying ReplicaSet for version 1 and its service.
 >Go inside code click on deployment strategies directory and under this folder you will find all deployment strategies directories clone them in your local system.
link: https://github.com/OT-TRAINING/Kubernetes

`./recreate.sh`

2. It will create ReplicaSet for Version 1 and its Service and Once all the Replicas of version 1 are ready it will show you the current ReplicaSet host and its version.

[[recreate-deployment/1.png]]


3. Test the ReplicaSet progress by hitting a URL loop

```
$ service=$(minikube service my-app --url)
$ while sleep 0.1; do curl "$service"; done
```
[[recreate-deployment/6.png]]

* Via grafana, You should be able to see that data is being routed to v1 application.
Query for viewing the visuals in grafana 
```
sum(http_requests_total{app="my-app"}) by (version)
```

4. Now For switching from version1 to version2 to you have scale the Replicaset and for that you have to press 'y'

[[recreate-deployment/2.png]]

5. It will start to scale down the replicaset of v1 to 0 and then it will apply the replicaset for version 2 

[[recreate-deployment/3.png]]

6. Once done it will show you the current ReplicaSet host and its version.

[[recreate-deployment/4.png]]

7. In between switching the version 1 to version 2 you will observe a downtime in your terminal like below

[[recreate-deployment/7.png]]

8. And after some time you will see your version 2 is up and running

[[recreate-deployment/8.png]]

9. Now go to your grafana dashboard and see the generated visuals

[[recreate-deployment/5.png]]

10. Cleanup steps

```
$ kubectl delete rs my-app
$ kubectl delete svc my-app
```
