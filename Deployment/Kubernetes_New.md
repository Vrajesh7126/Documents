# Kubernetes Reference Guide

> My beginner-friendly Kubernetes notes, ordered as a **learning roadmap** from fundamentals to advanced topics.
>
> **Running example used everywhere:** a Spring Boot microservices app with `order-service`, `payment-service` and a `mysql` database.

## How to Use This Guide

- **First time:** read Parts 1 → 8 in order. Each part builds on the previous one.
- **Every section follows the same pattern:** simple explanation → example → **Remember** box.
- **Quick revision before an interview:** read only the **Remember** boxes and [Section 26](#26-quick-revision-and-interview-questions).

## Table of Contents

**Part 1 — Fundamentals**
1. [What is Kubernetes](#1-what-is-kubernetes)
2. [Image vs Container vs Pod vs Deployment](#2-image-vs-container-vs-pod-vs-deployment)
3. [Kubernetes Architecture](#3-kubernetes-architecture)
4. [How Kubernetes Works: Desired State and the Full Flow](#4-how-kubernetes-works-desired-state-and-the-full-flow)
5. [YAML Manifest Basics](#5-yaml-manifest-basics)
6. [Labels, Selectors and Annotations](#6-labels-selectors-and-annotations)

**Part 2 — Pods and Images**

7. [Pods](#7-pods)
8. [Container Images and Registries](#8-container-images-and-registries)

**Part 3 — Workloads**

9. [ReplicaSet and Deployment](#9-replicaset-and-deployment)
10. [DaemonSet, Job and CronJob](#10-daemonset-job-and-cronjob)
11. [Health Checks (Probes)](#11-health-checks-probes)
12. [Resource Requests, Limits and Autoscaling](#12-resource-requests-limits-and-autoscaling)
13. [Scheduling: Choosing the Right Node](#13-scheduling-choosing-the-right-node)

**Part 4 — Networking**

14. [Services](#14-services)
15. [Ingress](#15-ingress)

**Part 5 — Configuration**

16. [ConfigMap and Secret](#16-configmap-and-secret)

**Part 6 — Storage and Stateful Apps**

17. [Volumes and Persistent Storage](#17-volumes-and-persistent-storage)
18. [StatefulSet and Headless Service](#18-statefulset-and-headless-service)
19. [Operators, CRDs and Custom Resources](#19-operators-crds-and-custom-resources)

**Part 7 — Organizing, Packaging and Securing**

20. [Namespaces and Contexts](#20-namespaces-and-contexts)
21. [Helm](#21-helm)
22. [Security Basics: RBAC and NetworkPolicy](#22-security-basics-rbac-and-networkpolicy)

**Part 8 — Putting It Together, Troubleshooting and Revision**

23. [Putting It All Together: Deploying order-service](#23-putting-it-all-together-deploying-order-service)
24. [Troubleshooting Common Problems](#24-troubleshooting-common-problems)
25. [kubectl Command Cheat Sheet](#25-kubectl-command-cheat-sheet)
26. [Quick Revision and Interview Questions](#26-quick-revision-and-interview-questions)

---

# Part 1 — Fundamentals

## 1. What is Kubernetes

Kubernetes (short form **K8s** — "K" + 8 letters + "s") is a **container orchestration platform**.

In simple words: you tell Kubernetes **what you want** (for example, "always run 3 copies of order-service"), and Kubernetes **keeps making it true** — it starts, restarts, moves and scales containers for you.

### Why do we need it?

Running **1 container** manually is easy (`docker run ...`).

Running **many copies of many services on many machines** is hard:

- Which machine has free CPU and memory?
- What if a container crashes at 3 AM?
- What if a whole machine dies?
- How do services find each other when their IP addresses keep changing?
- How do I release a new version without downtime?

Kubernetes solves all of these automatically.

### Desired state — the core idea

- **Desired state** = what you asked for, written in a YAML file. Example: `replicas: 3`.
- **Actual state** = what is really running right now.
- Kubernetes runs a never-ending loop: **compare → fix the difference**. This is called the **reconciliation loop**.

```text
You:  "I want 3 order-service Pods"   (desired state)
K8s:  "I can see only 2 running"      (actual state)
K8s:  "Starting 1 more Pod"           (fix the difference)
```

Describing *what* you want (instead of writing step-by-step commands for *how* to do it) is called **declarative configuration**.

### Benefits of Kubernetes

| Benefit | What it means | Example |
|---|---|---|
| **Self-healing** | Crashed containers are restarted. Pods from a dead node are recreated on healthy nodes. | order-service crashes → it is restarted automatically. |
| **High availability** | Run several copies across several nodes so the app stays up when one fails. | 3 replicas on 3 nodes; 1 node dies, 2 Pods still serve traffic. |
| **Scalability** | Increase or decrease the number of copies, manually or automatically based on load. | Sale day: scale from 3 to 10 Pods. |
| **Service discovery and load balancing** | Services give a stable name and spread traffic across Pods. | `http://payment-service` always works, even when Pod IPs change. |
| **Zero-downtime deployments** | Rolling updates replace Pods gradually. Easy rollback. | Deploy v1.1; if it's broken, roll back to v1.0. |
| **Disaster recovery** | Cluster state is stored in etcd, and your YAML files are usually kept in Git, so a cluster can be rebuilt. | Restore an etcd backup, or re-apply all YAML files to a new cluster. |
| **Portability** | Same YAML works on AWS (EKS), Azure (AKS), Google Cloud (GKE) or your own servers. | Move from AKS to EKS with few changes. |

> **Remember**
> - Kubernetes = container orchestration platform.
> - You declare the **desired state**; Kubernetes keeps working to make the **actual state** match it.
> - Key benefits: self-healing, high availability, scaling, load balancing, rolling updates, disaster recovery, portability.

---

## 2. Image vs Container vs Pod vs Deployment

| Term | Simple meaning | Analogy |
|---|---|---|
| **Image** | A read-only package: app code + libraries + runtime + start command. | A recipe |
| **Container** | A running instance of an image. | A dish cooked from the recipe |
| **Pod** | Smallest unit Kubernetes runs. Wraps one (or more) containers and gives them an IP address. | A lunch box holding the dish |
| **Deployment** | Keeps the desired number of identical Pods running and handles updates and rollbacks. | A kitchen manager who makes sure 3 lunch boxes are always ready |

Example:

```bash
kubectl create deployment nginx --image=nginx
```

```text
Image      = nginx              (downloaded from Docker Hub)
Container  = the running nginx process
Pod        = hosts that container and gives it an IP
Deployment = makes sure the desired number of nginx Pods (default: 1) is always running
```

> **Remember**
> - Kubernetes never runs a container on its own — it always runs containers **inside Pods**.
> - You normally don't create Pods directly. You create a **Deployment** (or another controller), and it creates Pods for you.

---

## 3. Kubernetes Architecture

A **cluster** is a group of machines (**nodes**) managed by Kubernetes. It has two parts:

- **Control plane** — the "brain". Makes decisions and stores the cluster state.
- **Worker nodes** — the "muscle". Actually run your application Pods.

```text
  kubectl / CI-CD pipeline
            |
            v
  +----------------------- CONTROL PLANE -----------------------+
  |                                                             |
  |   API Server  <----->  etcd (cluster database)              |
  |       ^                                                     |
  |       |  (all components talk ONLY through API Server)      |
  |       |                                                     |
  |   Scheduler    Controller Manager    Cloud Controller Mgr   |
  +-------|-----------------------------------------------------+
          |
   -------+-----------------------------------------
   |                       |                       |
   v                       v                       v
+-- Worker Node 1 --+  +-- Worker Node 2 --+  +-- Worker Node 3 --+
| kubelet           |  | kubelet           |  | kubelet           |
| kube-proxy        |  | kube-proxy        |  | kube-proxy        |
| container runtime |  | container runtime |  | container runtime |
| [Pod] [Pod]       |  | [Pod] [Pod]       |  | [Pod]             |
+-------------------+  +-------------------+  +-------------------+
```

### 3.1 Node

- A machine in the cluster — a **virtual machine (VM)** or a **physical server**.
- One node can run many Pods.
- Two roles:
  - **Control plane node** — runs the control plane components. (Older name: *master node*. Kubernetes now officially says "control plane".)
  - **Worker node** — runs your application Pods.
- **Local clusters** (minikube, kind, Docker Desktop): usually **one node does both jobs**.
- **Production:** control plane and workers are separated, and the control plane usually runs **3 copies** for high availability.
- **Managed cloud clusters (EKS, AKS, GKE):** the cloud provider runs the control plane for you. You only see and pay for the worker nodes.

### 3.2 Control plane components

**API Server (`kube-apiserver`)**
- The **front door and communication hub** of the cluster.
- Every request — from `kubectl`, CI/CD tools, and from other Kubernetes components — goes through it.
- For each request it checks: **Who are you?** (authentication) → **Are you allowed?** (authorization) → **Is the YAML valid?** (validation).
- It is the **only** component that reads from and writes to **etcd**.

**etcd**
- A **key-value database** that stores the whole cluster state: every Deployment, Pod, Service, ConfigMap, Secret, etc.
- The "source of truth" of the cluster. **Backing up etcd = backing up the cluster.**
- Production clusters usually run 3 or 5 etcd members (an odd number, so they can always agree by majority vote).

**Scheduler (`kube-scheduler`)**
- Watches for new Pods that **don't have a node yet**.
- Chooses the best node in two steps:
  1. **Filter** — remove nodes that can't run the Pod (not enough CPU/memory, taints, node selector rules, etc.).
  2. **Score** — rank the remaining nodes and pick the best one.
- It only **decides**. It saves the decision through the API Server — it does **not** start the container.

**Controller Manager (`kube-controller-manager`)**
- Runs many small **controllers**. Each controller watches one type of resource and fixes any difference between desired and actual state.
- Examples:
  - **Deployment controller** — creates and updates ReplicaSets for a Deployment.
  - **ReplicaSet controller** — makes sure the right number of Pods exists. If a Pod disappears, it creates a replacement through the API Server.
  - **Node controller** — notices when a node stops responding.
  - **Job controller** — runs Pods for a Job until the work completes.
  - **EndpointSlice controller** — keeps the list of Pod IPs behind each Service up to date.

**Cloud Controller Manager** (only in cloud clusters)
- Talks to the cloud provider (AWS, Azure, GCP).
- Example: when you create a Service with `type: LoadBalancer`, it asks the cloud to create a real load balancer. (Some clusters use an add-on for this instead, such as the AWS Load Balancer Controller.)

### 3.3 Node components (run on every node)

**kubelet**
- An **agent** on **every node**.
- Watches the API Server for Pods assigned to its node, then asks the container runtime to start their containers.
- **Supervises containers:** if a container crashes, kubelet restarts it (according to the Pod's `restartPolicy`).
- Runs **health checks (probes)** and reports Pod and node status back to the API Server.
- In clusters built with `kubeadm`, kubelet also runs on control plane nodes and starts the control plane components (API Server, etcd, Scheduler, Controller Manager) as special **static Pods** in the `kube-system` namespace.

**Container runtime**
- The software that **pulls images and creates, starts and stops containers**.
- Common runtimes: **containerd** and **CRI-O**.
- Kubernetes talks to it through a standard interface called **CRI** (Container Runtime Interface).
- ⚠️ **Outdated info alert:** Kubernetes **removed built-in Docker Engine support ("dockershim") in v1.24**. Images built with `docker build` still work everywhere, because they follow the standard **OCI image format**.

**kube-proxy**
- Runs on every node.
- Sets up **network rules** on the node (using iptables, IPVS or nftables) so that traffic sent to a **Service** reaches one of that Service's Pods.
- It usually doesn't handle each request itself — it programs the node's networking, and the Linux kernel forwards the traffic.
- Some network plugins (for example Cilium) can replace kube-proxy completely.

### 3.4 Cluster add-ons

**CNI plugin (the "virtual network")**
- Gives **every Pod its own IP address** and lets Pods on different nodes talk to each other directly.
- Examples: Calico, Cilium, Flannel, AWS VPC CNI, Azure CNI.

**CoreDNS**
- The cluster's internal **DNS server**.
- Lets Pods call Services by name, like `http://payment-service`, instead of by IP.

**kubectl**
- The **command-line tool** you use to talk to the cluster. It sends your requests to the API Server.

### Summary table

| Component | Runs on | One-line job |
|---|---|---|
| API Server | Control plane | Front door; validates requests; only one that talks to etcd |
| etcd | Control plane | Database storing all cluster state |
| Scheduler | Control plane | Picks a node for each new Pod |
| Controller Manager | Control plane | Runs controllers that fix desired vs actual state |
| Cloud Controller Manager | Control plane (cloud only) | Creates cloud resources like load balancers |
| kubelet | Every node | Starts and watches containers; reports status |
| Container runtime | Every node | Pulls images; runs containers (containerd, CRI-O) |
| kube-proxy | Every node | Network rules so Service traffic reaches Pods |
| CNI plugin | Every node | Gives Pods IPs and connects them |
| CoreDNS | Runs as Pods | DNS names for Services |

> **Remember**
> - Control plane = API Server + etcd + Scheduler + Controller Manager (+ Cloud Controller Manager).
> - Worker node = kubelet + container runtime + kube-proxy.
> - All components communicate **only through the API Server**; only the API Server touches etcd.
> - Scheduler **decides** where a Pod runs; kubelet **actually runs** it.
> - Docker Engine is no longer a Kubernetes runtime (since v1.24), but Docker-built images still work.

---

## 4. How Kubernetes Works: Desired State and the Full Flow

### 4.1 What happens when you create a Deployment

```bash
kubectl create deployment nginx-demo --image=nginx --replicas=2
```

1. **kubectl** sends the Deployment to the **API Server**.
2. **API Server** checks the request (authentication, authorization, validation) and saves it in **etcd**.
3. **Deployment controller** notices the new Deployment and creates a **ReplicaSet**.
4. **ReplicaSet controller** notices it needs 2 Pods but 0 exist, so it creates 2 Pod objects (with no node assigned yet).
5. **Scheduler** notices the unassigned Pods, picks a node for each, and saves the choice through the API Server.
6. **kubelet** on each chosen node notices a Pod assigned to it and asks the **container runtime** to start it.
7. **Container runtime** pulls the `nginx` image (if not already on the node) and starts the container.
8. **kubelet** reports the Pod status (`Running`) to the API Server, which saves it in etcd. Now `kubectl get pods` shows the Pods.

> Components never call each other directly. They all **watch the API Server** and react to changes.

### 4.2 Self-healing in action

| What happens | Who notices | What Kubernetes does |
|---|---|---|
| Container inside a Pod crashes | kubelet | Restarts the container in the same Pod (the `RESTARTS` count goes up). |
| Pod is deleted | ReplicaSet controller | Creates a new Pod to get back to the desired count. |
| Whole node dies | Node controller + ReplicaSet controller | After a timeout (about 5 minutes by default), Pods on that node are replaced with new Pods on healthy nodes. |

### 4.3 Spec vs Status

- `spec` = **desired state** (written by you).
- `status` = **actual state** (written by Kubernetes — kubelet and controllers report it to the API Server, which stores it in etcd).
- Controllers keep comparing `spec` with `status` and take action whenever they don't match.

```bash
kubectl get deployment nginx-demo -o yaml   # shows both spec and status
```

> **Remember**
> - Flow: kubectl → API Server → etcd → controllers → Scheduler → kubelet → container runtime.
> - `spec` = desired, `status` = actual. Controllers keep them in sync.

---

## 5. YAML Manifest Basics

A **manifest** is a YAML file describing a Kubernetes object. Almost every manifest has these top-level fields:

| Field | Meaning |
|---|---|
| `apiVersion` | Which Kubernetes API (group/version) this object belongs to. |
| `kind` | Type of object: `Pod`, `Deployment`, `Service`, `ConfigMap`, ... |
| `metadata` | Identity of the object: `name`, `namespace`, `labels`, `annotations`. |
| `spec` | **Desired state** — what you want. API Server stores it in etcd. |
| `status` | **Actual state** — filled in by Kubernetes. You never write this. |

> ConfigMap and Secret are exceptions: they use `data` / `stringData` instead of `spec`.

### Common `apiVersion` values

| Kind | apiVersion |
|---|---|
| Pod, Service, ConfigMap, Secret, Namespace, PersistentVolume, PersistentVolumeClaim, ServiceAccount | `v1` |
| Deployment, ReplicaSet, StatefulSet, DaemonSet | `apps/v1` |
| Job, CronJob | `batch/v1` |
| Ingress, NetworkPolicy | `networking.k8s.io/v1` |
| StorageClass | `storage.k8s.io/v1` |
| HorizontalPodAutoscaler | `autoscaling/v2` |
| Role, RoleBinding, ClusterRole, ClusterRoleBinding | `rbac.authorization.k8s.io/v1` |

> Not sure? Run `kubectl api-resources` or `kubectl explain deployment`.

### Example: Deployment + Service

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx            # Label on the Deployment itself (for organizing/searching)
spec:
  replicas: 3             # Desired number of Pods
  selector:
    matchLabels:
      app: nginx          # "This Deployment manages Pods with label app=nginx"
  template:               # Blueprint for every Pod this Deployment creates
    metadata:
      labels:
        app: nginx        # Label given to every Pod (MUST match the selector above)
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80   # Port the app listens on inside the container
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service     # Also becomes the DNS name of the Service
spec:
  selector:
    app: nginx            # "Send traffic to Pods with label app=nginx"
  ports:
    - protocol: TCP
      port: 8080          # Port clients use to reach the Service
      targetPort: 80      # Port on the Pod/container (= containerPort)
```

- `---` separates multiple objects in one file.
- `template` contains the `metadata` and `spec` of the **Pod**.
- A Service is needed because Pods are temporary — when a Pod is recreated, its IP changes. The Service gives one stable name and IP.

**How a request flows:**
1. A client calls `nginx-service:8080`.
2. The Service receives traffic on port `8080`.
3. It finds all Pods with label `app: nginx` (3 Pods, each listening on port `80`).
4. Traffic is forwarded to `targetPort: 80` on one of the **healthy** matching Pods.

### Working with manifests

```bash
kubectl apply -f deployment.yaml       # Create or update (declarative — preferred)
kubectl apply -f k8s/                  # Apply every file in a folder
kubectl get -f deployment.yaml         # Show objects defined in the file
kubectl delete -f deployment.yaml      # Delete objects defined in the file
kubectl diff -f deployment.yaml        # Preview what would change

# Generate starter YAML instead of writing it from scratch:
kubectl create deployment order-service --image=vrajesh/order-service:1.0 \
  --dry-run=client -o yaml > deployment.yaml
```

> **Remember**
> - Every object: `apiVersion`, `kind`, `metadata`, `spec` (you write) + `status` (K8s writes).
> - Deployment is `apps/v1`, Service is `v1`, Ingress is `networking.k8s.io/v1`.
> - Prefer `kubectl apply -f` (declarative) over one-off `create` commands.

---

## 6. Labels, Selectors and Annotations

### Labels
- **Key-value tags** attached to objects. Example: `app: order-service`, `env: prod`, `tier: backend`.
- Used to **group and find** objects.

### Selectors
- A **query** that finds objects by label.
- This is how Kubernetes objects are **connected to each other**:

```text
Deployment  --(selector: app=order-service)-->  Pods with label app=order-service
Service     --(selector: app=order-service)-->  Pods with label app=order-service
```

- Deployment's `spec.selector.matchLabels` **must match** `spec.template.metadata.labels`. The selector can't be changed after the Deployment is created.
- ⚠️ Most common beginner mistake: the Service selector doesn't match the Pod labels → the Service has **no endpoints** and requests fail.

```bash
kubectl get pods --show-labels
kubectl get pods -l app=order-service            # filter by label
kubectl get pods -l 'env in (dev,test)'          # set-based selector
kubectl label pod order-pod-abc env=dev          # add a label
```

### Annotations
- Also key-value pairs, but **not used for selecting** objects.
- Store extra information for **people or tools**.

```yaml
metadata:
  name: order-service
  labels:
    app: order-service                 # used for selecting
  annotations:
    team: "orders-team@company.com"    # info for people
    kubernetes.io/change-cause: "Upgrade to v1.1"   # shown in rollout history
```

### Ports — how they connect

| Field | Where | Meaning |
|---|---|---|
| `containerPort` | Pod / Deployment | Port the app listens on inside the container (mostly documentation). |
| `targetPort` | Service | Pod port the Service forwards traffic to (should equal the app's port). |
| `port` | Service | Port the Service itself listens on. |
| `nodePort` | Service (NodePort/LoadBalancer) | Port opened on every node (30000–32767). |

```text
Client -> Service port (80) -> targetPort (8080) -> app in container listening on 8080
```

> **Remember**
> - Labels = tags for grouping; selectors = queries that connect Deployments/Services to Pods.
> - Annotations = extra info, never used for selection.
> - Service `targetPort` must equal the port the app listens on.

---

# Part 2 — Pods and Images

## 7. Pods

### 7.1 What is a Pod?

- The **smallest deployable unit** in Kubernetes.
- A wrapper around **one or more containers**.
- Containers in the same Pod:
  - **share the network** — same IP address, can talk to each other using `localhost`;
  - **can share storage** — but only if you define a volume and mount it in each container;
  - are always **scheduled together on the same node** and live/die together.
- Each Pod gets its **own unique IP address** inside the cluster.
- Pods are **temporary (ephemeral)**: when a Pod is replaced, the new Pod gets a new name and a new IP. That's why we use **Services** to reach Pods.

### 7.2 Why Pods? (The port conflict problem)

If you run 3 order-service containers directly on the same machine, all listening on port 8080, they would conflict — only one process can use port 8080 on one IP.

Kubernetes solves this by giving **each Pod its own IP**:

| Pod | Pod IP | App port |
|---|---|---|
| order-pod-1 | 10.0.0.5 | 8080 |
| order-pod-2 | 10.0.0.6 | 8080 |
| order-pod-3 | 10.0.0.7 | 8080 |

### 7.3 Simple Pod example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: order-pod
  labels:
    app: order-service
spec:
  containers:
    - name: order-service
      image: vrajesh/order-service:1.0
      ports:
        - containerPort: 8080
```

> In real projects you rarely create Pods directly. A bare Pod is **not recreated** if it is deleted or its node dies. Use a Deployment instead.

### 7.4 Multi-container Pods

Usually **one app container per Pod** is enough. Sometimes an app needs a **helper container** in the same Pod.

**Shared network:** if a Pod has IP `10.0.0.5` and two containers listening on `8080` and `9090`:
- From outside the Pod: `10.0.0.5:8080` and `10.0.0.5:9090`.
- From inside the Pod: container A can call `localhost:9090`, and container B can call `localhost:8080`.
- Two containers in the same Pod **cannot** use the same port.

**Shared storage (via a volume):** the app writes logs to a file; a helper container reads the same file.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: order-with-log-agent
spec:
  containers:
    - name: order-service              # main app
      image: vrajesh/order-service:1.0
      volumeMounts:
        - name: logs
          mountPath: /app/logs         # app writes /app/logs/app.log
    - name: log-agent                  # helper (sidecar)
      image: busybox:1.36
      command: ["sh", "-c", "tail -F /logs/app.log"]
      volumeMounts:
        - name: logs
          mountPath: /logs             # sees the same files
  volumes:
    - name: logs
      emptyDir: {}                     # temporary shared folder, deleted with the Pod
```

### 7.5 Sidecar and init containers

| Type | When it runs | Typical use |
|---|---|---|
| **Init container** | Runs **before** the app containers start, **one by one**, and must finish successfully. | Wait for the database, run setup scripts, download config. |
| **Sidecar container** | Runs **alongside** the app container for the whole Pod life. | Log shipping, proxies (service mesh like Istio/Linkerd), config reloaders. |

**Init container example :**
- Runs **before** the app containers start.
- Suppose your `order-service` depends on `payment-service`.
- Before starting `order-service`, you want to ensure `payment-service` is reachable.

```yaml
spec:
  initContainers:
    - name: check-payment
      image: busybox
      command: ["sh", "-c", "until nslookup payment-service; do sleep 2; done"]

  containers:
    - name: order-service
      image: vrajesh/order-service:1.0
```

**Native sidecar (Kubernetes 1.29+):** an init container with `restartPolicy: Always` keeps running alongside the app, starts **before** it and stops **after** it.

```yaml
spec:
  initContainers:
    - name: log-shipper
      image: fluent/fluent-bit:3.0
      restartPolicy: Always      # makes this a sidecar
  containers:
    - name: order-service
      image: vrajesh/order-service:1.0
```

### 7.6 Pause container

- When Kubernetes creates a Pod, the container runtime first starts a tiny hidden **pause container**.
- Its only job is to **hold the Pod's network namespace** (the Pod's IP and ports).
- All other containers in the Pod join that network namespace. This is how they share the same IP and `localhost`.
- If an app container restarts, the Pod keeps its IP because the pause container is still holding it.

### 7.7 Pod lifecycle

**Pod phases:**

| Phase | Meaning |
|---|---|
| `Pending` | Accepted, but not running yet (waiting for a node, pulling image, etc.). |
| `Running` | Assigned to a node and at least one container is running. |
| `Succeeded` | All containers finished successfully and won't restart (typical for Jobs). |
| `Failed` | All containers stopped and at least one failed. |
| `Unknown` | Kubernetes can't get the Pod's status (usually the node is unreachable). |

> `CrashLoopBackOff`, `ImagePullBackOff`, `OOMKilled` are **not phases** — they are container states/reasons you see in the `STATUS` column. See [Section 24](#24-troubleshooting-common-problems).

**`restartPolicy`** (applies to all containers in the Pod):
- `Always` (default) — always restart. Used by Deployments.
- `OnFailure` — restart only if the container exits with an error. Used by Jobs.
- `Never` — never restart.

**Graceful shutdown:** when a Pod is deleted, Kubernetes sends **SIGTERM** to its containers, waits for `terminationGracePeriodSeconds` (default **30 s**), then sends **SIGKILL**. Spring Boot can finish in-flight requests with `server.shutdown=graceful`.

> **Remember**
> - Pod = smallest deployable unit; one or more containers with a **shared IP** (talk via `localhost`).
> - Containers share files only through **volumes** you mount.
> - Pods are temporary: new Pod = new IP → use Services.
> - Init containers run before the app; sidecars run alongside it.
> - Pause container holds the Pod's network.

---

## 8. Container Images and Registries

### 8.1 From code to running Pod

1. **Build** the Docker image:
   ```bash
   docker build -t vrajesh/order-service:1.0 .
   ```
2. **Log in and push** it to a registry:
   ```bash
   docker login
   docker push vrajesh/order-service:1.0
   ```
3. **Reference** the image in your Deployment:
   ```yaml
   image: vrajesh/order-service:1.0                                          # Docker Hub
   image: 123456789012.dkr.ecr.ap-south-1.amazonaws.com/order-service:1.0    # AWS ECR
   ```
4. **Apply** the Deployment:
   ```bash
   kubectl apply -f deployment.yaml
   ```
5. **Scheduler** picks a worker node for each Pod.
6. **Container runtime** on that node pulls the image from the registry (if needed, based on `imagePullPolicy`).
7. **Container starts** — the Spring Boot application boots inside the container.

### 8.2 Container registry

A **registry** is a place that **stores container images**. Examples:
- Docker Hub
- Amazon ECR (Elastic Container Registry)
- Azure Container Registry (ACR)
- Google Artifact Registry
- GitHub Container Registry (GHCR)

### 8.3 Private registry credentials

If the image is in a **private** repository, Kubernetes needs login details. Store them in a Secret of type `docker-registry`:

```bash
kubectl create secret docker-registry my-dockerhub-secret \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=<your-username> \
  --docker-password=<your-password-or-access-token> \
  --namespace=<same-namespace-as-your-pods>
```

- The Secret must be in the **same namespace** as the Pods that use it.
- For Docker Hub, prefer an **access token** instead of your real password.

Reference it in the Deployment:

```yaml
spec:
  template:
    spec:
      imagePullSecrets:                 # Credentials for private registries
        - name: my-dockerhub-secret
      containers:
        - name: order-service
          image: vrajesh/order-service:1.0
          imagePullPolicy: IfNotPresent # Controls when the image is pulled
```

> On EKS/AKS/GKE, nodes usually get permission to pull from the cloud's own registry (ECR/ACR/Artifact Registry) through cloud IAM, so no `imagePullSecrets` is needed there.

### 8.4 `imagePullPolicy`

| Policy | Behavior |
|---|---|
| `Always` | Checks the registry every time a container starts and pulls if the image changed. |
| `IfNotPresent` | Pulls only if the image is not already on the node. |
| `Never` | Never pulls; the image must already exist on the node. |

**Default if you don't set it:**
- Tag is `:latest` or no tag at all → `Always`.
- Any other tag (e.g. `:1.0`) → `IfNotPresent`.

> Best practice: use **specific version tags** like `:1.0.3` (not `:latest`), so you always know exactly what is running and rollbacks work reliably.

### 8.5 `ErrImagePull` and `ImagePullBackOff`

If Kubernetes can't pull the image:
1. First you see **`ErrImagePull`** (the pull failed).
2. Then **`ImagePullBackOff`** — Kubernetes is **waiting before retrying**, with longer waits each time (up to 5 minutes).

```text
NAME                READY   STATUS             RESTARTS   AGE
order-service-pod   0/1     ImagePullBackOff   0          2m
```

**Common reasons:**
- Wrong image name (typo).
- Tag doesn't exist (`1.0` pushed, but YAML says `1.1`).
- Private registry and missing/wrong `imagePullSecrets`.
- Registry unreachable (network/firewall), or Docker Hub rate limit.

**How to find the real cause:**

```bash
kubectl describe pod order-service-pod   # read the "Events" section at the bottom
```

> **Remember**
> - Flow: build → push → reference in YAML → apply → schedule → pull → run.
> - Private registry → `docker-registry` Secret + `imagePullSecrets` (same namespace).
> - Default pull policy: `:latest` → `Always`; other tags → `IfNotPresent`.
> - `ImagePullBackOff` = pull failed, waiting to retry → check `kubectl describe pod` Events.

---

# Part 3 — Workloads

## 9. ReplicaSet and Deployment

### 9.1 ReplicaSet
- Makes sure a **fixed number of identical Pods** is always running.
- If a Pod dies, it creates a new one. If there are too many, it deletes extras.
- You almost never create a ReplicaSet yourself — a **Deployment** creates and manages it.

### 9.2 Deployment
- The most common way to run **stateless** applications (like Spring Boot REST APIs).
- An abstraction on top of Pods: you work with the Deployment; it manages ReplicaSets, which manage Pods.
- Pods are **interchangeable** — any Pod can handle any request because no Pod keeps unique data.
- Adds features on top of ReplicaSet: **rolling updates, rollbacks, scaling, pause/resume**.

```text
Deployment  (order-service)
   └── ReplicaSet  (order-service-7d9f8c6b5)       ← one per version of the Pod template
         ├── Pod   (order-service-7d9f8c6b5-abcde)
         ├── Pod   (order-service-7d9f8c6b5-fghij)
         └── Pod   (order-service-7d9f8c6b5-klmno)
```

### 9.3 Deployment example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  labels:
    app: order-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: order-service
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # at most 1 extra Pod during an update
      maxUnavailable: 0    # never go below 3 ready Pods during an update
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
        - name: order-service
          image: vrajesh/order-service:1.0
          ports:
            - containerPort: 8080
```

### 9.4 Rolling update and rollback

When you change the Pod template (for example, the image version), the Deployment:
1. Creates a **new ReplicaSet** for the new version.
2. Gradually **adds new Pods** and **removes old Pods** (controlled by `maxSurge` and `maxUnavailable`; both default to 25%).
3. Keeps the **old ReplicaSet** (scaled to 0) so you can roll back.

```bash
# Update the image (or edit the YAML and kubectl apply)
kubectl set image deployment/order-service order-service=vrajesh/order-service:1.1

kubectl rollout status  deployment/order-service    # watch progress
kubectl rollout history deployment/order-service    # list revisions
kubectl rollout undo    deployment/order-service    # go back to previous version
kubectl rollout undo    deployment/order-service --to-revision=2
kubectl rollout restart deployment/order-service    # restart all Pods (e.g. to reload config)

kubectl scale deployment/order-service --replicas=5 # manual scaling
```

**Strategies:**

| Strategy | How it works | Use when |
|---|---|---|
| `RollingUpdate` (default) | Replace Pods gradually; no downtime. | Most apps. |
| `Recreate` | Delete **all** old Pods first, then create new ones; short downtime. | Old and new versions must never run at the same time. |

> Blue-green and canary deployments are not built-in strategies; they are done with multiple Deployments/Services, an Ingress/Gateway, or tools like Argo Rollouts.

### 9.5 Why not use a Deployment for databases?

- All Pods of a Deployment are identical and get **random names** (`order-service-7d9f8c6b5-abcde`).
- If you attach a volume claim (PVC) to a Deployment, **all replicas share the same claim** — fine for some cases, but not for databases where each instance needs its **own** storage and a **stable identity**.
- For databases, Kafka, etc., use a **StatefulSet** (see [Section 18](#18-statefulset-and-headless-service)).

> **Remember**
> - Deployment → ReplicaSet → Pods.
> - Deployment = stateless apps, rolling updates, rollbacks, scaling.
> - `kubectl rollout status / history / undo / restart`.
> - Use specific image tags so rollback is meaningful.

---

## 10. DaemonSet, Job and CronJob

| Workload | What it does | Example use |
|---|---|---|
| **Deployment** | Keeps N identical stateless Pods running. | Spring Boot APIs |
| **StatefulSet** | Pods with stable names and their own storage. | MySQL, Kafka, MongoDB |
| **DaemonSet** | Runs **one Pod on every node** (or on selected nodes). | Log collectors, monitoring agents, kube-proxy |
| **Job** | Runs Pods **until a task completes successfully**, then stops. | DB migration, one-time data import |
| **CronJob** | Creates a Job **on a schedule**. | Nightly report, daily cleanup |

### DaemonSet example — a log collector on every node

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: log-agent
spec:
  selector:
    matchLabels:
      app: log-agent
  template:
    metadata:
      labels:
        app: log-agent
    spec:
      containers:
        - name: fluent-bit
          image: fluent/fluent-bit:3.0
```

When a new node joins the cluster, a `log-agent` Pod is automatically started on it.

### Job example — run a database migration once

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: order-db-migration
spec:
  backoffLimit: 3              # retry up to 3 times on failure
  template:
    spec:
      restartPolicy: Never     # Jobs must use Never or OnFailure
      containers:
        - name: migrate
          image: vrajesh/order-db-migration:1.0
```

### CronJob example — nightly report at 2:00 AM

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-order-report
spec:
  schedule: "0 2 * * *"        # minute hour day-of-month month day-of-week
  timeZone: "Asia/Kolkata"     # optional; default is the controller's time zone (usually UTC)
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: report
              image: vrajesh/order-report:1.0
```

> **Remember**
> - DaemonSet = one Pod per node.
> - Job = run to completion. CronJob = Job on a schedule (cron syntax).
> - Jobs use `restartPolicy: Never` or `OnFailure` (never `Always`).

---

## 11. Health Checks (Probes)

"Running" doesn't always mean "working". A Spring Boot app may be running but stuck, or still starting up. **Probes** let kubelet check the app's health.

| Probe | Question it answers | If it fails... |
|---|---|---|
| **Startup probe** | "Has the app finished starting?" | Other probes wait. After too many failures, the container is restarted. |
| **Liveness probe** | "Is the app still alive (not stuck)?" | kubelet **restarts the container**. |
| **Readiness probe** | "Is the app ready to receive traffic?" | Pod is **removed from the Service** (no traffic), but **not restarted**. |

**Probe types:** `httpGet` (call an HTTP endpoint), `tcpSocket` (check a port is open), `exec` (run a command), `grpc`.

### Example for Spring Boot (Actuator)

Spring Boot Actuator automatically provides `/actuator/health/liveness` and `/actuator/health/readiness` when it detects it is running on Kubernetes.

```yaml
containers:
  - name: order-service
    image: vrajesh/order-service:1.0
    ports:
      - containerPort: 8080
    startupProbe:                    # give a slow app up to 30 x 5 = 150 s to start
      httpGet:
        path: /actuator/health/liveness
        port: 8080
      periodSeconds: 5
      failureThreshold: 30
    livenessProbe:
      httpGet:
        path: /actuator/health/liveness
        port: 8080
      periodSeconds: 10
      failureThreshold: 3            # restart after 3 failures in a row
    readinessProbe:
      httpGet:
        path: /actuator/health/readiness
        port: 8080
      periodSeconds: 5
      failureThreshold: 3
```

**Tips:**
- Liveness should check **only the app itself**, not the database. Otherwise a DB outage restarts all your Pods for nothing.
- Readiness is what makes **zero-downtime rolling updates** work: new Pods only get traffic after they are ready.

> **Remember**
> - Liveness fails → **restart**. Readiness fails → **no traffic** (no restart). Startup → protects slow-starting apps.
> - `READY 0/1` in `kubectl get pods` usually means the readiness probe is failing.

---

## 12. Resource Requests, Limits and Autoscaling

### 12.1 Requests and limits

| Setting | Meaning | Used by |
|---|---|---|
| **requests** | Minimum resources **reserved** for the container. | **Scheduler** — only places the Pod on a node with this much free capacity. |
| **limits** | Maximum resources the container is **allowed** to use. | kubelet / Linux kernel at runtime. |

```yaml
containers:
  - name: order-service
    image: vrajesh/order-service:1.0
    resources:
      requests:
        cpu: "250m"        # 250 millicores = 0.25 CPU
        memory: "512Mi"
      limits:
        cpu: "1"           # 1 full CPU core
        memory: "1Gi"
```

**What happens when a container goes over its limit?**
- **CPU** over limit → the container is **slowed down (throttled)**, not killed.
- **Memory** over limit → the container is **killed** with **`OOMKilled`** (exit code 137) and restarted.

**Units:** CPU `1` = 1 core, `500m` = half a core. Memory `Mi`/`Gi` = mebibytes/gibibytes (`512Mi`, `2Gi`).

> For Java apps, set JVM memory relative to the container limit, e.g. `-XX:MaxRAMPercentage=75.0`, so the JVM doesn't exceed the memory limit.

**QoS classes** (decide which Pods get evicted first when a node runs out of memory):
- `Guaranteed` — requests = limits for every container (evicted last).
- `Burstable` — some requests/limits set.
- `BestEffort` — nothing set (evicted first).

### 12.2 Horizontal Pod Autoscaler (HPA)

HPA **automatically changes the number of Pods** based on metrics like CPU usage.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70   # keep average CPU around 70% of the *request*
```

Quick command version:

```bash
kubectl autoscale deployment order-service --cpu-percent=70 --min=2 --max=10
kubectl get hpa
```

**Requirements:** the **metrics-server** add-on must be installed, and the containers must have **CPU requests** set (utilization is calculated against the request).

### 12.3 Other autoscalers (good to know)

| Autoscaler | Scales |
|---|---|
| **HPA** | Number of Pods (horizontal). |
| **VPA** (Vertical Pod Autoscaler, add-on) | CPU/memory requests of Pods (vertical). |
| **Cluster Autoscaler / Karpenter** | Number of **nodes** — adds nodes when Pods can't be scheduled. |
| **KEDA** (add-on) | Pods based on events, e.g. Kafka lag or queue length. |

> **Remember**
> - Requests = reserved (used for scheduling). Limits = maximum.
> - CPU over limit → throttled. Memory over limit → `OOMKilled`.
> - HPA needs metrics-server + CPU requests.

---

## 13. Scheduling: Choosing the Right Node

Normally the Scheduler picks a node automatically. You can guide it:

| Feature | Simple meaning |
|---|---|
| **nodeSelector** | "Run only on nodes with this label." |
| **Node affinity** | Like nodeSelector but more flexible (required vs preferred rules). |
| **Pod anti-affinity** | "Don't put my Pods on the same node as each other" — spreads replicas for high availability. |
| **Taints** (on nodes) | "Keep Pods away from this node unless they tolerate it." |
| **Tolerations** (on Pods) | "This Pod is allowed on nodes with that taint." |

### nodeSelector example — run only on SSD nodes

```bash
kubectl label node worker-2 disktype=ssd
```

```yaml
spec:
  nodeSelector:
    disktype: ssd
```

### Taint and toleration example — dedicated GPU nodes

```bash
kubectl taint nodes gpu-node-1 dedicated=gpu:NoSchedule
```

Only Pods with this toleration can be scheduled on `gpu-node-1`:

```yaml
spec:
  tolerations:
    - key: "dedicated"
      operator: "Equal"
      value: "gpu"
      effect: "NoSchedule"
```

> A toleration only **allows** a Pod on a tainted node; it doesn't **force** it there. Combine with nodeSelector/affinity to force it.

### Pod anti-affinity example — spread order-service replicas across nodes

```yaml
spec:
  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            topologyKey: kubernetes.io/hostname
            labelSelector:
              matchLabels:
                app: order-service
```

> **Remember**
> - nodeSelector/affinity = **attract** Pods to nodes. Taints = **repel** Pods from nodes. Tolerations = exception to a taint.
> - Control plane nodes usually have a taint, so app Pods don't run there.

---

# Part 4 — Networking

## 14. Services

### 14.1 Why Services?

- Pods are temporary; their IPs change when they're recreated.
- There are usually **several** Pods for one app — who should get each request?

A **Service** gives a group of Pods:
- a **stable name** (DNS) and a **stable virtual IP** (ClusterIP),
- **load balancing** across all **ready** Pods that match its selector.

### 14.2 How a Service works

```text
order-service Pod
      |  http://payment-service/payment
      v
CoreDNS: "payment-service" -> 10.96.0.10 (ClusterIP)
      |
      v
kube-proxy rules on the node pick one Pod
      |
      v
+-----------+-----------+-----------+
| payment   | payment   | payment   |
| Pod 1     | Pod 2     | Pod 3     |
| 10.1.0.5  | 10.1.0.6  | 10.1.0.7  |
+-----------+-----------+-----------+
```

1. The Service **selector** (`app: payment-service`) finds matching Pods.
2. Kubernetes keeps the list of their IPs in **EndpointSlices** (only **ready** Pods are included).
3. **kube-proxy** programs each node so traffic to the Service IP goes to one of those Pod IPs.

**Service DNS names:**

```text
payment-service                                  # from the same namespace
payment-service.payments                          # from another namespace (service.namespace)
payment-service.payments.svc.cluster.local        # full name (FQDN)
```

### 14.3 The 4 Service types

| Type | Access | Typical use |
|---|---|---|
| **ClusterIP** (default) | Only **inside** the cluster. | Service-to-service calls (order → payment). |
| **NodePort** | From outside via `<NodeIP>:<NodePort>`. | Testing, on-premises setups. |
| **LoadBalancer** | From outside via a **cloud load balancer**. | Exposing an app (or Ingress controller) on AWS/Azure/GCP. |
| **ExternalName** | DNS alias to an **external** hostname. | Calling an outside service by a cluster-local name. |

Each type builds on the previous one: a **LoadBalancer** Service also gets a NodePort and a ClusterIP.

### 14.4 ClusterIP — internal communication

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payment-service
spec:
  type: ClusterIP              # default, can be omitted
  selector:
    app: payment-service
  ports:
    - port: 80                 # Service port
      targetPort: 8080         # payment container port
```

Kubernetes gives it, for example, ClusterIP `10.96.0.10` and DNS name `payment-service`.

Order Service calls:

```text
http://payment-service/payment       (port 80 is the default for http)
http://payment-service:80/payment    (same thing)
```

Kubernetes forwards the request to one of the 3 Payment Pods on port 8080.

### 14.5 NodePort — external access through node IPs

NodePort **opens the same port on every node**. Anyone who can reach a node's IP can reach the app.

Setup:
- Node 1: `192.168.1.10`, Node 2: `192.168.1.11`
- NodePort: `30080` (must be in range **30000–32767**; if you omit it, Kubernetes picks one)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payment-service
spec:
  type: NodePort
  selector:
    app: payment-service
  ports:
    - port: 80                 # Service port (inside the cluster)
      targetPort: 8080         # app port inside the Pod (= containerPort)
      nodePort: 30080          # port opened on every node
```

An **external client** (e.g. your laptop on the same network) can call:

```text
http://192.168.1.10:30080/payment
http://192.168.1.11:30080/payment
```

Both work — even if no Payment Pod runs on that particular node, traffic is forwarded to a matching Pod.

> For **service-to-service calls inside the cluster**, don't use NodePort — use the ClusterIP name `http://payment-service`.
>
> Downsides of NodePort: clients must know node IPs, node IPs can change, and ports are limited to 30000–32767.

### 14.6 LoadBalancer — external access through a cloud load balancer

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service
spec:
  type: LoadBalancer
  selector:
    app: order-service
  ports:
    - protocol: TCP
      port: 80                 # port on the load balancer and Service
      targetPort: 8080         # app port inside the Pod
      # nodePort: 30080        # optional; Kubernetes picks one if omitted
```

What happens:
1. Kubernetes sees `type: LoadBalancer`.
2. The cloud controller asks the cloud (e.g. AWS) to create a load balancer.
3. The cloud gives it a public address — on **AWS a DNS name** (e.g. `abc123.ap-south-1.elb.amazonaws.com`); on Azure/GCP usually a **public IP**.
4. It appears in the `EXTERNAL-IP` column:

```bash
kubectl get svc order-service
# NAME            TYPE           CLUSTER-IP    EXTERNAL-IP                            PORT(S)
# order-service   LoadBalancer   10.96.12.34   abc123.ap-south-1.elb.amazonaws.com    80:30080/TCP
```

A user opens `http://abc123.ap-south-1.elb.amazonaws.com/orders/101`. (In real life you point your own domain, e.g. `api.myapp.com`, to it with a DNS record.)

```text
1. External client (browser)
        |  http://abc123.ap-south-1.elb.amazonaws.com/orders/101
        v
2. AWS Load Balancer (:80)
        |  forwards traffic into the cluster
        v
3. Any Kubernetes node (:30080 NodePort)
        |
        v
4. order-service Service (:80)
        |  picks a ready matching Pod
        v
5. One order-service Pod (:8080)
        processes /orders/101 and returns the response
```

> Some setups (e.g. AWS Load Balancer Controller in "IP mode") send traffic from the load balancer **directly to Pod IPs**, skipping the NodePort step.

- **Cloud load balancer:** makes the app reachable from outside the cluster.
- **Kubernetes Service:** stable internal endpoint that spreads traffic across matching Pods.
- ⚠️ Each LoadBalancer Service creates **its own cloud load balancer** (costs money). With 20 services you'd pay for 20. That's why we use **Ingress** (next section).

### 14.7 ExternalName — alias for an external service

Your app calls an external payment gateway at `payments.example.com`. Instead of hard-coding that hostname, create:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-payment
spec:
  type: ExternalName
  externalName: payments.example.com
```

Now Pods can use `external-payment` as the hostname. Cluster DNS returns a **CNAME** record pointing to `payments.example.com`.

- No proxying, no load balancing, no selector — **just a DNS alias**.
- Benefit: if the external hostname changes, update one Service instead of every app's config.
- ⚠️ For **HTTPS**, the external server's TLS certificate is for `payments.example.com`, not `external-payment`, so certificate checks can fail. Often it's simpler to call the real hostname for HTTPS APIs.

### 14.8 Headless Service (special ClusterIP)

`clusterIP: None` → no virtual IP and no load balancing. DNS returns the **individual Pod IPs** instead. Used with **StatefulSets** so clients can reach a specific Pod (e.g. the MySQL primary). Details in [Section 18](#18-statefulset-and-headless-service).

### 14.9 Testing a Service quickly

```bash
kubectl get svc
kubectl get endpointslices -l kubernetes.io/service-name=payment-service  # which Pod IPs are behind it
kubectl port-forward svc/payment-service 8080:80     # then open http://localhost:8080 on your laptop
kubectl run tmp --rm -it --image=busybox:1.36 -- wget -qO- http://payment-service/payment
```

> **Remember**
> - Service = stable name + IP + load balancing for a group of Pods (found by **selector**).
> - **ClusterIP** → internal. **NodePort** → `NodeIP:30000-32767`. **LoadBalancer** → cloud LB. **ExternalName** → DNS alias.
> - Headless (`clusterIP: None`) → DNS returns individual Pod IPs (used by StatefulSets).
> - DNS: `service`, `service.namespace`, `service.namespace.svc.cluster.local`.

---

## 15. Ingress

### 15.1 Why Ingress?

- One LoadBalancer Service per microservice = many cloud load balancers = high cost and many URLs.
- **Ingress** gives **one entry point** (one load balancer) and routes HTTP/HTTPS requests to different Services based on **host name** and **URL path**.

```text
myapp.com/order    -> order-service
myapp.com/payment  -> payment-service
```

### 15.2 Ingress vs Ingress Controller

| | What it is |
|---|---|
| **Ingress** (resource) | A YAML object that only contains **routing rules**. On its own it does nothing. |
| **Ingress Controller** | A real proxy (NGINX, Traefik, HAProxy, AWS Load Balancer Controller, ...) running in the cluster. It **watches Ingress objects and applies their rules** to incoming traffic. |

> You **must install** an Ingress Controller — Kubernetes doesn't include one by default.

What the controller does:
1. Watches Ingress resources through the API Server.
2. Reads the routing rules.
3. Updates its own proxy configuration (e.g. NGINX config).
4. Receives incoming requests and forwards them to the correct Service's Pods.

**Ingress vs API Gateway:** Ingress is similar to an API gateway for **routing** (host/path, TLS). Full API gateways add features like authentication, rate limiting and request transformation. Some Ingress controllers support these through extra settings (annotations).

### 15.3 Ingress YAML

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
spec:
  ingressClassName: nginx          # which Ingress Controller should handle this Ingress
  rules:
    - host: myapp.com
      http:
        paths:
          - path: /order
            pathType: Prefix
            backend:
              service:
                name: order-service      # must equal the Service's metadata.name
                port:
                  number: 80             # the Service's port (not the container port)
          - path: /payment
            pathType: Prefix
            backend:
              service:
                name: payment-service
                port:
                  number: 80
```

- `myapp.com/order/...`   → `order-service`   → an Order Pod
- `myapp.com/payment/...` → `payment-service` → a Payment Pod
- The backend Services are normal **ClusterIP** Services, in the **same namespace** as the Ingress.

⚠️ **Outdated syntax:** old tutorials use `apiVersion: extensions/v1beta1` with `serviceName:` / `servicePort:`. That API was **removed in Kubernetes 1.22**. Use `networking.k8s.io/v1` with `service.name` / `service.port.number`.

**`pathType` options:**

| pathType | Matches |
|---|---|
| `Prefix` | `/order` matches `/order`, `/order/101`, but not `/orders`. |
| `Exact` | Only exactly `/order`. |
| `ImplementationSpecific` | Depends on the controller. |

**Host-based routing example:**

```yaml
rules:
  - host: orders.myapp.com
    http:
      paths:
        - path: /
          pathType: Prefix
          backend:
            service:
              name: order-service
              port:
                number: 80
  - host: payments.myapp.com
    http:
      paths:
        - path: /
          pathType: Prefix
          backend:
            service:
              name: payment-service
              port:
                number: 80
```

### 15.4 How the Ingress Controller is exposed

The Ingress Controller itself runs as **Pods** (usually a Deployment) inside the cluster, so it is not reachable from the internet by default. It is exposed with a **LoadBalancer Service**:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ingress-nginx-controller
spec:
  type: LoadBalancer
  selector:
    app: ingress-nginx               # matches the label on the controller Pods
  ports:
    - name: http
      port: 80
      targetPort: 80
    - name: https
      port: 443
      targetPort: 443
```

- Kubernetes sees `type: LoadBalancer` → the cloud creates an external load balancer and gives it a DNS name, e.g. `abc123.ap-south-1.elb.amazonaws.com`.
- The Service's `selector: app: ingress-nginx` finds the controller Pods that have the label `app: ingress-nginx`.
- You point `myapp.com` to that DNS name.

**In practice you don't write these YAMLs yourself — you install the controller with Helm**, which creates the controller Deployment/Pods, its LoadBalancer Service, RBAC permissions and the `IngressClass`:

```bash
helm upgrade --install ingress-nginx ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  --namespace ingress-nginx --create-namespace
```

> **Division of work:** Helm installs and manages the **controller infrastructure**; you manage your **application routing rules** through Ingress YAML.

⚠️ **Important update (2025–2026):** the Kubernetes project announced the **retirement of the community `ingress-nginx` controller** in November 2025; maintenance ended in **March 2026**. Existing installations keep working but no longer get fixes or security patches. For new setups, choose a maintained controller (e.g. Traefik, HAProxy, F5 NGINX Ingress Controller, your cloud's controller) or use the **Gateway API** (below). The **Ingress API itself is still supported**.

### 15.5 TLS / HTTPS

Store the certificate and private key in a Secret of type `kubernetes.io/tls`, then reference it from the Ingress.

```bash
kubectl create secret tls myapp-tls-secret --cert=tls.crt --key=tls.key
```

Equivalent YAML:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: myapp-tls-secret              # referenced by the Ingress
type: kubernetes.io/tls
data:
  tls.crt: <base64-encoded certificate>
  tls.key: <base64-encoded private key>
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - myapp.com
      secretName: myapp-tls-secret    # name of the TLS Secret
  rules:                              # rules is at the same level as tls
    - host: myapp.com
      http:
        paths:
          - path: /order
            pathType: Prefix
            backend:
              service:
                name: order-service
                port:
                  number: 80
```

- HTTPS ends (**TLS termination**) at the Ingress Controller; traffic inside the cluster is usually plain HTTP.
- **cert-manager** (add-on) can automatically get and renew free certificates from Let's Encrypt.

### 15.6 The two flows

**Configuration flow** (how the controller learns rules):

```text
kubectl apply -f ingress.yaml
        ↓
API Server (stores in etcd)
        ↓
Ingress Controller (watching) updates its routing config
```

**Request flow** (how a user request travels):

```text
Internet / Client
        ↓   DNS: myapp.com → load balancer address
External (cloud) Load Balancer
        ↓
Ingress Controller Pod      (checks host/path rules, handles TLS)
        ↓   /order
order-service (ClusterIP Service)
        ↓   selector: app=order-service
Spring Boot Pod 1 / Pod 2 / Pod 3
```

### 15.7 Gateway API (the successor to Ingress)

**Gateway API** is the newer, more powerful official way to route traffic into the cluster. It splits responsibilities:

| Resource | Owned by | Purpose |
|---|---|---|
| `GatewayClass` | Platform / cloud | Which implementation (like IngressClass). |
| `Gateway` | Cluster/infra team | The entry point: listeners, ports, TLS. |
| `HTTPRoute` | App developers | Routing rules to Services. |

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: order-route
spec:
  parentRefs:
    - name: my-gateway           # attach to this Gateway
  hostnames:
    - myapp.com
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /order
      backendRefs:
        - name: order-service
          port: 80
```

It supports features that need controller-specific annotations in Ingress, like **traffic splitting** (canary: 90% v1 / 10% v2) and header-based routing.

> **Remember**
> - Ingress = HTTP(S) routing rules (host + path → Service). Ingress Controller = the proxy that applies them. You must install a controller.
> - One LoadBalancer for the controller instead of one per service.
> - Use `networking.k8s.io/v1`, `pathType`, `service.name`, `service.port.number`, `ingressClassName`.
> - TLS: `kubernetes.io/tls` Secret + `spec.tls` in the Ingress.
> - community ingress-nginx is retired (March 2026); Gateway API is the modern successor.

---

# Part 5 — Configuration

## 16. ConfigMap and Secret

### 16.1 The problem

A Spring Boot app needs config like:

```properties
server.port=8080
spring.datasource.url=jdbc:mysql://mysql:3306/mydb
spring.datasource.username=root
```

But:
- Development, testing and production use **different databases**.
- You **don't want to rebuild the Docker image** each time config changes.
- Passwords **must not** be stored inside the image or in Git as plain text.

Kubernetes separates config from the image:

| Object | For | Example |
|---|---|---|
| **ConfigMap** | Non-sensitive config | URLs, ports, feature flags, `application.properties` |
| **Secret** | Sensitive config | Passwords, API keys, tokens, TLS certificates |

Both must be in the **same namespace** as the Pods that use them. A ConfigMap can hold up to **1 MiB** of data.

### 16.2 Creating them

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: order-config
data:
  APP_ENV: production
  SERVER_PORT: "8080"                 # values must be strings → quote numbers
  DB_URL: jdbc:mysql://mysql:3306/mydb
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: order-secret
type: Opaque                          # generic Secret
stringData:                           # plain text here; Kubernetes stores it base64-encoded
  DB_USERNAME: admin
  DB_PASSWORD: password
```

- `stringData` → you write plain text (easier).
- `data` → you must write **base64-encoded** values yourself (`echo -n 'admin' | base64` → `YWRtaW4=`).

Same thing with commands:

```bash
kubectl create configmap order-config --from-literal=APP_ENV=production --from-literal=SERVER_PORT=8080
kubectl create configmap order-config-file --from-file=application.properties
kubectl create secret generic order-secret --from-literal=DB_USERNAME=admin --from-literal=DB_PASSWORD=password
```

⚠️ **Secrets are NOT encrypted by default — base64 is just encoding, anyone can decode it.**

```bash
kubectl get secret order-secret -o jsonpath='{.data.DB_PASSWORD}' | base64 -d   # prints: password
```

To actually protect Secrets:
- Limit who can read Secrets using **RBAC**.
- Enable **encryption at rest** for etcd (managed clouds often offer this with a KMS key).
- **Never commit Secret YAML with real values to Git.** Use tools like External Secrets Operator (pulls from AWS Secrets Manager / Azure Key Vault / HashiCorp Vault), Sealed Secrets, or SOPS.

### 16.3 Option A — use them as environment variables

**All keys at once (`envFrom`):**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  replicas: 1
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
        - name: order-service
          image: vrajesh/order-service:1.0
          envFrom:                    # every key becomes an environment variable
            - configMapRef:
                name: order-config
            - secretRef:
                name: order-secret
```

**Only specific keys (`env` + `valueFrom`):**

```yaml
          env:
            - name: SPRING_DATASOURCE_PASSWORD     # env var name inside the container
              valueFrom:
                secretKeyRef:
                  name: order-secret
                  key: DB_PASSWORD
            - name: APP_ENV
              valueFrom:
                configMapKeyRef:
                  name: order-config
                  key: APP_ENV
```

Use them in Spring Boot `application.properties`:

```properties
server.port=${SERVER_PORT}
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```

> **Spring Boot tip:** Spring automatically maps environment variables to properties (relaxed binding). `SPRING_DATASOURCE_URL` → `spring.datasource.url`, `SERVER_PORT` → `server.port`. So if you name keys this way, you don't even need the `${...}` placeholders.

### 16.4 Option B — use them as files (volumes)

Some apps read config from **files** instead of environment variables, e.g. `/app/config/application.properties`.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: order-config-file
data:
  application.properties: |          # key = file name, value = file content
    server.port=8080
    spring.datasource.url=jdbc:mysql://mysql:3306/mydb
```

Here `application.properties` is the **key** (becomes the file name) and everything after `|` is the **value** (becomes the file content).

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: order-secret-file
type: Opaque
stringData:
  application.properties: |
    spring.datasource.username=admin
    spring.datasource.password=password
```

Mount both into the container:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: order-pod
spec:
  containers:
    - name: order-service
      image: vrajesh/order-service:1.0
      env:
        - name: SPRING_CONFIG_ADDITIONAL_LOCATION     # tell Spring Boot where to find extra config
          value: "file:/app/config/,file:/app/secret/"
      volumeMounts:                  # WHERE the files appear inside the container
        - name: config-volume
          mountPath: /app/config
          readOnly: true
        - name: secret-volume
          mountPath: /app/secret
          readOnly: true
  volumes:                           # WHAT the files come from
    - name: config-volume
      configMap:
        name: order-config-file
    - name: secret-volume
      secret:
        secretName: order-secret-file
```

Files inside the container:
- `/app/config/application.properties` (from the ConfigMap)
- `/app/secret/application.properties` (from the Secret)

> Mounting a volume at a folder **hides** whatever was already in that folder in the image. Use `subPath` to mount a single file instead (but see the update note below).

### 16.5 What happens when the ConfigMap/Secret changes?

| How it's used | Does the running Pod see the change? |
|---|---|
| Environment variables (`env`, `envFrom`) | ❌ **No.** Env vars are set only when the container starts. Restart needed. |
| Mounted as a volume | ✅ **Yes, automatically** — files are updated after a short delay (usually within about a minute). But the **app must re-read the file**; most Spring Boot apps read config only at startup, so they still need a restart. |
| Mounted with `subPath` | ❌ **No.** Never updated. Restart needed. |

Restart all Pods of a Deployment to pick up new values:

```bash
kubectl rollout restart deployment/order-service
```

> Tip: Helm charts often add a checksum annotation of the ConfigMap to the Pod template, so any config change automatically triggers a rolling restart.

> **Remember**
> - ConfigMap = non-sensitive config. Secret = sensitive config. Same namespace as the Pod.
> - Secrets are only **base64-encoded**, not encrypted — protect with RBAC, encryption at rest, and external secret tools.
> - Use as **env vars** (`envFrom`, `valueFrom`) or as **files** (volume mounts).
> - Env vars never update without restart; volume files update automatically (except `subPath`), but the app must reload them.

---

# Part 6 — Storage and Stateful Apps

## 17. Volumes and Persistent Storage

### 17.1 The problem

- A container's filesystem is **temporary**. When the container restarts or the Pod is deleted, data written inside it is **lost**.
- For a database like MySQL, losing data on every restart is unacceptable.
- **Volumes** solve this by attaching storage to a Pod.

### 17.2 Common volume types

| Volume type | Lives as long as | Use for |
|---|---|---|
| `emptyDir` | The **Pod** (survives container restarts, deleted with the Pod) | Temp files, cache, sharing files between containers in a Pod |
| `hostPath` | The **node's** folder | Node-level tools/testing only — avoid for apps (data is tied to one node; security risk) |
| `configMap` / `secret` | The ConfigMap/Secret | Config files (Section 16) |
| `persistentVolumeClaim` | **Independent of the Pod** | Databases and any data that must survive Pod restarts/rescheduling |

### 17.3 The three storage objects

```text
StorageClass  =  "type of storage available"   (e.g. fast SSD, cheap HDD)    — admin
PersistentVolume (PV)  =  "an actual piece of storage"   (e.g. a 10 GB AWS EBS disk) — admin or auto-created
PersistentVolumeClaim (PVC)  =  "a request for storage"   ("I need 10 GB, RWO")   — developer
Pod  =  uses the PVC as a volume
```

Analogy: **PV** is a parking space, **PVC** is your parking ticket asking for a space, **StorageClass** is the type of parking (covered/open), and the **Pod** is your car using the space.

### 17.4 PersistentVolume (PV)

- A PV is **actual storage made available to the cluster** — e.g. a 100 GB disk your company bought from AWS.
- A PV is a **cluster-wide resource** (not in any namespace), like a Node.
- Its lifecycle is **independent of any Pod**.

**Static PV example** (created manually by an admin):

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  capacity:
    storage: 100Gi                        # size of this storage
  accessModes:                            # how it can be mounted
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain   # what happens after its PVC is deleted
  storageClassName: manual                # a PVC must ask for "manual" to use this PV
  hostPath:                               # folder on a node — ONLY for single-node test clusters
    path: /mnt/data/mysql
```

> In real clusters, PVs are backed by network storage (AWS EBS, Azure Disk, NFS, ...) and are usually **created automatically** by a StorageClass (dynamic provisioning).

### 17.5 Access modes

| Mode | Short | Meaning |
|---|---|---|
| `ReadWriteOnce` | RWO | Read-write by **one node** at a time (multiple Pods on that same node can use it). |
| `ReadOnlyMany` | ROX | Read-only by many nodes. |
| `ReadWriteMany` | RWX | Read-write by many nodes (needs shared storage like NFS, AWS EFS, Azure Files). |
| `ReadWriteOncePod` | RWOP | Read-write by **one Pod** only. |

> Common misunderstanding: RWO means one **node**, not one Pod. Use RWOP if you need exactly one Pod.
>
> AWS EBS and Azure Disk support only RWO/RWOP. For RWX, use AWS EFS or Azure Files.

### 17.6 Reclaim policy

What happens to the PV (and its data) when its **PVC is deleted**:

| Policy | What happens |
|---|---|
| `Retain` | PV and data are **kept** for manual recovery. An admin must clean up/reuse it manually. |
| `Delete` | PV **and the real storage** (e.g. the EBS disk) are **deleted**. |
| `Recycle` | ⚠️ **Deprecated** — don't use. |

> Dynamically created PVs get the StorageClass's `reclaimPolicy`, which **defaults to `Delete`**. For important production data, consider `Retain` and take regular backups/snapshots.

### 17.7 PersistentVolumeClaim (PVC)

A PVC is a **request for storage** made by a developer: "I need 10 GB, read-write by one node."

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: fast-storage      # which StorageClass to use
  resources:
    requests:
      storage: 10Gi
```

- A PVC **is namespaced** (lives in the same namespace as the Pod using it).
- Once bound, a PVC and a PV are **1-to-1**.
- If `storageClassName` is omitted, the cluster's **default StorageClass** is used. `storageClassName: ""` means "no dynamic provisioning — bind only to an existing PV".

### 17.8 StorageClass and dynamic provisioning

A **StorageClass** describes **how to create storage automatically** (which provisioner, which disk type).

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-storage
provisioner: ebs.csi.aws.com            # AWS EBS CSI driver: connects Kubernetes to AWS EBS
parameters:
  type: gp3                             # General Purpose SSD — databases, general workloads
reclaimPolicy: Delete                   # default
volumeBindingMode: WaitForFirstConsumer # create the disk only when a Pod uses it (in the Pod's zone)
allowVolumeExpansion: true              # allow increasing PVC size later
```

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: standard-storage
provisioner: ebs.csi.aws.com
parameters:
  type: sc1                             # Cold HDD — infrequently accessed data, low cost
```

> **CSI (Container Storage Interface)** = a standard plugin system that lets Kubernetes work with any storage vendor (AWS EBS, Azure Disk, Ceph, ...).
>
> `WaitForFirstConsumer` matters on AWS: EBS disks belong to one availability zone, so the disk must be created in the same zone where the Pod is scheduled.

**Two ways a PVC gets a PV:**

| | Static provisioning | Dynamic provisioning (most common) |
|---|---|---|
| Who creates the PV? | Admin creates PVs in advance. | StorageClass creates a PV **automatically** when a PVC is made. |
| How binding works | Kubernetes finds an existing PV that matches the PVC's **size** (big enough), **access mode** and **StorageClass name**. | A new PV of exactly the requested size is created and bound. |
| Example | PVC with `storageClassName: manual` binds to `mysql-pv` above. | PVC with `storageClassName: fast-storage` → new 10 GiB gp3 EBS disk. |

If no matching PV exists and dynamic provisioning isn't possible, the PVC stays **`Pending`**.

### 17.9 Using the PVC in a Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mysql-pod
spec:
  containers:
    - name: mysql
      image: mysql:8.4
      env:
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: root-password
      volumeMounts:
        - name: mysql-storage
          mountPath: /var/lib/mysql      # where MySQL stores its database files
  volumes:
    - name: mysql-storage
      persistentVolumeClaim:             # connects the PVC to this Pod
        claimName: mysql-pvc
```

If this Pod is deleted and a new Pod uses the **same PVC**, the new Pod sees **all the old data**.

```bash
kubectl get pv
kubectl get pvc          # STATUS should be "Bound"
kubectl describe pvc mysql-pvc
```

### 17.10 Local vs remote storage

| | Local storage | Remote (network) storage |
|---|---|---|
| Where | Disk physically inside one node | Separate storage system, attached over the network |
| Examples | hostPath, local PVs | AWS EBS, AWS EFS, Azure Disk, Azure Files, NFS, Ceph |
| Problem | If the Pod moves to another node, the data doesn't follow. If the node dies, data may be lost. | Slightly slower; cloud disks are tied to a zone (EBS/Azure Disk). |
| Use for | Very fast caches, special high-performance DBs | Most databases and persistent apps |

Example problem with local storage: MySQL Pod uses a disk on Node 1. Node 1 fails → Pod is recreated on Node 2 → the data is still on Node 1's disk and is **not available**.

### 17.11 Why separate PV and PVC?

As a Spring Boot developer, you just need "10 GB for MySQL". You don't care whether the company uses AWS EBS, Azure Disk or NFS. So Kubernetes separates the roles:

| Object | Represents | Handled by |
|---|---|---|
| StorageClass | Types of storage available | Platform / infrastructure team |
| PV | Actual storage | Infrastructure team (or auto-created) |
| PVC | Request for storage | Developer |
| Pod | Uses the requested storage | Developer |

This keeps app YAML **portable** — the same PVC works on AWS, Azure or on-premises; only the StorageClass changes.

> **Remember**
> - Container files are temporary; use a **PVC** for data that must survive.
> - PV = actual storage (cluster-wide). PVC = request (namespaced). StorageClass = how to create PVs automatically.
> - Access modes: RWO (one node), ROX, RWX (many nodes), RWOP (one Pod).
> - Reclaim policy: `Retain` keeps data; `Delete` (dynamic default) deletes the disk.
> - PVC stuck in `Pending` → no matching PV / no StorageClass / provisioner problem.

---

## 18. StatefulSet and Headless Service

### 18.1 Deployment vs StatefulSet

| | Deployment | StatefulSet |
|---|---|---|
| For | **Stateless** apps (REST APIs) | **Stateful** apps (MySQL, PostgreSQL, MongoDB, Kafka, Elasticsearch) |
| Pod names | Random: `order-service-7d9f8-abcde` | Stable, ordered: `mysql-0`, `mysql-1`, `mysql-2` |
| Storage | All replicas share the same PVC (if any) | **Each Pod gets its own PVC** |
| Start/stop order | All at once, any order | In order: `0 → 1 → 2` on start; reverse on scale-down |
| Network identity | Through one Service IP | Each Pod has its own **stable DNS name** (via a headless Service) |

### 18.2 What StatefulSet guarantees

- **Stable identity:** Pods are named `mysql-0`, `mysql-1`, `mysql-2`. If `mysql-1` is deleted, the new Pod is again named `mysql-1`.
- **Own storage per Pod:** created from `volumeClaimTemplates`:

```text
mysql-0  ->  PVC mysql-storage-mysql-0
mysql-1  ->  PVC mysql-storage-mysql-1
mysql-2  ->  PVC mysql-storage-mysql-2
```

- When a Pod is recreated (even on another node), it **reconnects to its own PVC** — same name, same data.
- PVCs are **not deleted** when you scale down or delete the StatefulSet (by default), to protect data.

### 18.3 StatefulSet example

**Headless Service** (required — create it first; gives each Pod a DNS name):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql-service
spec:
  clusterIP: None          # makes the Service "headless"
  selector:
    app: mysql
  ports:
    - port: 3306
      targetPort: 3306
```

**StatefulSet:**

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql-service        # must match the headless Service name
  replicas: 3
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql:8.4
          ports:
            - containerPort: 3306
          env:
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: root-password
          volumeMounts:
            - name: mysql-storage
              mountPath: /var/lib/mysql
  volumeClaimTemplates:             # Kubernetes creates a separate PVC for every Pod
    - metadata:
        name: mysql-storage
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: fast-storage
        resources:
          requests:
            storage: 10Gi
```

### 18.4 Normal Service vs Headless Service

| | Normal (ClusterIP) Service | Headless Service (`clusterIP: None`) |
|---|---|---|
| Service IP | One stable virtual IP | **No** Service IP |
| DNS lookup returns | The Service IP | The **individual Pod IPs** |
| Load balancing | Yes, across matching Pods | No — client chooses the Pod |
| Typical use | Spring Boot APIs | MySQL, Kafka, MongoDB, Cassandra (with StatefulSet) |

**Per-Pod DNS names** (format: `<pod-name>.<service-name>.<namespace>.svc.cluster.local`):

```text
mysql-0.mysql-service.default.svc.cluster.local:3306
mysql-0.mysql-service:3306                              # short form, same namespace
```

### 18.5 Use case: primary and replicas

Suppose 3 MySQL Pods: `mysql-0` is the **primary** (handles writes) and `mysql-1`, `mysql-2` are **replicas** (handle reads).

- To **write**, the app connects to the primary by its stable DNS name:
  ```text
  mysql-0.mysql-service:3306
  ```
- To **read**, it can connect to a replica:
  ```text
  mysql-1.mysql-service:3306
  mysql-2.mysql-service:3306
  ```
- If `mysql-0` crashes, Kubernetes recreates it with the **same name** (`mysql-0`) and the **same PVC**. Its Pod IP may change, but its **DNS name stays the same** and points to the new IP.

⚠️ **Important:** a StatefulSet only gives **stable names, ordering and storage**. It does **not** set up MySQL replication, decide which Pod is primary, or handle failover. That needs extra setup scripts or an **Operator** (next section). In the cloud, many teams simply use a managed database (AWS RDS, Azure Database for MySQL) instead.

> **Remember**
> - StatefulSet = stable names (`app-0`, `app-1`), ordered start/stop, **own PVC per Pod** (`volumeClaimTemplates`).
> - Needs a **headless Service** (`clusterIP: None`) → per-Pod DNS: `mysql-0.mysql-service`.
> - It doesn't configure database replication/failover — that's an Operator's job.

---

## 19. Operators, CRDs and Custom Resources

### 19.1 The problem

For MySQL with 1 primary + 2 replicas, someone must:
- set up **replication** from primary to replicas,
- **assign roles** (who is primary),
- **promote** a replica if the primary fails,
- take **backups**, do **version upgrades** safely.

Deployments and StatefulSets don't know anything about MySQL, so they can't do this.

An **Operator** is like an **automated database administrator running inside Kubernetes**. It packages human operational knowledge into software.

### 19.2 The three pieces

**CRD (Custom Resource Definition)**
- Teaches Kubernetes a **new resource type**.
- Kubernetes knows `Deployment` and `Service` out of the box; a CRD teaches it to understand something like `MySQLCluster`.

**CR (Custom Resource)**
- A YAML object you create using that new type — your **desired state** for the app.

```yaml
apiVersion: mysql.example.com/v1      # illustrative; each real operator has its own API
kind: MySQLCluster
metadata:
  name: orders-db
spec:
  instances: 3                         # 1 primary + 2 replicas
  version: "8.4"
  storage: 10Gi
  backup:
    schedule: "0 1 * * *"
```

**Operator (custom controller)**
- A program (running as a Pod) that **watches CRs** and does the work — the same reconciliation loop as built-in controllers.
- Example: creates the StatefulSet, Services, Secrets; configures replication; detects a failed primary, checks the remaining instances and **promotes a healthy replica** to primary.

### 19.3 How it works

1. Install the Operator (usually with Helm) — this installs the **CRDs** and the **Operator Pod**.
2. Create your **CR** (e.g. `kind: MySQLCluster`).
3. The Operator reads the CR and creates/manages the needed Kubernetes resources and app-level setup.
4. It keeps reconciling: if something breaks, it fixes it.

```bash
kubectl get crds
kubectl get mysqlclusters        # custom resources work with kubectl like built-in ones
```

**Real-world operators:** Strimzi (Kafka), CloudNativePG (PostgreSQL), MySQL Operator (`InnoDBCluster`), Prometheus Operator, cert-manager, Argo CD.

| Kubernetes component | What it understands |
|---|---|
| Deployment | How to keep stateless Pods running |
| StatefulSet | How to keep stable Pod identity and storage |
| Operator | How to manage the **application running inside** those Pods (replication, failover, backups, upgrades) |

**Use case:** you need an Operator when an app requires complex, application-specific operations that Deployments and StatefulSets can't handle.

> **Remember**
> - CRD = new resource type. CR = an instance of it (your desired state). Operator = controller that acts on CRs.
> - Operator = "automated admin" for complex stateful apps (DBs, Kafka).

---

# Part 7 — Organizing, Packaging and Securing

## 20. Namespaces and Contexts

### 20.1 Namespaces

- A **namespace** is a way to **divide one cluster into logical groups** — like folders for resources (sometimes called a "virtual cluster").
- Names must be unique **within** a namespace, but the same name can exist in different namespaces.
- If you don't specify one, resources go into the **`default`** namespace.

**Built-in namespaces:**

| Namespace | Purpose |
|---|---|
| `default` | Where your resources go if you don't specify a namespace. |
| `kube-system` | Kubernetes system components (CoreDNS, kube-proxy, ...). Don't touch. |
| `kube-public` | Readable by everyone; rarely used. |
| `kube-node-lease` | Node heartbeat objects (helps detect dead nodes). |

**Namespaced vs cluster-wide resources:**
- **Namespaced:** Pod, Deployment, Service, ConfigMap, Secret, PVC, Ingress, Role, ...
- **Cluster-wide (no namespace):** Node, PersistentVolume, StorageClass, Namespace, ClusterRole, CRD, IngressClass.

```bash
kubectl api-resources --namespaced=true    # list namespaced types
kubectl api-resources --namespaced=false   # list cluster-wide types
```

**Create and use a namespace:**

```bash
kubectl create namespace dev
kubectl get namespaces
kubectl get pods -n dev                    # pods in "dev"
kubectl get pods -A                        # pods in ALL namespaces
kubectl apply -f app.yaml -n dev
```

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-configmap
  namespace: dev                           # this ConfigMap lives in "dev"
data:
  db_url: mysql-service.database           # Service "mysql-service" in namespace "database"
```

**Cross-namespace rules:**
- Pods **can call Services in other namespaces** using `service.namespace` (e.g. `mysql-service.database`).
- ConfigMaps, Secrets and PVCs **cannot be shared** across namespaces — the Pod must be in the same namespace.

**Use cases:**
- **Team separation:** if two teams both deploy a Deployment named `order-service` in the same namespace, the second one overwrites the first. With separate namespaces (`team-a`, `team-b`) both can exist.
- **Environment separation:** `dev`, `test`, `staging` can share one cluster (production is often a separate cluster).
- **Access control:** give each team permissions only on its own namespace (RBAC).
- **Resource limits:** cap CPU/memory per namespace with **ResourceQuota** and set default limits with **LimitRange**.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    pods: "20"
```

> Namespaces alone are **not a security wall**. By default, Pods in different namespaces can still talk to each other. Use **RBAC** and **NetworkPolicies** for real isolation.

### 20.2 Contexts and kubeconfig

- `kubectl` reads its settings from the **kubeconfig** file (default `~/.kube/config`).
- A **context** = **cluster + user + default namespace**. It lets you switch quickly between clusters (dev/prod) and namespaces.

```bash
kubectl config get-contexts                          # list contexts (* = current)
kubectl config current-context
kubectl config use-context prod-cluster              # switch cluster
kubectl config set-context --current --namespace=dev # change default namespace
```

> ⚠️ Always check `kubectl config current-context` before running delete commands — running them against production by mistake is a classic accident. Tools like `kubectx` / `kubens` make switching easier.

> **Remember**
> - Namespace = logical group inside a cluster; default is `default`.
> - Cross-namespace call: `service.namespace`. ConfigMaps/Secrets/PVCs can't be shared across namespaces.
> - Node, PV, StorageClass, Namespace are cluster-wide.
> - Context = cluster + user + namespace.

---

## 21. Helm

### 21.1 What is Helm?

- Helm is the **package manager for Kubernetes** (like `apt` for Ubuntu or Maven/npm for libraries).
- It packages many YAML files into one reusable, configurable unit called a **chart**.

**Without Helm**, you apply each file manually and keep a copy per environment:

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f configmap.yaml
kubectl apply -f ingress.yaml
```

This gets messy with many apps and environments (dev/test/prod), and there's no easy "upgrade" or "rollback" for the whole set.

### 21.2 Key terms

| Term | Meaning |
|---|---|
| **Chart** | A package = Kubernetes **YAML templates** + default **values**. |
| **Values** | Configuration that fills in the templates (`values.yaml`, `-f`, `--set`). |
| **Release** | One installed copy of a chart in a cluster (you can install the same chart many times with different release names). |
| **Repository** | A place where charts are published and shared (like Docker Hub for charts). Charts can also be stored in OCI registries. |

### 21.3 Chart structure

```text
order-chart/            → chart name
  Chart.yaml            → chart info: name, version, description, appVersion
  values.yaml           → default values for the templates
  charts/               → dependency charts (sub-charts)
  templates/            → template files (deployment.yaml, service.yaml, ...)
    _helpers.tpl        → reusable template snippets
```

```bash
helm create order-chart   # generates this structure with examples
```

### 21.4 Helm as a templating engine

You have three environments — dev, test, prod. The YAML is mostly the same, but **image versions, replica counts and resource limits differ**. Instead of maintaining three copies, write **one template** and **different values files**.

`templates/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Values.appName }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Values.appName }}
  template:
    metadata:
      labels:
        app: {{ .Values.appName }}
    spec:
      containers:
        - name: {{ .Values.appName }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

`values.yaml` (defaults):

```yaml
appName: order-service
replicaCount: 1
image:
  repository: vrajesh/order-service
  tag: "1.0"
```

`values-prod.yaml` (only what differs in prod):

```yaml
replicaCount: 3
image:
  tag: "1.2"
```

Install for prod:

```bash
helm install order-service ./order-chart -f values-prod.yaml -n prod --create-namespace
```

Generated YAML (part of it):

```yaml
metadata:
  name: order-service
spec:
  replicas: 3
  ...
          image: "vrajesh/order-service:1.2"
```

Helm fills the templates with values, then sends the generated YAML to the API Server.

### 21.5 Common Helm commands

```bash
# Repositories
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm search repo prometheus

# Install / upgrade  (syntax: helm install <release-name> <chart>)
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
helm install order-service ./order-chart -f values-prod.yaml
helm install order-service ./order-chart --set replicaCount=5
helm upgrade order-service ./order-chart -f values-prod.yaml
helm upgrade --install order-service ./order-chart      # install if missing, else upgrade

# Inspect
helm list -A                       # releases in all namespaces
helm status order-service
helm history order-service
helm get values order-service
helm template order-service ./order-chart -f values-prod.yaml   # render YAML locally without installing
helm lint ./order-chart

# Rollback / remove
helm rollback order-service 2      # go back to revision 2
helm uninstall order-service
```

> ⚠️ Correction: `helm install <chartName>` alone is wrong in Helm 3+. You must give a **release name** and a **chart**: `helm install <release-name> <chart>` (or use `--generate-name`).
>
> Helm 2 used a server component called **Tiller**; it was removed in Helm 3. Old tutorials mentioning Tiller are outdated.

> **Remember**
> - Helm = package manager for Kubernetes. Chart = templates + values. Release = an installed chart.
> - One chart, many environments: `-f values-dev.yaml`, `-f values-prod.yaml`, `--set key=value`.
> - `helm install / upgrade / rollback / uninstall / list / template`.

---

## 22. Security Basics: RBAC and NetworkPolicy

### 22.1 ServiceAccount

- Users (people) authenticate with things like certificates or cloud login (IAM, Entra ID).
- **Pods** use a **ServiceAccount** as their identity when calling the Kubernetes API.
- Every namespace has a `default` ServiceAccount, which Pods use unless you set another.

```yaml
spec:
  serviceAccountName: order-service-sa
```

### 22.2 RBAC (Role-Based Access Control)

RBAC controls **who can do what** in the cluster.

| Object | Scope | Purpose |
|---|---|---|
| **Role** | One namespace | List of allowed actions (verbs) on resources |
| **ClusterRole** | Whole cluster | Same, but cluster-wide (or reusable in many namespaces) |
| **RoleBinding** | One namespace | Gives a Role/ClusterRole to a user, group or ServiceAccount |
| **ClusterRoleBinding** | Whole cluster | Gives a ClusterRole across the whole cluster |

**Example:** let user `developer-1` only **view Pods and their logs** in the `dev` namespace.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: dev
rules:
  - apiGroups: [""]                       # "" = core API group (Pods, Services, ...)
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developer-1-pod-reader
  namespace: dev
subjects:
  - kind: User
    name: developer-1
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl auth can-i list pods -n dev --as developer-1      # yes
kubectl auth can-i delete pods -n dev --as developer-1    # no
```

> Follow the **least privilege** rule: give only the permissions that are really needed.

### 22.3 NetworkPolicy

- By default, **every Pod can talk to every other Pod** in the cluster (even across namespaces).
- A **NetworkPolicy** is a Pod-level firewall: it controls which Pods can talk to which.
- Requires a CNI plugin that supports it (Calico, Cilium, ...); otherwise policies are silently ignored.

**Example:** only `order-service` Pods may call `payment-service` Pods on port 8080.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: payment-allow-only-order
spec:
  podSelector:                 # policy applies to these Pods
    matchLabels:
      app: payment-service
  policyTypes:
    - Ingress                  # control incoming traffic
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: order-service
      ports:
        - protocol: TCP
          port: 8080           # Pod port, not the Service port
```

Once a Pod is selected by any Ingress policy, **all other incoming traffic is blocked** for it.

### 22.4 Other security basics

- Don't run containers as root: use `securityContext` (`runAsNonRoot: true`, `readOnlyRootFilesystem: true`).
- Use trusted, scanned images with specific tags.
- Protect Secrets (Section 16.2).
- Keep the cluster version up to date.

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
```

> **Remember**
> - ServiceAccount = identity for Pods.
> - RBAC: Role/ClusterRole (what) + RoleBinding/ClusterRoleBinding (who). Least privilege.
> - NetworkPolicy = Pod firewall; default is "allow all"; needs a supporting CNI.

---

# Part 8 — Putting It Together, Troubleshooting and Revision

## 23. Putting It All Together: Deploying order-service

A complete, realistic setup combining most of the concepts above. Save as `order-service.yaml` and run `kubectl apply -f order-service.yaml`.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: order-config
  namespace: shop
data:
  SPRING_PROFILES_ACTIVE: prod
  SPRING_DATASOURCE_URL: jdbc:mysql://mysql-service:3306/orders
---
apiVersion: v1
kind: Secret
metadata:
  name: order-secret
  namespace: shop
type: Opaque
stringData:                                # don't commit real values to Git
  SPRING_DATASOURCE_USERNAME: orders_user
  SPRING_DATASOURCE_PASSWORD: change-me
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  namespace: shop
  labels:
    app: order-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: order-service
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
        - name: order-service
          image: vrajesh/order-service:1.0
          ports:
            - containerPort: 8080
          envFrom:
            - configMapRef:
                name: order-config
            - secretRef:
                name: order-secret
          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              cpu: "1"
              memory: 1Gi
          startupProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 5
            failureThreshold: 30
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: order-service
  namespace: shop
spec:
  selector:
    app: order-service
  ports:
    - port: 80
      targetPort: 8080
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop-ingress
  namespace: shop
spec:
  ingressClassName: nginx
  rules:
    - host: myapp.com
      http:
        paths:
          - path: /order
            pathType: Prefix
            backend:
              service:
                name: order-service
                port:
                  number: 80
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-service-hpa
  namespace: shop
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-service
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

**How it all connects:**

```text
User → myapp.com/order
   → Cloud Load Balancer → Ingress Controller (rule: /order → order-service:80)
   → Service order-service (selector app=order-service)
   → one of 3–10 ready Pods (port 8080)
        ├─ config from ConfigMap order-config (env vars)
        ├─ credentials from Secret order-secret (env vars)
        ├─ probes keep only healthy Pods in rotation
        └─ calls mysql-service:3306 (StatefulSet + headless Service + PVCs)
HPA adds/removes Pods based on CPU.
```

---

## 24. Troubleshooting Common Problems

### 24.1 Step-by-step approach

```bash
kubectl get pods -n <ns>                          # 1. What's the STATUS / READY / RESTARTS?
kubectl describe pod <pod> -n <ns>                # 2. Read the Events at the bottom
kubectl logs <pod> -n <ns>                        # 3. App logs
kubectl logs <pod> -n <ns> --previous             #    logs of the crashed (previous) container
kubectl logs <pod> -c <container> -n <ns>         #    a specific container in a multi-container Pod
kubectl get events -n <ns> --sort-by=.lastTimestamp   # 4. Recent events in the namespace
kubectl exec -it <pod> -n <ns> -- sh              # 5. Look around inside the container
```

### 24.2 Common errors

| Status / symptom | Meaning | Common causes | What to check |
|---|---|---|---|
| `Pending` | Pod can't be scheduled yet | Not enough CPU/memory on any node; PVC not bound; nodeSelector/taint mismatch | `kubectl describe pod` → Events ("0/3 nodes are available..."); `kubectl get pvc` |
| `ErrImagePull` / `ImagePullBackOff` | Image can't be pulled | Wrong name/tag; private registry without `imagePullSecrets`; rate limit | `kubectl describe pod` → Events |
| `CrashLoopBackOff` | Container keeps crashing; K8s waits longer between restarts | App error on startup; missing config; wrong command; liveness probe too strict | `kubectl logs <pod> --previous` |
| `CreateContainerConfigError` | Container config is invalid | Referenced ConfigMap/Secret or key doesn't exist | `kubectl describe pod` |
| `OOMKilled` (exit code 137) | Container used more memory than its limit | Limit too low; memory leak; JVM heap too large | `kubectl describe pod` → Last State; increase limit or tune JVM |
| `Running` but `READY 0/1` | Readiness probe failing | App not ready; wrong probe path/port; dependency down | `kubectl describe pod` → Events |
| `Terminating` for a long time | Pod not shutting down | App ignores SIGTERM; finalizers | Check app shutdown; `kubectl get pod -o yaml` |
| Service not reachable | Requests time out / connection refused | Selector doesn't match Pod labels; wrong `targetPort`; Pods not ready; NetworkPolicy blocking | `kubectl get endpointslices -l kubernetes.io/service-name=<svc>` (empty = selector/readiness problem) |
| Ingress returns 404/503 | Controller can't route | Wrong host/path; wrong Service name/port; missing `ingressClassName`; no ready Pods | `kubectl describe ingress`; controller logs |
| PVC `Pending` | No storage bound | No matching PV; wrong StorageClass name; provisioner not installed; `WaitForFirstConsumer` waiting for a Pod | `kubectl describe pvc` |

**Exit codes cheat sheet:** `0` = success, `1` = app error, `137` = killed (SIGKILL — often OOMKilled), `143` = terminated by SIGTERM.

> **Remember**
> - `get` → `describe` (Events) → `logs` (`--previous`) → `events` → `exec`.
> - Service has no endpoints → check **labels vs selector** and **readiness**.

---

## 25. kubectl Command Cheat Sheet

### Cluster info

```bash
kubectl version                     # client and server versions
kubectl cluster-info
kubectl get nodes -o wide           # machines in the cluster (with IPs)
kubectl get namespaces              # namespaces in the cluster
kubectl api-resources               # all resource types
kubectl explain deployment.spec     # documentation for a field
```

### Viewing resources

```bash
kubectl get pods                    # current namespace
kubectl get pods -n dev             # specific namespace
kubectl get pods -A                 # Pods across all namespaces
kubectl get deployments -A          # Deployments across all namespaces
kubectl get all -n dev              # common resources in a namespace
kubectl get pods -o wide            # extra info: Pod IP, node
kubectl get pod <pod> -o yaml       # full YAML (spec + status)
kubectl get pods -w                 # watch for changes
kubectl get pods -l app=order-service
kubectl describe pod <pod>          # details + events
```

### Creating, updating, deleting

```bash
kubectl apply -f file.yaml
kubectl apply -f k8s/                         # whole folder
kubectl delete -f file.yaml
kubectl delete pod <pod>
kubectl edit deployment order-service         # edit live object (prefer changing YAML + apply)
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml > nginx.yaml
```

### Deployments

```bash
kubectl scale deployment order-service --replicas=5
kubectl set image deployment/order-service order-service=vrajesh/order-service:1.1
kubectl rollout status deployment/order-service
kubectl rollout history deployment/order-service
kubectl rollout undo deployment/order-service
kubectl rollout restart deployment/order-service
```

### Debugging

```bash
kubectl logs <pod>
kubectl logs <pod> -f                          # follow (stream) logs
kubectl logs <pod> --previous                  # logs of the previous crashed container
kubectl logs deployment/order-service          # logs from one Pod of the Deployment
kubectl exec -it <pod> -- sh                   # shell inside the container
kubectl port-forward svc/order-service 8080:80 # access a Service from your laptop
kubectl get events --sort-by=.lastTimestamp
kubectl top pods                               # CPU/memory usage (needs metrics-server)
kubectl top nodes
kubectl debug -it <pod> --image=busybox:1.36 --target=<container>   # temporary debug container
```

### Contexts and namespaces

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context <context>
kubectl config set-context --current --namespace=dev
```

---

## 26. Quick Revision and Interview Questions

### 26.1 One-line definitions

| Concept | One line |
|---|---|
| Kubernetes | Container orchestration platform that keeps actual state equal to desired state. |
| Cluster | Control plane + worker nodes. |
| Node | A VM or physical machine that runs Pods. |
| Pod | Smallest deployable unit; one or more containers sharing IP and (optionally) volumes. |
| ReplicaSet | Keeps N identical Pods running. |
| Deployment | Manages ReplicaSets; rolling updates and rollbacks for stateless apps. |
| StatefulSet | Stable names, ordered startup, own PVC per Pod — for databases. |
| DaemonSet | One Pod per node. |
| Job / CronJob | Run to completion / run on a schedule. |
| Service | Stable name/IP + load balancing for a group of Pods. |
| Ingress | HTTP(S) routing rules (host/path → Service), applied by an Ingress Controller. |
| ConfigMap / Secret | Non-sensitive / sensitive config, injected as env vars or files. |
| PV / PVC / StorageClass | Actual storage / request for storage / how to create storage automatically. |
| Namespace | Logical group of resources inside a cluster. |
| Helm | Package manager; charts = templates + values. |
| Operator | Custom controller + CRDs that automate complex apps. |
| HPA | Automatically scales the number of Pods based on metrics. |
| RBAC | Who can do what (Role + RoleBinding). |
| NetworkPolicy | Firewall rules between Pods. |

### 26.2 Common interview questions

1. **What is Kubernetes and why use it?**
   A container orchestration platform. It automates deployment, scaling, self-healing, service discovery, load balancing and rolling updates for containers across many machines.

2. **Explain the Kubernetes architecture.**
   Control plane (API Server, etcd, Scheduler, Controller Manager, Cloud Controller Manager) makes decisions and stores state. Worker nodes (kubelet, container runtime, kube-proxy) run Pods. Everything communicates through the API Server.

3. **What happens when you run `kubectl apply -f deployment.yaml`?**
   API Server validates and stores it in etcd → Deployment controller creates a ReplicaSet → ReplicaSet controller creates Pods → Scheduler assigns nodes → kubelet asks the runtime to pull the image and start containers → status reported back.

4. **What is etcd?** A key-value store holding all cluster state. Only the API Server talks to it. Back it up.

5. **Pod vs container?** A container runs one image. A Pod wraps one or more containers that share an IP/network and can share volumes; it's the unit Kubernetes schedules.

6. **Why not create Pods directly?** Bare Pods aren't recreated if they die or their node fails. Deployments/StatefulSets keep the desired count.

7. **Deployment vs StatefulSet?** Deployment: stateless, interchangeable Pods with random names. StatefulSet: stable names (`db-0`), ordered start/stop, own PVC per Pod, used with a headless Service.

8. **Deployment vs ReplicaSet?** ReplicaSet only keeps N Pods running. Deployment manages ReplicaSets and adds rolling updates and rollback.

9. **How does a rolling update work? How do you roll back?** A new ReplicaSet is scaled up while the old one is scaled down, controlled by `maxSurge`/`maxUnavailable`; readiness probes gate traffic. Roll back with `kubectl rollout undo`.

10. **Service types?** ClusterIP (internal, default), NodePort (`NodeIP:30000–32767`), LoadBalancer (cloud LB), ExternalName (DNS alias). Plus headless (`clusterIP: None`).

11. **How does a Service find its Pods?** Through its label **selector**. Matching **ready** Pod IPs are stored in EndpointSlices; kube-proxy programs node rules to route traffic to them.

12. **Ingress vs LoadBalancer Service?** LoadBalancer = one cloud LB per Service, works at TCP level. Ingress = one entry point with HTTP host/path routing and TLS for many Services; needs an Ingress Controller.

13. **Liveness vs readiness vs startup probe?** Liveness failure → container restart. Readiness failure → removed from Service endpoints (no restart). Startup → delays other probes for slow-starting apps.

14. **Requests vs limits?** Requests are reserved and used for scheduling. Limits are the max; CPU over limit is throttled, memory over limit is OOMKilled.

15. **ConfigMap vs Secret? Are Secrets secure?** ConfigMap for non-sensitive, Secret for sensitive data. Secrets are only base64-encoded by default — secure them with RBAC, etcd encryption at rest and external secret managers.

16. **How do Pods pick up ConfigMap changes?** Env vars: only after restart. Volume mounts: files update automatically (not with `subPath`), but the app must reload them.

17. **PV vs PVC vs StorageClass?** PV = actual storage (cluster-wide). PVC = a namespaced request for storage. StorageClass = template for creating PVs dynamically.

18. **What is a headless Service?** A Service with `clusterIP: None`; DNS returns individual Pod IPs. Used with StatefulSets for stable per-Pod DNS like `mysql-0.mysql-service`.

19. **What is an Operator?** A custom controller using CRDs to automate app-specific tasks (replication, failover, backups) that built-in controllers can't do.

20. **What is a namespace? Is it a security boundary?** A logical grouping of resources. Not a full security boundary on its own — combine with RBAC, NetworkPolicies and ResourceQuotas.

21. **What is Helm?** Package manager for Kubernetes. A chart = templates + values; supports install, upgrade, rollback across environments.

22. **How do you debug a `CrashLoopBackOff`?** `kubectl logs <pod> --previous`, `kubectl describe pod` (events, exit code, last state), check config/Secrets, probes and resource limits.

23. **What is a DaemonSet? Example?** Runs one Pod on every node — log collectors (Fluent Bit), monitoring agents (node-exporter), kube-proxy.

24. **What is HPA and what does it need?** Horizontal Pod Autoscaler; scales Pod count by metrics. Needs metrics-server and CPU/memory requests.

25. **Taints vs tolerations vs node affinity?** Taints repel Pods from nodes; tolerations allow specific Pods onto tainted nodes; node affinity/nodeSelector attract Pods to certain nodes.

26. **Does Kubernetes still use Docker?** Not as the runtime — dockershim was removed in v1.24; clusters use containerd or CRI-O. Docker-built (OCI) images still run fine.

27. **What is the pause container?** A tiny container that holds the Pod's network namespace so all containers in the Pod share one IP.

28. **What is a CNI plugin?** Network plugin that gives each Pod an IP and connects Pods across nodes (Calico, Cilium, Flannel, AWS VPC CNI).

### 26.3 Final checklist — can you explain these without looking?

- [ ] Desired vs actual state and the reconciliation loop
- [ ] Every control plane and node component, in one line each
- [ ] Full flow of `kubectl apply` for a Deployment
- [ ] Labels/selectors connecting Deployment → Pods ← Service
- [ ] `port` vs `targetPort` vs `containerPort` vs `nodePort`
- [ ] 4 Service types + headless
- [ ] Ingress vs Ingress Controller; TLS setup; Gateway API
- [ ] ConfigMap/Secret as env vars vs files, and how updates behave
- [ ] PV/PVC/StorageClass, access modes, reclaim policies, static vs dynamic
- [ ] Deployment vs StatefulSet vs DaemonSet vs Job/CronJob
- [ ] Liveness vs readiness vs startup probes
- [ ] Requests vs limits, OOMKilled, HPA
- [ ] Namespaces, contexts, RBAC, NetworkPolicy
- [ ] Helm chart structure and commands
- [ ] Debugging: Pending, ImagePullBackOff, CrashLoopBackOff, OOMKilled, Service without endpoints
