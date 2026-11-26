# Basics

Kubernetes is a **container orchestration platform**. It maintaines a desired state.

Running 1 container manually is easy.

Managing multiples of application instances is hard.

## Kubernetes Basic Architecture

Kubernetes has a **Master node/s** and muliple **Worker nodes**.

**Kubelet :** 
- Each Master(Control Plane) + Worker node contains a 1 Kubelet process running on it to ensure **containers are running in a pod**.
- Master node's Kubelet supervises 4 processes: **API Server**, **Controller Manager**, **Scheduler** & **etcd**.
- Worker node's Kubelet supervises the containers running inside the pod.
- It continuously monitors container health and status.
- It **supervises the containers**, it detects the container failure. If it fails, Kubelet asks the **Container Runtime** to restart the container.

**Container RunTime :**
- Runs on each Master(Control Plane) + Worker node.
- Pulls an image. Create, start & stop the container.

Master node runs a several kubernetes processes that are necesssary to run and manage the cluster. and contains a many services like **API Server**, **Controller Manager**, **Scheduler** & **etcd**.

**API Server :**
- Runs on Master node. 
- API Server is the communication hub of the Kubernetes Master Node.
- Request sent by **kubectl** or any else received by API Server.
- Communicates with **etcd** to read and store cluster state.

**Controller Manager :** 
- **ReplicaSet Controller** (inside Controller Manager) detects that the desired number of Pods is not available. and it creates a replacement Pod through **API Server**.
- **Scheduler** notices this unscheduled Pod by watching the API Server.
- Kubelet starts its containers through the Container Runtime.

**Scheduler :**
- Scheduler selects a suitable Node based on different workloads and the available server resources on the nodes and assign a Pod to that Node through the API Server.

**etcd :** 
- Stores the Kubernetes cluster state. It's a key-value store.

**Virtual Network :**
- Responsible for communication between pods and services and nodes.

**Node :** 
- A machine in the cluster, can be a **VM** or **Physical machine**.It contains a 1 Pod or multiples of Pods.

**Pod :** 
- Smallest deploable unit in Kubernetes.
It Can contains **one or more containers** that share networking and storage.
- Pod is an abstraction layer over the container.
- Share a networking means for ex, If a Pod contains a 2 containers running inside it(With 8080 & 9090 Ports), then Pod can run on the IP(10.0.0.5) and both containers inside it could be accessible by the 10.0.0.5:8080 & 10.0.0.5:9090, and both can communicate using the localhost because both are in a same network namespace.
- Apart from that all the containers inside a same pod shared a same storage.
- And all related containers is easy to manage together.
- Each pod has a unique IP address and pods can communicate through that IP address.

- Apart from that If there is a 3 Order Service containers on same machine, each with port 8080.
- If all containers use the same host network, they will conflict because the same port can't be occupied by mulciples of an appon the same IP address. K8s solves this using Pods.

Pod         | Pod IP   | Application Port
------------|----------|-----------------
Order Pod 1 | 10.0.0.5 | 8080
Order Pod 2 | 10.0.0.6 | 8080
Order Pod 3 | 10.0.0.7 | 8080

- Usually, one application container per Pod is sufficient.
- But sometimes an application needs a helper container. This is called a Sidecar Container.

### Pause Container
- When K8s creates a Pod, the container runtime creates a Pause Container.
- Its job is to hold the Pod's network namespace.
- Other containers in that Pod join the same network namespace.

## Kubernetes Components

**Ingress :** 
- Behaves as same as **API gateway**.
- If someone from the outside world communicate with a running containers inside the pod, Ingress Controller provide that functionality. It's a single entry point for all the incoming traffic.
- Ingress Controller checks its routing rules.
- It identifies order-service as the destination.
- It forwards the request to the Kubernetes Service(**ClusterIP**).
- Service directs traffic to one of the matching pod.

```yaml
apiVersion: v1
kind: Ingress
metadata:
  name: myapp-ingress
spec:
  rules:
  - host: myapp.com
    http:
      paths:
      - path: /mypath1
        backend:
          serviceName: myapp-internal-service
          servicePort: 8080
      - path: /mypath2
        backend:
          serviceName: myapp-internal-service2
          servicePort: 8081
```

- `myapp.com` host forward the request to the internal service `myapp-internal-service` and that service forward a request to the pod as per the configuration of the Service.

