# Kubernetes Deployment Strategies LAB
>##  Prerequisites
* Minikube (if you don't have any cloud access)
* helm (version 3 and above)
Before performing direct deployments first we will set up Prometheus and grafana so that we can monitor what's happening as well as from visuals we will be having a clear idea of Deployment Strategies.
* helm installation
```
$ curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3
$ chmod 700 get_helm.sh
$ ./get_helm.sh
```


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
$ kubectl get service grafana -n monitoring
```
 Setup your account according to your preference.

>Initial Username and password for grafana
* Username - admin
* password - admin

**7. Inside Grafana you have to configure Prometheus as its data sources so for that you need to follow the below steps:**
```
Name: prometheus
Type: Prometheus
Url: http://prometheus-server
Access: Server
```

Save and test the connection established in grafana.

**8. Now Click on the Deployment you want to perform and you will be redirected to its steps page**
* [Recreate Deployment](https://github.com/OT-TRAINING/Kubernetes/wiki/Recreate-Deployment-with-Script)
* [Ramped(Rolling-Update) Deployment](https://github.com/OT-TRAINING/Kubernetes/wiki/Ramped(Rolling-Update)-Deployment-with-script)
* [Blue-Green Deployment](https://github.com/OT-TRAINING/Kubernetes/wiki/Blue-Green-Deployment)

