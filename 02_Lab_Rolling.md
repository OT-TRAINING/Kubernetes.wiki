## 1. Rolling-Update(Ramped) Deployment with manifest

We will work with 2 deployment files with different application versions (V1 & V2)

* Save the below YAML with the name app-v1.yaml and then apply it

**Remember** to change team name from "team-z" to your team name

` sed -i 's/my-app-team-z/my-app-team-name/g' app-v1.yaml `

`sed -i 's/my-app-team-z/my-app-team-name/g' app-v2.yaml `
 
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
      app: my-app-team-z
  template:
    metadata:
      labels:
        app: my-app-team-z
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
    app: my-app-team-z
spec:
  type: NodePort
  ports:
  - name: http
    port: 80
    targetPort: http
  selector:
    app: my-app-team-z

```
**Remember** to change team name from "team-z" to your team name
* Now see the pods are running or not


```
$ kubectl get pods
```

* if the pods are up and running then test the deployment is successful or not
> Hit the loop in the backend
```
$ kubectl create deployment nginx --image=nginx
$ kubectl exec -it nginx -- bash 
$ while sleep 0.1; do curl my-app; done
```
* See the visuals in grafana as they will be start getting generated for version 1.


[http://grafana-lab.mygurukulam.org/login](http://grafana-lab.mygurukulam.org/login)

Username and password for grafana is 

> Username: admin   
> Password: admin@123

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
      app: my-app-team-z
  template:
    metadata:
      labels:
        app: my-app-team-z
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
> Hit the loop in the backend
```
$ kubectl exec -it nginx -- bash 
$ while sleep 0.1; do curl my-app; done
```

* See the visuals in grafana as they will be start getting generated for version 2.

[[rolling-deployment/GR101.png]]

# BONUS
## Rolling Deployment with script

Make sure all the previous replica-set and services are deleted.

> For performing the script you need to clone the repository and take a pull from sandy branch 
```
$ git clone https://github.com/OT-TRAINING/Kubernetes.git
$ cd deployment-strategies/
$ cd rolling-update/
```

Basically we have divided our script into steps.

* make initialSetup
  * Applying rs1.yaml , rs2.yaml and service.yaml 
    * [[rolling-deployment/GR102.png]]

* make deployment
  * Scaling down rs1.yaml one by one along with scaling up rs2.yaml one by one
    * [[rolling-deployment/GR103.png]]

    * [[rolling-deployment/GR104.png]]

* make rollback
  * scaling up rs1.yaml one by one along with scaling down rs2.yaml one by one
    * [[rolling-deployment/GR105.png]]

    * [[rolling-deployment/GR106.png]]

* make tearDown
  * deleting rs1.yaml, rs2.yaml and service.yaml
    * [[rolling-deployment/GR107.png]]