- Into it, we can also configure a path with a different services.

- `serviceName` should be as same as `metadata: name` of the Service configuration.

## Configure TLS Certificate

- Use for HTTPS.

```yaml
apiVersion: v1
kind: Ingress
metadata: ...
spec:
  tls:
    - hosts: myapp.com
      secretName: myapp-secret-tls  # name of the secret
    rules: ...
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: myapp-secret-tls  # Referenced at Ingress secretName
data:
  tls.crt: base64 encoded cert
  tls.key: base64 encoded key
type: kubernetes.io/tls
```

## Configuration Flow

```text
kubectl
    ↓
API Server
    ↓
Ingress Controller learns routing rules
```

```text
Internet / Client
        ↓
External Load Balancer
        ↓
Ingress Controller
        ↓
Kubernetes Service
        ↓
Spring Boot Pod
```

**ConfigMap :** 
- Stores configuration data of a containerized application. 
- It allows you to decouple config from the application code. For ex, URL of the DB service.

**Secret :** 
- Used to store secret configuration data of containerized application. 
- It's base64 encoded.For example, DB service username & password.

**Volumes :** 
- K8s doesn't provide any data persistence. It works same as Docker volumes. 
- It attach a physical storage on a hard drive to your pod. And that could be on your local machine or on a remote storage.

**Deployment :** 
- Used to manage stateless application.
- An abstraction on top of the pods. We will not directly interact with the pods, we will interact with the deployment. Deployment config file contains the desired state of the application.
- Deployment doesn't manage the services which provides the  stateful application(data persistence app). for example, DB service.

**StatefulSet :** 
- Used to manage stateful application.
- For example, MongoDB.

**Working Porcedure :**
- Scheduler assigns your Spring Boot Pod to Worker Node 1.
- Kubelet on Worker node 1 receives that assignment and asks the Container Runtime to start the container.

**Kube proxy :** Forward the request from service to pods. It's a configuration of the network rules to route traffic coming to a Kubernetes Service to one of its matching pods.

**Service :** Stable entry point to Pods. Request comes to Service and based on Kube Proxy, it forwards the request to the running pod.

## 4 Types of Services

## 1. Cluster IP - Internal communication
Suppose you have three Payment Service Pods:
- Pod 1: 10.1.0.5
- Pod 2: 10.1.0.6
- Pod 3: 10.1.0.7

Your Kubernetes Service (payment-service) provides:
- ClusterIP: 10.96.0.10
- DNS: payment-service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payment-service

spec:
  type: ClusterIP
  selector:
    app: payment-service

  ports:
    - port: 80          -> Service port
      targetPort: 8080  -> Payment container port
```

When the Order Service calls: 
http://payment-service:80/payment

Kubernetes networking directs the request to one of the three matching Pods.

## 2. NodePort - External communication

NodePort **exposes your application through a port on every Kubernetes node**.

To access the application, user needs to know the **Node IP** and **NodePort**.

Suppose you have three Payment Service Pods:
- Pod 1: 10.1.0.5
- Pod 2: 10.1.0.6
- Pod 3: 10.1.0.7

Your Kubernetes Service (order-service) provides:
- NodePort: 30080
- Node 1: 192.168.1.10
- Node 2: 192.168.1.11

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
    - port: 80          # Kubernetes NodePort Service port
      targetPort: 8080  # Application port inside Pod (Same as ContainerPort inside the kind: Deployment)
      nodePort: 30080   # Port exposed on Kubernetes Nodes
```

Order Service can access your Payment Service using:
http://192.168.1.10:30080/payment

or

http://192.168.1.11:30080/payment

Kubernetes networking routes the request to one of the three matching Payment Service Pods.

## LoadBalancer

- Kubernetes processes your Service configuration.
- Its cloud integration requests an external Load Balancer from AWS.
- AWS creates a Load Balancer and gives it a public address, for example 52.10.20.30.

Now a user opens:
http://52.10.20.30/orders/101

The request travels like this:

```text
1.External Client
(Browser sends request to 52.10.20.30)
        ↓
2. AWS Load Balancer
(Receives external traffic and forwards it into the cluster)
        ↓
3. Kubernetes Service
(Routes traffic to a matching Order Service Pod)
        ↓
4. One Order Service Pod
(Processes /orders/101 and returns the response)
```

