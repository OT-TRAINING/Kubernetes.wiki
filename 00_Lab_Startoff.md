## Prerequisite

### 1. kubectl client should be installed

* Install and Set Up kubectl on Linux
> https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#install-using-native-package-management

* Install and Set Up kubectl on macOS
> https://kubernetes.io/docs/tasks/tools/install-kubectl-macos/

* Install and Set Up kubectl on Windows
> https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/

### 2. Configuring k8s cluster inside your machine steps
* kubeconfig file

> Copy the below kubeconfig file inside your local machine inside the path `home/USER_NAME/.kube/testconfig` and save it. 

* To use the cluster you have to export the kubeconfig and set the config to current-current

```
$ export KUBECONFIG=~/.kube/testconfig
$ kubectl config current-context
```

### 3. Creating Namespace for every team
> As we are divided into you all into teams so every team should create their own respective namespace for doing a lab on deployment strategies.
* Command for creating the namespace 
```
$ kubectl create ns team-a
         OR
$ kubectl create ns team-b
``` 
* Make it default namespace so that you don't have to mention namespace while getting your pods and deployments etc.

```
$ kubectl config set-context --current --namespace=team-a
```

### 4. Install jq

```
sudo apt install jq
```