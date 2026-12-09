# argcd-lab1

Kubernetes manifests for a small nginx app, kept in Git so Argo CD can sync them to a cluster.

## What is in the repo

Everything sits in the `elbadry/` folder, and every object is in the `elbadry` namespace:

- `configmap.yaml` - the `elbadry-config` ConfigMap, with `APP_NAME` and `ENVIRONMENT` keys
- `deployment.yaml` - the `elbadry-app` Deployment: one replica of `nginx:latest` on port 80, with the ConfigMap loaded as environment variables
- `service.yaml` - the `elbadry-service` ClusterIP Service, port 80 to port 80 on the pods

There is no namespace manifest here, so the `elbadry` namespace has to exist before these files are applied.

## Stack

Kubernetes YAML only: a ConfigMap, a Deployment and a Service. No app code, no Helm, no Kustomize. The commit that created the repo says the manifests are for Argo CD.

## Run it

```bash
kubectl create namespace elbadry
kubectl apply -f elbadry/
kubectl port-forward -n elbadry svc/elbadry-service 8080:80
```

Open http://localhost:8080 for the nginx welcome page. The Service is ClusterIP, which is why the port-forward is needed from outside the cluster.

In Argo CD, point an Application at this repo with path `elbadry` and destination namespace `elbadry`.

## What it shows

Plain Kubernetes objects under version control, a ConfigMap wired into a Deployment, and a Deployment exposed through a Service. That is the piece Argo CD watches in a GitOps setup.
