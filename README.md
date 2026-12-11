# Node.js To-Do App: DevOps Practice Project

A small Express to-do app used to practise containerisation, CI/CD, security scanning and Kubernetes deployment.

> Based on [node-todo-cicd](https://github.com/LondheShubham153/node-todo-cicd) by LondheShubham153 (TrainWithShubham).

## Pipeline

The DevSecOps pipeline in [`DevSecOps/Jenkinsfile`](DevSecOps/Jenkinsfile):

```mermaid
flowchart LR
  A[Checkout] --> B[SonarQube analysis] --> C[Quality gate] --> D[OWASP dependency check]
  D --> E[Docker build] --> F[Trivy image scan] --> G[Push to Docker Hub] --> H[Deploy with Docker Compose]
```

A simpler build, push and deploy pipeline is in [`Jenkinsfile`](Jenkinsfile).

## Tools

| Area | Tool |
|---|---|
| App | Node.js, Express, EJS |
| Tests | Mocha, Chai, Supertest |
| Containers | Docker, Docker Compose |
| CI/CD | Jenkins |
| Security | SonarQube, OWASP Dependency-Check, Trivy |
| Kubernetes | Manifests, Kustomize (dev and prd overlays), NGINX Ingress |
| IaC | Terraform (Docker provider) |

## Repository layout

| Path | Contents |
|---|---|
| `app.js`, `views/` | Application code |
| `DevSecOps/` | Security pipeline and setup guide |
| `k8s/` | Pod, ReplicaSet, Deployment and Service manifests |
| `kustomize/` | Base and environment overlays |
| `terraform/` | Runs the app container with Terraform |

## Run it

**Locally**

```bash
npm install
npm start
```

**With Docker**

```bash
docker build -t node-todo-app .
docker run -p 8000:8000 node-todo-app
```

Open http://localhost:8000/todo

**On Kubernetes**

```bash
kubectl create namespace node-app
kubectl apply -f k8s/deployment.yml -f k8s/service.yml
```

**With Kustomize**

```bash
kubectl create namespace dev
kubectl apply -k kustomize/overlays/dev
```
