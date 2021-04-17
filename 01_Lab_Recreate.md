## 1. Recreate Deployment with manifest

We will work with 2 deployment files with different application versions (V1 & V2)

* Save the below YAML with the name app-v1-deploy.yaml and then apply it
 
**Remember** to change team name from "team-z" to your team name

` sed -i 's/my-app-team-z/my-app-team-name/g' app-v1-deploy.yaml `

`sed -i 's/my-app-team-z/my-app-team-name/g' app-v2-deploy.yaml `

`$ kubectl apply -f app-v1-deploy.yaml`

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  labels:
    app: my-app
spec:
  replicas: 3
  strategy:
    type: Recreate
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

* if the pods are up and running test the deployment is successful or not
```
$ kubectl create deployment nginx --image nginx
$ kubectl exec -it nginx_POD -- bash 
$ while sleep 0.1; do curl my-app; done
```
* See the visuals in grafana as they will be start getting generated for version 1.


[http://grafana-lab.mygurukulam.org/login](http://grafana-lab.mygurukulam.org/login)

Username and password for grafana is 

> Username: admin   
> Password: admin@123

* After 1 minute or 40 seconds apply the second YAML file (app-v2-deploy.yaml)
`$ kubectl apply -f app-v2-deploy.yaml`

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
      app: my-app-team-z
  strategy:
    type: Recreate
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

[[recreate-deployment/RR101.png]]

> **from the visuals you will see a small downtime when switching the application from version(v1) to v2.**
# BONUS

## 2. Recreate Deployment with Script

Make sure all the previous replica-set and services are deleted.

> For performing the script you need to clone the repository  and take a pull from sandy branch
```
$ git clone https://github.com/OT-TRAINING/Kubernetes.git
$ cd deployment-strategies/
$ cd recreate/
```



Basically we have divided our script into steps.

* make initialSetup
  * Applying rs1.yaml , rs2.yaml and service.yaml 
    * [[recreate-deployment/RR102.png]]

* make deployment
  * Scaling down rs1.yaml to zero and scaling up rs2.yaml to five.
    * [[recreate-deployment/RR103.png]]


* make rollback
  * Scaling down rs2.yaml to zero and scaling up rs1.yaml to five.
    * [[recreate-deployment/RR104.png]]


* make tearDown
  * deleting rs1.yaml, rs2.yaml and service.yaml
    * [[recreate-deployment/RR105.png]]
