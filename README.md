###Deploying a Node.js Application in Kubernetes

###1-create dirctory named k8s-Node-webserver and getin this dir
###mkdir k8s-Node-webserver & cd  k8s-Node-webserver

###2-git pull https://github.com/Nashat-Ahmed/projectspractise/tree/main/k8s-node-service

###3-Dockrize the application 
###docker build -t (image-name) .
###docker run  (image-name)

###3-pusing to your dockerhub account 
###docker login 
###docker push youraccusername/image-name

###4-create deploymentfile
###kubectl create deployment (deployment-name) (image-name)

###5-kubectl expose deployment (deployment-name) --port=80 --target-port=80

###test the application on browser localhost:80/






---

## Project overview

Hands-on Kubernetes, Docker and Ansible practice. The repository collects small, focused exercises, each one showing a core concept.

### The problem and the solution

**Problem:** Kubernetes and Ansible concepts (replicas, multi-container pods, rollout strategies, configuration management) are easy to read about and hard to remember without running them.

**Solution:** one small manifest or playbook per concept, plus a tiny Node.js web server that shows which pod answered a request.

### What is inside

| Path | Concept |
| --- | --- |
| `app.js`, `Dockerfile`, `package.json` | Minimal Express app (port 3000) packaged with Docker |
| `k8s-node-service/` | Express server that replies with its pod name (`index.mjs`), Dockerfile, and `recreate-strtegy/` (Deployment with `Recreate` strategy, 5 replicas, plus a NodePort Service) |
| `deployment.yml` | Nginx Deployment with 7 replicas |
| `apache-deployment.yml` | Apache (Bitnami) Deployment with 2 replicas |
| `webserver.yml` | Pod with labels (env, owner, country) running `nginx:1.21.4` |
| `hellopod.yml` | A single Nginx pod |
| `multi-pod/multicontainer.yaml` | Pod with two containers sharing an `emptyDir` volume |
| `inventory`, `play1.yml` | Ansible inventory and a playbook that installs Nginx on Debian or RedHat family hosts |

### Tech stack

Kubernetes, Docker, Ansible, Node.js, Express.

### Architecture (the Node.js service on Kubernetes)

```mermaid
flowchart LR
    U[User browser] -->|NodePort| S[Service - port 80]
    S --> P1[Pod 1 - Express, port 3000]
    S --> P2[Pod 2 - Express, port 3000]
    S --> P3[Pods up to 5 - Recreate strategy]
    D[Deployment recreate-deployment] -.manages.-> P1
    D -.manages.-> P2
    D -.manages.-> P3
```

### Installation

Prerequisites: Docker, Node.js (to run locally), `kubectl` and a cluster (for example Minikube), Ansible (for the playbook).

```bash
git clone https://github.com/Nashat-Ahmed/projectspractise.git
cd projectspractise
```

### Commands

Run the Node.js apps locally:

```bash
npm install
npm start                              # app.js on http://localhost:3000
cd k8s-node-service && npm install && npm start
```

Build and push the Node.js service image:

```bash
cd k8s-node-service
docker build -t <your-dockerhub-user>/k8s-webserver:1.2.0 .
docker login
docker push <your-dockerhub-user>/k8s-webserver:1.2.0
```

Kubernetes exercises:

```bash
kubectl apply -f deployment.yml                 # 7 Nginx replicas
kubectl apply -f apache-deployment.yml
kubectl apply -f webserver.yml
kubectl apply -f multi-pod/multicontainer.yaml
kubectl get pods -o wide
kubectl describe pod <pod-name>
kubectl logs <pod-name> -c nginx-container      # for the two-container pod
kubectl delete -f deployment.yml                # clean up

# Recreate strategy exercise
kubectl apply -f k8s-node-service/recreate-strtegy/
kubectl get deploy,svc
```

Ansible exercise:

```bash
ansible-inventory -i inventory --list
ansible -i inventory group1 -m ping
ansible-playbook -i inventory play1.yml
```

### Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `no matches for kind "deployment"` or "Service" errors | `kind` is case sensitive | Write `kind: Deployment` and `kind: Service` |
| `error converting YAML` or `mapping values are not allowed` | Indentation is wrong. YAML needs consistent spaces and never tabs | Align `strategy`, `template` and `selector` under `spec` and re-apply. Check with `kubectl apply --dry-run=client -f <file>` |
| Pod shows `ErrImagePull` or `ImagePullBackOff` | Image name or tag does not exist, for example a made-up tag | Use a real tag such as `nginx:1.21.4` or `nginx:latest`, then `kubectl describe pod <pod>` |
| Pods stay `Pending` | Not enough cluster resources (7 replicas is a lot for Minikube) | Lower `replicas`, or start Minikube with more CPU and memory |
| NodePort service not reachable | Minikube node IP is not exposed | `minikube service <service-name> --url` |
| `ansible ... UNREACHABLE` | SSH not set up for the host in `inventory` | Copy your SSH key (`ssh-copy-id`) and check `ansible_host` and `ansible_user` |
| `npm start` fails | Dependencies not installed | Run `npm install` first |

### Screenshots

> Add real screenshots here. Suggested: `kubectl get pods -o wide`, the browser showing the pod name, and the Ansible run output.
>
> **Placeholder:** `kubectl get pods` output
>
> **Placeholder:** browser showing `hello nashaat, i am pod ...`
