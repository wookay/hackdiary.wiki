### minikube
- virtualbox https://www.virtualbox.org/wiki/Downloads
```
$ curl -Lo minikube https://storage.googleapis.com/minikube/releases/v0.17.1/minikube-darwin-amd64 && chmod +x minikube && sudo mv minikube /usr/local/bin/

$ minikube start
# minikube stop
```

### kubectl

### pachctl
```
$ pachctl deploy local
$ pachctl create-repo images
```