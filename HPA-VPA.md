Welcome to the Kubernetes wiki!


1. Simulate HPA using docker.

Raise a PR in the following branch with the code to scale the docker container
```
https://github.com/OT-SIMULATOR-KIT/SchedulerSimulator/tree/sandy
```

[[images/scaling.png]]


2. Base work

2.a install kubectl by following
https://kubernetes.io/docs/tasks/tools/install-kubectl/

2.b
copy the content of  following link 
https://ctxt.io/2/AACgThTKFw
to "~/.kube/config"

create ns
Start by creating your team's namespace by
```
kubectl create ns TEAM-NAME
```

[[images/ns.png]]


2.c
 Copy the below code to a file php-apache.yaml and apply it by
```
kubectl -n TEAM-NAME apply -f php-apache.yaml
```

it will create a deployment and a service
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-apache
spec:
  selector:
    matchLabels:
      run: php-apache
  replicas: 1
  template:
    metadata:
      labels:
        run: php-apache
    spec:
      containers:
      - name: php-apache
        image: k8s.gcr.io/hpa-example
        ports:
        - containerPort: 80
        resources:
          limits:
            cpu: 500m
          requests:
            cpu: 200m
---
apiVersion: v1
kind: Service
metadata:
  name: php-apache
  labels:
    run: php-apache
spec:
  ports:
  - port: 80
  selector:
    run: php-apache

```

2.d Run the following command to verify the deployment

```
kubectl -n TEAM-NAME get pods
kubectl -n TEAM-NAME get deployment
kubectl -n TEAM-NAME get service
```

3.a HPA
To create HPA with CPU utilization of 70%

```
kubectl -n TEAM-NAME apply -f hpa.yaml
```


```
apiVersion: autoscaling/v2beta2
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70

```

[[images/apply_hpa.png]]


[[images/image (5).png]]

Describe HPA

[[images/image (14).png]]


3.b To test the load we run the following command

`kubectl -n TEAM-NAME run -i --tty load-generator --rm --image=busybox --restart=Never -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://php-apache; done"`


[[images/load_generator.png]]


3.c  

Delete the pod to put load
```
kubectl -n TEAM-NAME delete pods load-generator
```
wait for pods to descale to 2


Then Delete the HPA

```
kubectl -n TEAM-NAME delete -f hpa.yaml
```
[[images/image (12).png]]

4 VPA
Note: Remember to delete HPA before continuing. HPA and VPA should not be configured together on same resource.

4.a applying VPA

Copy the paste the code and name it as vpa. yaml

```
apiVersion: "autoscaling.k8s.io/v1"
kind: VerticalPodAutoscaler
metadata:
  name: hamster-vpa
spec:
  targetRef:
    apiVersion: "apps/v1"
    kind: Deployment
    name: php-apache
  resourcePolicy:
    containerPolicies:
      - containerName: '*'
        minAllowed:
          cpu: 250m
          memory: 50Mi
        maxAllowed:
          cpu: 500m
          memory: 500Mi
        controlledResources: ["cpu", "memory"]
```

Run the Following command

```
kubectl -n TEAM-NAME apply -f vpa.yaml
```


[[images/image (11).png]]

[[images/image (10).png]]

Describe VPA
[[images/image (15).png]]

4.b To test the load we run the following command

`kubectl -n TEAM-NAME run -i --tty load-generator --rm --image=busybox --restart=Never -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://php-apache; done"`


To check the resources of pods run
```
kubectl top pod
```
Here you will see that I have given the CPU request of 100m and it's suing 800m because it has not scaled horizontally it has resized its capacity

[[images/image (9).png]]

4.c cleanup 
To delete the VPA
Run the Following command

```
kubectl delete -f vpa.yaml
```

[[images/image (8).png]]

```
Workshop Ends Here But The Learning Will Go On  Will Be Back With Our New Workshop Soon :)
```