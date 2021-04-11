# Recreate Deployment

Make sure all the previous replica-set and services are deleted.

1. Start with deploying ReplicaSet for version 1 and its service.
 >Go inside code click on deployment strategies directory and under this folder you will find all deployment strategies directories clone them in your local system.
link: https://github.com/OT-TRAINING/Kubernetes

`./recreate.sh`

2. It will create ReplicaSet for Version 1 and its Service and Once all the Replicas of version 1 are ready it will show you the current ReplicaSet host and its version.

[[recreate-deployment/1.png]]


3. Test the ReplicaSet progress by hitting a URL loop

```
$ service=$(minikube service my-app-green --url)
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