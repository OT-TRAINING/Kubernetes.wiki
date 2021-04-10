# Recreate Deployment

Make sure all the previous replica-set and services are deleted.

Start with deploying a Green service.

`./recreate.sh`

It will create ReplicaSet for Version 1 and its Service and Once all the Replicas of version 1 are ready it will show you the current ReplicaSet host and its version.

[[recreate-deployment/1.png]]


Test the ReplicaSet progress by hitting a URL loop

```
$ service=$(minikube service my-app-green --url)
$ while sleep 0.1; do curl "$service"; done
```
[[recreate-deployment/6.png]]

Via grafana, You should be able to see that data is being routed to v1 application.
Query for viewing the visuals in grafana 
```
sum(http_requests_total{app="my-app"}) by (version)
```

Now For switching from version1 to version2 to you have scale the Replicaset and for that you have to press 'y'

[[recreate-deployment/2.png]]

it will start to scale down the replicaset of v1 to 0 and then it will apply the replicaset for version 2 

[[recreate-deployment/3.png]]

Once done it will show you the current ReplicaSet host and its version.

[[recreate-deployment/4.png]]

In between switching the version 1 to version 2 you will observe a downtime in your terminal like below

[[recreate-deployment/7.png]]

And after some time you will see your version 2 is up and running

[[recreate-deployment/8.png]]

Now to your grafana dashboard and see the generated visuals

[[recreate-deployment/5.png]]