**AWS Load Balancer :** Makes your application accessible from outside the Kubernetes cluster.

**Kubernetes Service :** Provides a stable internal endpoint and connects traffic to the matching Pods.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service
spec:
  selector:
    app: order-service
  type: LoadBalancer
  ports:
    - protocol: TCP
      port: 80          # Kubernetes LoadBalancer Service port
      targetPort: 8080  # Application port inside Pod
      nodePort: 30080   # Port exposed on Kubernetes Nodes
```

It goes from External Client → AWS Load Balancer (30080) → Kubernetes Service (80) → One of the matching Pods (8080).

## ExternalName

Use to request a service from cluster to outside service.

Suppose External Payment Gateway has `payments.example.com`

Normally, your Spring Boot Payment Service would call:
https://payments.example.com

Instead, you can create a Kubernetes Service of type ExternalName.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-payment
spec:
  type: ExternalName
  externalName: payments.example.com
```

Now your application can access the external Payment Gateway using:
http://external-payment

Kubernetes DNS resolves external-payment to payments.example.com.

**Note :**
- ClusterIP → Internal access to Pods.
- NodePort → External access through Node IP + port.
- LoadBalancer → External access through a cloud Load Balancer.
- ExternalName → DNS alias for an external service.

# Benefits of Kubernetes

**High Availability :**

**Scalability :**

**Disaster Recovery :**

# Kubernetes YAML File

`apiVersion` : Which Kubernetes API version to use.

`kind` : The **type of component**. For example, **Deployment**, **Service**, **Pod**, etc.

`Metadata` : Contains **name of the component**.

`Specification` : 
- Contains the **Desired state of the component**.
- API Server receives the configuration and stores this desired state in **etcd**.

`template` contains `metadata` & `spec` of the pod.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels: 
    app: nginx  # Label of the Deployment component (Use to Identify and organize Deployments)
spec:
  replicas: 2
  selector: 
    matchLabels:
      app: nginx        # This tells Deployment, it needs to manage a pod with label nginx
  template:
    metadata:
      labels:
        app: nginx      # Assigns the label to every Pod created by the Deployment.
    spec:
      containers:
      - name: nginx
        image: nginx:1.16
        ports:
        - containerPort: 80 # Port on which container actually listen
```

- `kind: Service` creates a stable network endpoint to access Pods. because Pods are temporary, when it gets recreated, it's IP address can change.

- Below This part of the Service tells, Find all Pods having the label `app: nginx` and forward traffic to them.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service # DNS name of the Service
# This part: Start
spec:
  selector:
    app: nginx  # Service needs to forward a traffic to the pod with label nginx
# This part: End
  ports:
    - protocol: TCP
      port: 8080
      targetPort: 80
```

### Working Procedure:
- Client sends a request to `nginx-service:8080`.
- Service receives traffic on port 8080.
- K8s has 3 Nginx Pods, all listening on port 80.
- Service forwards traffic to `targetPort: 80`.
- Kubernetes distributes traffic among the matching healthy Pods.

**Status :** 
- **Controller Manager**, **Kubelet** observe the actual state.
- They report updates to the **API Server**.
- API Server updates the actual state in **etcd**.
- K8s compare it with the Specifiation and check is Actual state and Desired state is equal or not, If not then K8s make it upto the desired state.

## Connecting Components

Labels & Selectors & Ports

`Metadata` contains the `label` `app: nginx`

`spec` contains the `selector` `app: nginx`

# Namespaces

- Organize resources in namespace.

- Virtual cluster inside a Kubernetes cluster.

- K8s contains many default namespaces.

- Resource you create are located in the `default` namespace unless you specify a different namespace.

- Resource like **Volume** & **Node** can't be created on the Namespace, it lives globally in cluser.

- Command to create a namespace

```text
kubectl create namespace my-namespace
```

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-configmap
  namespace: my-namespace # This ConfigMap resource will be inside the my-namespace
data:
  db_url: mysql-service.database
