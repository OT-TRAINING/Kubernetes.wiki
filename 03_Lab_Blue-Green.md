## Blue-Green Deployment

Make sure all the previous replica-set and services are deleted.

1. Start with deploying a Green service. 
>Go inside code click on deployment strategies directory and under this folder you will find all deployment strategies directories clone them in your local system and take a pull from sandy branch.
link: https://github.com/OT-TRAINING/Kubernetes/tree/sandy/deployment-strategies

```
$ git clone https://github.com/OT-TRAINING/Kubernetes.git
$ cd Kubernetes/
$ cd deployment-strategies/
$ git checkout sandy
$ cd blue-green/
```


**Remember** to change team name from "team-y" to your team name

` sed -i 's/my-app-team-y/my-app-team-name/g' rs1.yaml rs2.yaml `

`sed -i 's/my-app-team-y/my-app-team-name/g' service-green.yaml service-blue.yaml `

`./deploy-green.sh`

[[images/deployment-strategies/blue-green/1.png]]

2. Testing

* Now see the pods are running or not

```
$ kubectl get pods
``` 


* if the pods are up and running then test the deployment is successful or not
> Hit the loop in the backend
```

$ kubectl create deployment nginx --image=nginx
$ kubectl exec -it nginx -- bash 
$ while sleep 0.1; do curl my-app-green ; done

```

[[images/deployment-strategies/blue-green/2.png]]

3. Via grafana, You should be able to see that data is being routed to v1 application.
* See the visuals in grafana as they will be start getting generated for version 1.


[http://grafana-lab.mygurukulam.org/login](http://grafana-lab.mygurukulam.org/login)

Username and password for grafana is 

> Username: admin   
> Password: admin@123


[[images/deployment-strategies/blue-green/3.png]]

4. now Deploy Blue Service

`./deploy-blue.sh`


[[images/deployment-strategies/blue-green/4.png]]

5. Test it by 

`$ kubectl exec -it nginx -- bash `

`$ curl my-app-blue `




[[images/deployment-strategies/blue-green/5.png]]


6. Since now we know that blue or my-app-v2 is working as expected, we will point our `my-app-green` service to my-app-v2

`kubectl patch service my-app-green -p '{"spec":{"selector":{"version":"v2.0.0"}}}'`

[[images/deployment-strategies/blue-green/6.png]]
[[images/deployment-strategies/blue-green/7.png]]

7. Via grafana, You should be able to see that data is being routed to v2 application.


[[images/deployment-strategies/blue-green/8.png]]

8. (optional) Similarly if in case we found there is any issue with my-app-v2 we can easily roll back to v1

`kubectl patch service my-app-green -p '{"spec":{"selector":{"version":"v1.0.0"}}}'`

` OR `

` ./rollback.sh `

9. To clean up trigger the following

`./tear_down.sh `

` OR `

`kubectl delete rs my-app-v1 my-app-v2 `

`kubectl delete svc my-app-blue my-app-green `
