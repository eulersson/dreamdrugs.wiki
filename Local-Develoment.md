# Minikube

A local Kubernetes cluster is needed to develop the application, _minikube_ help us provision one.

* [Install Minikube](https://kubernetes.io/docs/tasks/tools/install-minikube/)

## VirtualBox

Minikube can use various drivers to initialize a K8 (short for Kubernetes) cluster. There's various options like `hyperkit`, `docker`, `virtualbox`, `vmware`... It always used to be `virtualbox` by default (I believe), recently they changed it to auto-detection which uses docker, and that doesn't work yet in our case, because we need to access the cluster IP directly instead of routing through services, the reason for that is explained in [this article](https://www.doxsey.net/blog/kubernetes--the-surprisingly-affordable-platform-for-personal-projects) where we have NGINX running on a POD bound to the host network directly to save the money a `LoadBalancer` would cost on the cloud service providers. More on that on [[ Link text | Production-Setup#overview ]].

## Initialize a K8 cluster on the VM with Minikube

After installing it, spin off a local Kubernetes cluster:

```
$ minikube start --driver virtualbox
```

And write down your virtual machine's IP:

```
$ minikube ip
```

> After playing with the project feel free to destroy your entire cluster with `minikube delete`.

The Kubernetes CLI is also needed:

* [Install kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/)

Here's a handy reference to keep open in a tab:

* [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

# Docker

You also will need Docker installed.

* [Install Docker](https://docs.docker.com/install/)

# Skaffold

Used to ease the development *Kubernetes* workflow. It watches for changes, and judges if those changes require a Docker rebuild of the image or simply some files can be copied from a local source to a destination container location (updating all the pods), and not only that, but updates to align with any other
infrastructure change involved (e.g. Kubernetes manifest files).

* [Install Skaffold](https://skaffold.dev/docs/install/)

# Browsers and Insecure Origins

Since now many browsers like Google Chrome won't let you get user media on insecure contexts (those without SSL encryption) we will need to tell Chrome to add an exception to the domain name that points to our minikube.

> getUserMedia() is a powerful feature which can only be used in secure contexts; in insecure contexts, navigator.mediaDevices is undefined, preventing access to getUserMedia(). A secure context is, in short, a page loaded using HTTPS or the file:/// URL scheme, or a page loaded from localhost. (from: https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)

## Google Chrome

You can either start Google Chrome with `--unsafely-treat-insecure-origin-as-secure="http://YOUR_MINIKUBE_IP_ADDRESS"`.

Or you can whitelist it by opening `chrome://flags` and searching for `unsafely-treat-insecure-origin-as-secure` (or just copy and paste this into Chrome `chrome://flags/#unsafely-treat-insecure-origin-as-secure`) and then *Enable* it and limit it to `http://YOUR_MINIKUBE_IP_ADDRESS` by pasting it into the text box (you don't want to allow ALL insecure origins).

Or if you prefer, have that option to `https://local.dreamdrugs.art` and every time you stop and start minikube have its IP in `/etc/hosts`.

# Continuous Development

First make sure your *minikube* machine is running with `minikube start` and ensure *kubectl* is pointing at the right Kubernetes context (which is minikube's):

```
$ kubectl config get-contexts
CURRENT   NAME                                      CLUSTER                                   AUTHINFO                                  NAMESPACE
          gke_dreamdrugs_us-central1-a_dreamdrugs   gke_dreamdrugs_us-central1-a_dreamdrugs   gke_dreamdrugs_us-central1-a_dreamdrugs
*         minikube                                  minikube                                  minikube
```

Make sure you don't run it to a production cluster! If it's not pointing to `minikube` you can run:

```
$ kubectl config set-context minikube
Context "minikube" modified.
```

Then change directory to project root you cloned the repo into.

```
$ skaffold dev
```

Figure out the address you need to visit by running `minikube ip` on another shell and
paste it to your browser using `http://`.

# Debugging

Some insight on how to do remote debugging using a Kubernetes system.

## Python

Tools:

* [python-remote-pdb](https://github.com/ionelmc/python-remote-pdb)
* [pdb++](https://github.com/pdbpp/pdbpp)

First set a breakpoint with `import remote_pdb` and `remote_pdb.set_trace()`, when that line hits on the Kubernetes pod's container, it will wait, then you can attach to it and walk through.

Check the logs to see what port it connects to:

```
[skaffold-helm-dreamdrugs-backend-xxx backend] RemotePdb session open at 127.0.0.1:34769, waiting for connection ...
```

To interactively walk through the lines of the application follow these steps:

```
# Find what's the pod running the backend.
[you@your-machine]$ POD_NAME=$(kubectl get pods --selector=app=skaffold-helm-dreamdrugs-backend -o jsonpath='{.items[*].metadata.name}')

[you@your-machine]$ echo $POD_NAME
skaffold-helm-dreamdrugs-backend-xxx

# Run an interactive bash (if it has it, otheriwse use `sh`) shell into that container.
[you@your-machine]$ kubectl exec $POD_NAME -t -i bash

# You can now attach to the debugger!
# Note: The Up and Down arrows work! Thanks to the described steps on python-remote-pdb's README.
[root@ skaffold-helm-dreamdrugs-backend-xxx]$ rlwrap socat - tcp:127.0.0.1:34769
[16] > /dreamdrugs/backend/app.py(55)dream()
-> data = request.get_json()
(Pdb++) l
 50         """
 51         import remote_pdb
 52         remote_pdb.set_trace()
 53
 54         # Data from POST request as JSON.
 55  ->     data = request.get_json()
 56
 57         # Get the model instance and image path.
 58         model = MODELS[data.pop('model')]()
 59         input_base64_image = data.pop('image')
```

## NodeJS

For the frontend server side debugging, we could use a setup similar to the one described in the following article. I still have to figure it out!

* [Debugging remote Node.js application running in a Docker container](https://codefresh.io/docker-tutorial/debug_node_in_docker/)

# Docker Interaction

If you ever have to manipulate the builds of the Docker images for whatever reason, you can point your shell's Docker CLI to issue all the commands to Minikube's Docker daemon instead of your host machine's by running the following:

```
$ eval $(minikube docker-env)
```

Only on that shell you will be able to list all the containers, images, or run any other Docker command as you were inside the Minikube virtual machine.

If you want to undo this action you can run:

```
$ eval $(minikube docker-env --unset)
```