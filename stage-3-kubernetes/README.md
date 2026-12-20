# Stage 3 - Kubernetes (minikube)

This stage runs the CarePoint Clinic Management application on a single-node Kubernetes cluster (minikube). The application and the MySQL database run as separate Deployments, and the database data is kept on a PersistentVolumeClaim.

## Environment

| Item | Value |
|---|---|
| Host | Ubuntu 26.04.1 LTS, Intel Core i7-8850H, 2 CPUs, 7.7 GiB RAM |
| Cluster | minikube v1.39.0 (docker driver), Kubernetes v1.37.0, 3072 MiB memory |
| Tools | kubectl v1.37.2, Docker 29.1.3 |
| Application image | `clinic-app:v1` (python:3.12-slim + gunicorn), built from the `Dockerfile` in the project root |
| Database image | `mysql:8.0` |

## Folder content

```
stage-3-kubernetes/
├── README.md
├── manifests/
│   ├── mysql.yaml              PVC + MySQL Deployment + MySQL Service
│   ├── deployment.yaml         CarePoint application Deployment (2 replicas)
│   ├── service.yaml            CarePoint Service (NodePort, port 8000)
│   └── secret.example.yaml     Example of the two Secrets (placeholders only)
├── measurements/
│   └── measurements-stage-3.md
└── screenshots/
```

## Architecture

- **carepoint-mysql** Deployment (1 replica, strategy `Recreate`) with a 1Gi PersistentVolumeClaim `carepoint-mysql-data`, exposed inside the cluster by the Service `carepoint-mysql` on port 3306.
- **carepoint** Deployment (2 replicas) running `clinic-app:v1`, exposed by the Service `carepoint-service` of type NodePort (port 8000).
- Two Secrets: `carepoint-mysql` (database credentials) and `carepoint-env` (application settings: `SECRET_KEY`, `DATABASE_URL`, `SESSION_COOKIE_SECURE`).

## Secrets

The real secrets are **not** stored in Git. The files `.env.mysql` and `.env.k8s` are listed in `.gitignore`. `secret.example.yaml` shows the structure with placeholder values.

The password inside `DATABASE_URL` must be the same as `MYSQL_PASSWORD`.

## How to deploy

1. Start the cluster:
   ```bash
   minikube start --driver=docker --cpus=2 --memory=4096
   ```
2. Build the image and load it into minikube (the cluster does not pull it from a registry):
   ```bash
   docker build -t clinic-app:v1 .
   minikube image load clinic-app:v1
   ```
3. Create the Secrets (from the local `.env` files, in the `manifests` folder):
   ```bash
   kubectl create secret generic carepoint-mysql --from-env-file=.env.mysql
   kubectl create secret generic carepoint-env --from-env-file=.env.k8s
   ```
4. Deploy the database and wait until it is ready:
   ```bash
   kubectl apply -f mysql.yaml
   kubectl rollout status deployment/carepoint-mysql --timeout=300s
   ```
5. Deploy the application:
   ```bash
   kubectl apply -f deployment.yaml
   kubectl apply -f service.yaml
   kubectl wait --for=condition=ready pod -l app=carepoint --timeout=120s
   ```
6. Create the database tables and the first administrator:
   ```bash
   kubectl exec deploy/carepoint -- flask --app run.py db upgrade
   kubectl exec deploy/carepoint -- env ADMIN_EMAIL='<admin-email>' ADMIN_PASSWORD='<admin-password>' python seed_admin.py
   ```
7. Get the address of the application:
   ```bash
   minikube service carepoint-service --url
   ```
   Open the printed address and go to `/auth/login`.

## Useful commands

```bash
kubectl get pods                                      # state of the pods
kubectl get pvc                                       # database volume
kubectl scale deployment carepoint --replicas=4       # run four copies
kubectl delete pod <POD_NAME>                         # a new pod is created automatically
kubectl set image deployment/carepoint carepoint=clinic-app:v2   # release a new version
kubectl rollout status deployment/carepoint
```

## Results summary

Full details, methods and evidence are in `measurements/measurements-stage-3.md`.

| Measure | Result |
|---|---|
| Time to start the service | 3.80 s average (3 runs) |
| Disk space (images in the node) | Platform 228 MB, application 298 MB |
| Memory when idle | 529 MiB (application pods 163 MiB + MySQL 366 MiB) |
| Application stopped | Restarts automatically, 17.49 s average |
| Four copies of the application | 1 command, 1.23 s, about +142 MiB |
| Release of a new version | 13.51 s average (3 runs) |

## Notes

- The Deployment `strategy: Recreate` is used for MySQL because the volume can be mounted by only one pod at a time (`ReadWriteOnce`).
- The measurements were taken on a 2-CPU host, so the numbers are specific to that machine.
