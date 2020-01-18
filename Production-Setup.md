> The following instructions are just as reference to show how the project setup was done. It also serves to other developers that might want to deploy it to their own clusters. If you want to contribute to the project you probably don't need this, just develop locally and submit the merge request.

# Overview

This project is intended to run on a Google Cloud Kubernetes cluster: GKE (Google Kubernetes Engine). In this page you will find the instructions to setup it all up from scratch.

This setup costs around $10 a month. It uses the trick of going without Google's Load Balancer (which cuts down around $20 a month). The details about this can be found in this article:

* [Kubernetes: The Surprisingly Affordable Platform for Personal Projects](https://www.doxsey.net/blog/kubernetes--the-surprisingly-affordable-platform-for-personal-projects)

# Domain

First of all I would suggest buying a domain.

I would suggest one from [Namecheap](https://www.namecheap.com). _dreamdrugs.art_ costed me $4.88.

Later on we will mess with the DNS configuration to proxy our traffic through Cloudflare to avoid having to pay Google's Load Balancer.

# Google Cloud

First you need to sign up on [Google Cloud](https://cloud.google.com) and follow the registration steps.

After doing so it's time to setup the SDK that gives you `gcloud` the CLI to manage Google Cloud resources:

* [Quickstarts | Cloud SDK Documentation](https://cloud.google.com/sdk/docs/quickstarts)

Before proceeding ensure you have:

* A working Google Cloud account.
* A project created.
* Have `gcloud` (Google Cloud SDK) installed and set up with:
  - A default zone
  - A default project

# Google Kubernetes Engine

> Reference: [Kubernetes: The Surprisingly Affordable Platform for Personal Projects](https://www.doxsey.net/blog/kubernetes--the-surprisingly-affordable-platform-for-personal-projects)

This instructions merely follow the points describe on the article aforementioned. I suggest you to read in first. 

It all boils down to create the cluster with:

```
gcloud beta container --project "dreamdrugs" clusters create "dreamdrugs" \
  --zone "us-central1-a" \
  --no-enable-basic-auth \
  --release-channel "regular" \
  --machine-type "g1-small" \
  --image-type "COS" \
  --disk-type "pd-standard" \
  --disk-size "10" \
  --metadata disable-legacy-endpoints=true \
  --scopes "https://www.googleapis.com/auth/devstorage.read_only","https://www.googleapis.com/auth/logging.write","https://www.googleapis.com/auth/monitoring","https://www.googleapis.com/auth/servicecontrol","https://www.googleapis.com/auth/service.management.readonly","https://www.googleapis.com/auth/trace.append" \
  --preemptible \
  --num-nodes "3" \
  --no-enable-cloud-logging \
  --no-enable-cloud-monitoring \
  --enable-ip-alias \
  --network "projects/dreamdrugs/global/networks/default" \
  --subnetwork "projects/dreamdrugs/regions/us-central1/subnetworks/default" \
  --default-max-pods-per-node "110" \
  --addons HorizontalPodAutoscaling \
  --enable-autoupgrade \
  --enable-autorepair
```

I got this command by doing the manual cluster creation as described in the article, near the end on the browser google was suggesting me the equivalent API command to the action I was doing through their Web Console.

# Cloudflare

First of all you will need to get a Cloudflare Token

## kubernetes-cloudflare-sync

Build and push Caleb Doxey's image as he describes in his [GitHub repository](https://github.com/calebdoxsey/kubernetes-cloudflare-sync):

```
git clone git@github.com:calebdoxsey/kubernetes-cloudflare-sync.git /tmp/kubernetes-cloudflare-sync
cd /tmp/kubernetes-cloudflare-sync

PROJECT_ID=$(gcloud config get-value project)
docker build -t gcr.io/"$PROJECT_ID"/kubernetes-cloudflare-sync:latest .
docker push gcr.io/"$PROJECT_ID"/kubernetes-cloudflare-sync:latest
```

Now that the image is available in the cluster run the infrastructure required to run the app the image represents:

```
kubectl create secret generic cloudflare --from-literal=email=$YOUR_GOOGLE_EMAIL --from-literal=api-key= YOUR_CLOUDFLARE_GLOBAL_API_KEY

kubectl create clusterrolebinding cluster-admin-binding --clusterrole cluster-admin --user $YOUR_GOOGLE_EMAIL

kubectl apply -f 

apiVersion: v1
kind: ServiceAccount
metadata:
  name: kubernetes-cloudflare-sync
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: kubernetes-cloudflare-sync
rules:
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: kubernetes-cloudflare-sync-viewer
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: kubernetes-cloudflare-sync
subjects:
- kind: ServiceAccount
  name: kubernetes-cloudflare-sync
  namespace: default
```

## HTTP(s) firewall rule

Since we will be hitting directly our cluster nodes (through Cloudflare) where an NGINX service will be routing the requests. In order to let the traffic in we need to set a rule to the firewall to allow in the HTTPS traffic into the nodes of our cluster: 

```
gcloud compute --project=dreamdrugs firewall-rules create http \
  --direction=INGRESS \
  --priority=1000 \
  --network=default \
  --action=ALLOW \
  --rules=tcp:80,tcp:443,tcp:8080 \
  --source-ranges=0.0.0.0/0
```

# Secrets

# Deployment