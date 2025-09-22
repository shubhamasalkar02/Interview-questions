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

## 4. What is Docker Architecture?

Docker follows a client-server model:

- Docker Client (docker): The primary interface for users to interact with Docker. It sends commands (e.g., docker run) to the Docker daemon.

- Docker Daemon (dockerd): Runs in the background, listens for API requests, and manages Docker objects like containers, images, networks, and volumes.

- Docker Registry: A storage system for Docker images. Docker Hub is the default public registry; you can also use private registries.

- Docker Objects: Components such as images, containers, networks, and volumes that Docker manages.

This architecture allows for efficient container management and scalability across different environments.

---

## 5. What is Docker Daemon?
**Answer:**  
The Docker Daemon (`dockerd`) runs on the host machine and manages Docker objects like containers, images, networks, and volumes. It listens to Docker API requests.

---

## 6. What is a Docker Registry?
**Answer:**  
A Registry is a storage and distribution system for Docker images.  
- **Public:** Docker Hub.  
- **Private:** Company-specific registries.  
It lets you push and pull images.

---

## 7. What are Docker Objects?
**Answer:**  
Docker Objects are building blocks of Docker:  
- **Images** → Blueprints for containers.  
- **Containers** → Running instances of images.  
- **Networks** → For container communication.  
- **Volumes** → For persistent storage.

---

## 8. What is a Docker Image?
**Answer:**  
A Docker Image is a **read-only template** used to create containers.  
It contains the application code, libraries, and dependencies defined in the Dockerfile.

---

## 9. How do you make a Container Public in Docker?
**Answer:**  
1. Tag your image:  
   ```bash
   docker tag myapp username/myapp:latest
