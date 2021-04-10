## Blue-Green Deployment

Make sure all the previous replica-set and services are deleted.

Start with deploying a Green service. 

`./deploy-green.sh`

[[images/deployment-strategies/blue-green/1.png]]

Test it by 

```
$ service=$(minikube service my-app-green --url)
$ while sleep 0.1; do curl "$service"; done
```

[[images/deployment-strategies/blue-green/2.png]]

Via grafana, You should be able to see that data is being routed to v1 application.


[[images/deployment-strategies/blue-green/3.png]]

now Deploy Blue Service

`./deploy-blue.sh`


[[images/deployment-strategies/blue-green/4.png]]

Test it by 

`curl $(minikube service my-app-blue --url)`


[[images/deployment-strategies/blue-green/5.png]]


Since now we know that blue or my-app-v2 is working as expected, we will point our `my-app-green` service to my-app-v2

`kubectl patch service my-app-green -p '{"spec":{"selector":{"version":"v2.0.0"}}}'`

[[images/deployment-strategies/blue-green/6.png]]
[[images/deployment-strategies/blue-green/7.png]]

Via grafana, You should be able to see that data is being routed to v2 application.


[[images/deployment-strategies/blue-green/8.png]]

Similarly if in case we found there is any issue with my-app-v2 we can easily roll back to v1

`kubectl patch service my-app-green -p '{"spec":{"selector":{"version":"v1.0.0"}}}'`
