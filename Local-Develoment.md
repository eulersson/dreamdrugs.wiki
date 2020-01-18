# Minikube

A local Kubernetes cluster is needed to develop the application, _minikube_ help us provision one.

[Install Minikube](https://kubernetes.io/docs/tasks/tools/install-minikube/)

# Secrets

For local development the deployment assumes the _redis-secret_ exists on the cluster:

```
kubectl create secret generic redis-secret --from-literal=redis-password=pass1234
```

# SSL

Since now many browsers like Google Chrome won't let you get user media on insecure contexts we will need a self-signed certificate on our cluster.

> getUserMedia() is a powerful feature which can only be used in secure contexts; in insecure contexts, navigator.mediaDevices is undefined, preventing access to getUserMedia(). A secure context is, in short, a page loaded using HTTPS or the file:/// URL scheme, or a page loaded from localhost. (from: https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)

Since we don't use `localhost` and we use the _minikube_'s IP address we need to provision a certificate to allow SSL encrypted traffic.

# Continuous Development

## Installing skaffold

*skaffold* is used to ease the development *Kubernetes* workflow. It watches for changes, and judges if those changes require a Docker rebuild of the image or simply some files can be copied from a local source to a destination container location (updating all the pods), and not only that, but updates to align with any other
infrastructure change involved (e.g. Kubernetes manifest files).

The problem however is that this project uses version 3 of _Helm_ to deploy the infrastructure, and the current latest _skaffold_ is still on version 2. There's an [issue page](https://github.com/GoogleContainerTools/skaffold/issues/2142) where a developer provided a fork that actually works pretty well so you need to compile it.

```
mkdir -p ~/Forks/skaffold
git clone git@github.com:ktarplee/skaffold.git ~/Forks/skaffold
cd ~/Forks/skaffold
make
```

Great! Now you have the _skaffold_ binary you want to use under `~/Forks/skaffold/out/skaffold`. You will have to execute this one when you do the local development.

## Running skaffold

Change to project root you cloned the repo into.

```
~/Forks/skaffold/out/skaffold
```

Figure out the address you need to visit by running `minikube ip` on another shell and
paste it to your browser using `https://`.
