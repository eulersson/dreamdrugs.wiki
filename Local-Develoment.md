# Minikube

A local Kubernetes cluster is needed to develop the application, _minikube_ help us provision one.

[Install Minikube](https://kubernetes.io/docs/tasks/tools/install-minikube/)

# Secrets

For local development the deployment assumes the _redis-secret_ exists on the cluster:

```
kubectl create secret generic redis-secret --from-literal=redis-password=pass1234
```

# Continuous Development

*Skaffold* is used to ease the development *Kubernetes* workflow. It watches for changes, and judges if those changes require a Docker rebuild of the image or simply some files can be copied from a local source to a destination container location (updating all the pods), and not only that, but updates to align with any other
infrastructure change involved (e.g. Kubernetes manifest files).

Change to project root and run the following.

```
minikube start
skaffold dev
```

Figure out the address you need to visit by running `minikube ip` on another shell and
paste it to your browser using `http://`.
