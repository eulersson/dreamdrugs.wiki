# Minikube

A local Kubernetes cluster is needed to develop the application, _minikube_ help us provision one.

[Install Minikube](https://kubernetes.io/docs/tasks/tools/install-minikube/)

After installing it, spin off a local Kubernetes cluster:

```
minikube start
```

> After playing with the project feel free to destroy your entire cluster with `minikube delete`.

The Kubernetes CLI is also needed:

[Install kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/)

# Docker

You also will need Docker installed.

[Install Docker](https://docs.docker.com/install/)

# Skaffold

Used to ease the development *Kubernetes* workflow. It watches for changes, and judges if those changes require a Docker rebuild of the image or simply some files can be copied from a local source to a destination container location (updating all the pods), and not only that, but updates to align with any other
infrastructure change involved (e.g. Kubernetes manifest files).

[Install Skaffold](https://skaffold.dev/docs/install/)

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

First make sure your *kubectl* is pointing at the right Kubernetes context:

```
➜  dreamdrugs git:(master) kubectl config get-contexts
CURRENT   NAME                                      CLUSTER                                   AUTHINFO                                  NAMESPACE
          gke_dreamdrugs_us-central1-a_dreamdrugs   gke_dreamdrugs_us-central1-a_dreamdrugs   gke_dreamdrugs_us-central1-a_dreamdrugs
*         minikube                                  minikube                                  minikube
```

Make sure you don't run it to a production cluster! If it's not pointing to `minikube` you can run:

```
➜  dreamdrugs git:(master) kubectl config set-context minikube
Context "minikube" modified.
```

Then change directory to project root you cloned the repo into.

```
skaffold dev
```

Figure out the address you need to visit by running `minikube ip` on another shell and
paste it to your browser using `http://`.

# Docker Interaction

You can point your shell's Docker CLI to issue all the commands to Minikube's Docker daemon by running the following:

```
eval $(minikube docker-env)
```

Only on that shell you will be able to list all the containers, images, or run any other Docker command as you were inside the Minikube virtual machine.

If you want to undo this action you can run:

```
eval $(minikube docker-env --unset)
```