```

**Use case :** 
- Logically group resource inside the cluster.
- If 2 teams working on same K8s cluster, and If both teams deploy a same Deployment with a same name, then it could be conflcited and first teams configuration on that Deployment got vanished, so both teams can Deploy it on their own namespace.
- Resource Sharing beween 2 environments. 2 Environments can share the same K8s cluster.
- Grant an access of the K8s Cluster to their respective teams. So each team can work on their isolated environment.


# Helm

- Helm is a Package Manager for Kubernetes.
- It helps you easily manage applications in Kubernetes without manually managing multiple YAML files.

Without Helm:

```yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f configmap.yaml
```

You manually apply multiple YAML files.

Managing all these files manually becomes difficult, especially when deploying multiple applications or environments.

Helm solves this problem using Helm Charts.

## Helm Chart

Helm Chart = **Kubernetes YAML templates** + **configuration values**.

- Create your own Helm Charts.
- Push them to Helm Repository.
- Download and use existing Helm charts so we can reuse that configuration.

Directory Structure:

```
myChart/      → Name of Chart
  Chart.yaml  → Meta info about chart (Name, Version, Description)
  values.yaml → Values for the template files
  charts/     → Chart Dependency
  templates/  → Template files are stored
```

```yaml
helm install <chartName>
```

Template files will be filled with values and creates the resources using the generated YAML.


## Templaing engine.

Helm use as a templating engine.

Suppose you have three environments:
- Development
- Testing
- Production

Your Kubernetes Deployment YAML is mostly the same, but image versions, replica counts, and resource limits differ.

Instead of maintaining three separate YAML files, Helm lets you create one template and provide different values.

Example:

deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Values.appName }}
spec:
  replicas: {{ .Values.replicaCount }}
```

values.yaml

```yaml
appName: order-service
replicaCount: 3
```

Generated YAML file

```yaml
metadata:
  name: order-service
spec:
  replicas: 3
```



























---
---
---




## Commands

`kubectl get nodes` : machines available to the cluster.

`kubectl get namespace` : namespaces available to the cluster.

`kubectl get deployments -A` : Deployments across all namespaces

`kubectl get pods -A` : Pods across all namespaces

## Docker Image vs Container vs Pods

**Docker Image :** A packaged template contains application code, libraries, dependencies, and instructions to run the application.

**Container :** A running instance of a Docker image.

**Pod :** The smallest deployable unit in Kubernetes. Can contains one or more containers that share networking and storage.

`kubectl create deployment nginx --image=nginx`

    Docker image = nginx
    Container = Runs the Nginx process
    Pod = Hosts the container
    Deployment = Manages the desired number of pods

# Control Plane, Worker Nodes & Node Roles

**Node :** A machine in the cluster, can be a **VM** or **physical machine**.

**Control Plane :** Makes decisions and manages the cluster's desired state.

**Worker Node :** Runs the pods.

In our local cluster, A single node can be both a control plane and a worker node.

But in production, control plane and worker nodes are usually separated for isolation and scalability.

# Kubectl, API Server, Scheduler, Controller Manager, and etcd

**Kubectl :** The command-line tool to interact with the Kubernetes cluster.

**API Server :** Validates the request and updates the cluster state in etcd.

**Scheduler :** Assigns pods to nodes based on resource availability and constraints.

**Controller Manager :** Keeps the actual state of the cluster aligned with the desired state.

**etcd :** Stores the Kubernetes cluster state.

# Kubelet, Container Runtime, and kube-proxy

**Kubelet :** An agent that runs on each node and ensures that containers are running in a pod.

**Container Runtime :** Pulls images. create, start, and stop containers.

**kube-proxy :** Maintains network rules on nodes and enables communication between pods and services.

## Complete Example

```
kubectl create deployment nginx-demo --image=nginx
```

1. kubectl sends the Deployment request to the API Server.

2. API Server validates the request and stores the accepted state in etcd.

3. Deployment controller notices the new Deployment and creates a ReplicaSet.

4. ReplicaSet controller creates a Pod to satisfy the requested replica count.

5. Scheduler assigns that Pod to an eligible node.

6. Kubelet on that node notices the assigned Pod and coordinates its startup.

7. Container runtime pulls the Nginx image if needed and starts the container.

8. Kubelet reports status, which Kubernetes exposes through the API Server.

# Contexts and Namespaces

**Context :** A context is a cluster, user, and namespace combination. It allows you to switch between different clusters and namespaces easily.

**Namespace :** A virtual cluster within a Kubernetes cluster.

# Labels, Selectors, and Annotations

**Labels :** Key-value pairs attached to resources. Used for grouping and selecting resources.

