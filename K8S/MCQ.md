# K8S Q&A

## 1. What is kubernetes?
Kubernetes is an open-source platform to manage containerized applications

---

## 2. Why you need Kubernetes and what it can do?
1. Service discovery and load balancing 
- Kubernetes can expose a container using the DNS name or using their own IP address.
- If traffic to a container is high, Kubernetes is able to load balance and distribute the network traffic so that the deployment is stable.

2. Storage orchestration
- Kubernetes can automatically attach storage (local or cloud) to containers, so apps can use data storage easily.

3. Automated rollouts and rollbacks
- Roll-Update: Container can change the actual state to the desired state at a controlled rate.
- Roll-backs: Shift version back version from update version.

4. Automatic bin packing
- Automatic bin packing in Kubernetes is the process of efficiently placing containerized tasks (pods) onto a cluster of nodes. The goal is to optimize resource utilization, such as CPU and memory, by intelligently fitting the "bins" (pods) into the "containers" (nodes).

5.Self-healing
- Kubernetes restarts containers that fail, replaces containers, kills containers that don't respond to your user-defined health check, and doesn't advertise them to clients until they are ready to serve.

6. Horizontal scaling
- Scale your application up and down with a simple command, with a UI, or automatically based on CPU usage.

---

## 3.  
