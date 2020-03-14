# Minikube

A local Kubernetes cluster is needed to develop the application, _minikube_ help us provision one.

[Install Minikube](https://kubernetes.io/docs/tasks/tools/install-minikube/)

The Kubernetes CLI is also needed:

[Install kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/)

# Docker

You also will need Docker installed.

[Install Docker](https://docs.docker.com/install/)

# Secrets

For local development the deployment assumes the _redis-secret_ exists on the cluster:

```
kubectl create secret generic redis-secret --from-literal=redis-password=pass1234
```

# Browsers and Insecure Origins

Since now many browsers like Google Chrome won't let you get user media on insecure contexts (those without SSL encryption) we will need to tell Chrome to add an exception to the domain name that points to our minikube.

> getUserMedia() is a powerful feature which can only be used in secure contexts; in insecure contexts, navigator.mediaDevices is undefined, preventing access to getUserMedia(). A secure context is, in short, a page loaded using HTTPS or the file:/// URL scheme, or a page loaded from localhost. (from: https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)

First off prepare the domain name you would like to use for development and point it to the minikube's IP. In my case I will use `dreamdrugs.local`

```
sudo -- sh -c "echo \"$(minikube ip) dreamdrugs.local\"  >> /etc/hosts"
```

And in your browser allow an exception to treat `dreamdrugs.local` as not insecure. This varies depending on the browser you use.

## Google Chrome

You can either start Google Chrome with `--unsafely-treat-insecure-origin-as-secure="dreamdrugs.local"`.

Or you can whitelist it by opening `chrome://flags` and searching for `unsafely-treat-insecure-origin-as-secure` (or just copy and paste this into Chrome `chrome://flags/#unsafely-treat-insecure-origin-as-secure`) and then *Enable* it and limit it to `https://dreamdrugs.local` by pasting it into the text box (you don't want to allow ALL insecure origins!).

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
cd /path/to/dreamdrugs
~/Forks/skaffold/out/skaffold dev
```

Figure out the address you need to visit by running `minikube ip` on another shell and
paste it to your browser using `https://`.
