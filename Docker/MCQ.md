# Docker Q&A

## 1. What is Docker?
Docker is a containerization platform that allows applications to run consistently across different environments by packaging them with their dependencies.

---

## 2. Why do we use Docker?  
Problem due to:
- Mismatch of versions.
- Environmental issues.

There to solve this problem we use docker

- Fast, consistent delivery of your applications.
- Responsive deployment and scaling.
- Running more workloads on the same hardware.

---

## 3. What is Docker Workflow?

<img width="540" height="281" alt="Workflow docker drawio" src="https://github.com/user-attachments/assets/506c801d-a2bd-44db-9078-1ce6cf086b26" />


- In Docker workflow, we write code, create an image using a Dockerfile, run it as a container, and optionally push it to a registry for deployment and scaling.
  
#### $${\color{blue}\textbf {Docker file}}$$
- Text file that contains set of instructions for building docker image.

#### $${\color{blue}\textbf {Container}}$$
- Containers are instances of Docker images that can be started, stopped, and managed independently.
- Container is relatively well isolated from other containers and its host machine.

---

## 4. What is a Container?
A container is a lightweight, runnable instance of a Docker image that packages an application and its dependencies. It is isolated from other containers and the host, but can be connected to networks and storage. When deleted, its non-persistent state is lost. 


---

## 5. What is Docker Architecture?

<img width="1233" height="651" alt="image" src="https://github.com/user-attachments/assets/3c133cb7-a0e8-4cb2-81d6-e514b55780f3" />


Docker follows a client-server model:

- Docker Client (docker): The primary interface for users to interact with Docker. It sends commands (e.g., docker run) to the Docker daemon.

- Docker Daemon (dockerd): Runs in the background, listens for API requests, and manages Docker objects like containers, images, networks, and volumes.

- Docker Registry: A storage system for Docker images. Docker Hub is the default public registry; you can also use private registries.

- Docker Objects: Components such as images, containers, networks, and volumes that Docker manages.

This architecture allows for efficient container management and scalability across different environments.

---

## 6. What is Docker Daemon?
Docker Daemon is the background service that handles container creation, management, and communication with other daemons.
  
---

## 7. What is a Docker Registry?
A Docker registry stores Docker images. Docker Hub is a public registry that anyone can use, and Docker looks for images on Docker Hub by default. You can even run your own private registry
  
---

## 8. What are Docker Objects?
When you use Docker, you are creating and using images, containers, networks, volumes, plugins, and other objects.
- Images → Read-only templates used to create containers.
- Containers → Running instances of images.
- Volumes → Persistent storage for containers.
- Networks → Enable communication between containers.
  
---

## 9. What is a Docker Image?
- An image is a read-only template with instructions for creating a Docker container.
- An image is based on another image, with some additional customization.

---

## 10. How do you make a Container Public in Docker?
Container ip should map with instance ip to make container public.

---

## 11. What is Container Networking in Docker?
Container networking allows containers to communicate with each other, with the host, and with external networks. It provides isolation and control over how data flows between containers.

---

## 12. What are Network Drivers in Docker?
Docker provides several network drivers to manage container communication:
- bridge: Default driver for standalone containers on a single host. Containers on the same bridge network can communicate with each other.
- host: Removes network isolation between the container and the Docker host, allowing the container to share the host’s network namespace.
- overlay: Creates a distributed network among multiple Docker daemons, enabling containers on different hosts to communicate. Commonly used in Docker Swarm for multi-host networking.
- macvlan: Assigns a MAC address to a container, making it appear as a physical device on the network. Useful for legacy applications requiring direct network access.
- none: Disables all networking for the container, providing complete isolation. Only the loopback interface is available.


---

## 13. What are Storage Mount Options in Docker?
Docker provides volumes for persistent data, bind mounts for sharing host files, and tmpfs mounts for temporary in-memory storage

#### 1. Volumes

* Managed by Docker, stored in Docker's storage directory.
* Persist data beyond container lifecycle.


#### 2. Bind Mounts

* Mounts host file or directory into container.
* Reflects changes immediately.


#### 3. tmpfs Mounts

* Stores files in host memory (temporary).
* Data lost on container stop.


---

## 14. What is Docker Volume?
Volumes are persistent data stores for containers, created and managed by Docker.

When you create a volume, it's stored within a directory on the Docker host.

Volumes are mounted into multiple containers simultaneously.

---

## 15. What is Dockerfile?
A Dockerfile is a text-based document that's used to create a container image. It provides instructions to the image builder on the commands to run, files to copy, startup command, and more

---

## 16. How do Docker client and daemon communicate? Which API is used?
The Docker client communicates with the Docker daemon using a **REST API** over **UNIX sockets** or **network interfaces** (TCP).

---

## 17. What is dockerd?
`dockerd` is the **Docker daemon**. It listens for Docker API requests and manages Docker objects like images, containers, networks, and volumes.

---

## 18. Which language is Docker written in?
Docker is mainly written in the **Go programming language (Golang)**.

---

## 19. Which technology does Docker use to provide isolated workspace containers?
Docker uses **Linux kernel features** like:
- **Namespaces** → for process and resource isolation  
- **Control Groups (cgroups)** → for resource allocation (CPU, memory, etc.)  
- **Union File Systems (UnionFS)** → for image layering  

---

## 20. What is environment in Docker?
In Docker, **environment** refers to **environment variables** set inside a container using the `-e` flag or in Dockerfile with `ENV`.  
They are used to configure applications without modifying code.

---

## 21. What is the difference between Container and VM?
| Feature       | Container                          | Virtual Machine                |
|---------------|------------------------------------|--------------------------------|
| Isolation     | OS-level isolation                 | Hardware-level isolation       |
| Performance   | Lightweight, faster startup        | Heavy, slower startup          |
| Resource use  | Shares host kernel                 | Requires separate OS per VM    |
| Size          | MBs                                | GBs                            |

---

## 22. What are the principles of Docker images?
1. Images are **layered** (each instruction adds a layer).  
2. Images are **immutable**.  
3. Images are **portable** across environments.  
4. Built from **Dockerfile instructions**.  

---

## 23. Command to list image layers
```
docker history <image_name>
```

---
