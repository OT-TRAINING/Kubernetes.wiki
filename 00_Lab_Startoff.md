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
```
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUJkakNDQVIyZ0F3SUJBZ0lCQURBS0JnZ3Foa2pPUFFRREFqQWpNU0V3SHdZRFZRUUREQmhyTTNNdGMyVnkKZG1WeUxXTmhRREUyTVRZMU1EYzNORFl3SGhjTk1qRXdNekl6TVRNMU5UUTJXaGNOTXpFd016SXhNVE0xTlRRMgpXakFqTVNFd0h3WURWUVFEREJock0zTXRjMlZ5ZG1WeUxXTmhRREUyTVRZMU1EYzNORFl3V1RBVEJnY3Foa2pPClBRSUJCZ2dxaGtqT1BRTUJCd05DQUFUTlJ6d3RFN2xJN0VaenF6dUdianE3c3BSTUpYbWErNXdkMVNSdGlhaW4KSm5scnc2Um9ROFdpTEpTa2FFdEpORWswdlVQZVJvU01UeUJPMEdsMTJld0FvMEl3UURBT0JnTlZIUThCQWY4RQpCQU1DQXFRd0R3WURWUjBUQVFIL0JBVXdBd0VCL3pBZEJnTlZIUTRFRmdRVW56ZG5iSzlJQVhBd09vWXUrSDV6ClVKd3p2dmt3Q2dZSUtvWkl6ajBFQXdJRFJ3QXdSQUlnUGppdXNDb1RrRFhpVWNqQ1FQODh3YTFQd2FsMVdZUmoKWDcvVjlRWWZrS3dDSUdlL2ZrNU9Kd21GVVRHSS9JYUZUMTYzcmRGNnQzUU5sTDJRTkp6RG95Y0QKLS0tLS1FTkQgQ0VSVElGSUNBVEUtLS0tLQo=
    server: https://212.2.243.37:6443
  name: vault-k8s
contexts:
- context:
    cluster: vault-k8s
    user: vault-k8s
  name: vault-k8s
current-context: vault-k8s
kind: Config
preferences: {}
users:
- name: vault-k8s
  user:
    client-certificate-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUJrRENDQVRlZ0F3SUJBZ0lJZWRVZFdMQ0lEa1V3Q2dZSUtvWkl6ajBFQXdJd0l6RWhNQjhHQTFVRUF3d1kKYXpOekxXTnNhV1Z1ZEMxallVQXhOakUyTlRBM056UTJNQjRYRFRJeE1ETXlNekV6TlRVME5sb1hEVEl5TURNeQpNekV6TlRVME5sb3dNREVYTUJVR0ExVUVDaE1PYzNsemRHVnRPbTFoYzNSbGNuTXhGVEFUQmdOVkJBTVRESE41CmMzUmxiVHBoWkcxcGJqQlpNQk1HQnlxR1NNNDlBZ0VHQ0NxR1NNNDlBd0VIQTBJQUJPeFV1N1ExQ091c2hsdm8KMUhENEo4MzBiN2lDdVhxVkJUeUhxWmlVZHV3THl0dUVzTm14cjBxQTJ2c29iUUlmUUNhb2ZjQnRXSjRFRnVjRgp5Q3N0MWhLalNEQkdNQTRHQTFVZER3RUIvd1FFQXdJRm9EQVRCZ05WSFNVRUREQUtCZ2dyQmdFRkJRY0RBakFmCkJnTlZIU01FR0RBV2dCUWtNMmphMlNsQmhoRW0wengvYW0wVzF0SXczREFLQmdncWhrak9QUVFEQWdOSEFEQkUKQWlCczJlNkM0aXplRndaUG5zQlhhc0gvbk56dGF3RTNjOS9CMWo3LytnN1pZUUlnTzU0cFhmb3ZLWlRXNXNHNAo0dFNRZEltdEUraFRZSE81N1VydlNLSjdGVUE9Ci0tLS0tRU5EIENFUlRJRklDQVRFLS0tLS0KLS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUJlRENDQVIyZ0F3SUJBZ0lCQURBS0JnZ3Foa2pPUFFRREFqQWpNU0V3SHdZRFZRUUREQmhyTTNNdFkyeHAKWlc1MExXTmhRREUyTVRZMU1EYzNORFl3SGhjTk1qRXdNekl6TVRNMU5UUTJXaGNOTXpFd016SXhNVE0xTlRRMgpXakFqTVNFd0h3WURWUVFEREJock0zTXRZMnhwWlc1MExXTmhRREUyTVRZMU1EYzNORFl3V1RBVEJnY3Foa2pPClBRSUJCZ2dxaGtqT1BRTUJCd05DQUFTZWg2cEtiM215cHBna1labk1Nb3ZLbHlyelJWY09LaWpTRldDYk1GVG0KRFB6Nm42dldOVTNrMHNVZFErQThvODJoeEhzVXhZUnFGbzJ5UTZianQvVFlvMEl3UURBT0JnTlZIUThCQWY4RQpCQU1DQXFRd0R3WURWUjBUQVFIL0JBVXdBd0VCL3pBZEJnTlZIUTRFRmdRVUpETm8ydGtwUVlZUkp0TThmMnB0CkZ0YlNNTnd3Q2dZSUtvWkl6ajBFQXdJRFNRQXdSZ0loQU9jZ3NxTEd1V1BUYVVOQXFZeE9NaCtiSUE2WC96WUcKbExkei96NzIrWXhEQWlFQW5mdkgxMDU1Y2VWVFBOR0xHWmxyK2hMOFZUSXZSdlh0cEloWHJJc25OYlE9Ci0tLS0tRU5EIENFUlRJRklDQVRFLS0tLS0K
    client-key-data: LS0tLS1CRUdJTiBFQyBQUklWQVRFIEtFWS0tLS0tCk1IY0NBUUVFSU1tN2w3SEhzeGRoTlphR0FLWFRWZ08xQUNFZEg2KytNS09EMURrK2lCRGpvQW9HQ0NxR1NNNDkKQXdFSG9VUURRZ0FFN0ZTN3REVUk2NnlHVytqVWNQZ256ZlJ2dUlLNWVwVUZQSWVwbUpSMjdBdksyNFN3MmJHdgpTb0RhK3lodEFoOUFKcWg5d0cxWW5nUVc1d1hJS3kzV0VnPT0KLS0tLS1FTkQgRUMgUFJJVkFURSBLRVktLS0tLQo=

```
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