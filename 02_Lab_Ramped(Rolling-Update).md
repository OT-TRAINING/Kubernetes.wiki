## 1. Ramped(Rolling-Update) Deployment with manifest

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
  replicas: 10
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
  replicas: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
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


# Rolling Deployment with script

Make sure all the previous replica-set and services are deleted.

1. Start with deploying ReplicaSet for version 1 and ReplicaSet for version 2 and its service.
Initially, the Replica count for version 1 will be 5, and version 2 will be 0.

>Go inside code click on deployment strategies directory and under this folder you will find all deployment strategies directories clone them in your local system.
link: https://github.com/OT-TRAINING/Kubernetes


`./rolling.sh`

[[rolling-deployment/1.png]]

2. It will create ReplicaSet for Version 1 as well as Replicaset for version 2 and its Service and Once all the Replicas of version 1 are ready it will show you the current ReplicaSet host and its version.

[[rolling-deployment/2.png]]

3. Test the ReplicaSet progress by hitting a URL loop
```
$ service=$(minikube service my-app --url)
$ while sleep 0.1; do curl "$service"; done
```
[[rolling-deployment/3.png]]

4. Via grafana, You should be able to see that data is being routed to v1 application. Query for viewing the visuals in grafana

```
sum(http_requests_total{app="my-app"}) by (version)
```

5. When the visuals for version 1 start getting generated then after some time  scale-up version 2 and scale down version 1 so that we can switch to version 2 and for that type 'y'

[[rolling-deployment/2.png]]

6. You will see that replicaset version 2 is scaling up and replicaset version 2 is scaling down.

[[rolling-deployment/6.png]]
[[rolling-deployment/7.png]]
[[rolling-deployment/8.png]]
[[rolling-deployment/9.png]]

7. In between the sixth step see that it will randomly start hitting on version 1 and version 2 URL

[[rolling-deployment/4.png]]


8. Finally you can see that version 1 scales down to zero and version 2 have all the traffic.
[[rolling-deployment/5.png]]



9. Now go to your grafana dashboard and see the generated visuals

[[rolling-deployment/10.png]]

10. Cleanup steps
```
$ kubectl delete rs my-app-v1
$ kubectl delete rs my-app-v2
$ kubectl delete svc my-app
```
