# Docker – Complete Introduction (Short Notes)

## What is Docker?
Docker is an open-source platform used to build, package, ship, and run applications in containers.  
A container is a lightweight, standalone package that includes code, runtime, libraries, and config.  
Docker ensures applications run the same everywhere.

---

## Why Docker?

### Before Docker
Applications were installed directly on the OS.  
Dependency conflicts were common.  
Deploying to another machine required manual setup again.

### With Docker
Each application runs in its own isolated container.  
All dependencies are bundled inside the container.  
Apps become portable, consistent, and easy to manage.

---

## Core Docker Concepts

### Image
A read-only blueprint used to create containers.  
Images are built from Dockerfiles.

### Container
A running instance of an image.  
Containers can be started, stopped, and deleted.

### Dockerfile
A text file with instructions to build an image.  
Each instruction adds a layer.

### Docker Engine
The runtime that builds and runs containers.

### Docker Hub
Public registry for Docker images.

### Docker Compose
Tool for running multi-container apps using a YAML file.

---

## Docker Architecture
Docker follows a client–server model.

- Docker CLI sends commands
- Docker Daemon executes them
- Containers run on the host OS

The daemon handles building, pulling, and running images.

---

## Installing Docker (Linux)

Using convenience script:
```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

Or via package manager:

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
```

Verify:

```bash
docker --version
docker run hello-world
```

---

## Basic Docker Commands

- `docker --version` → check Docker version
- `docker run hello-world` → test setup
- `docker ps` → running containers
- `docker ps -a` → all containers
- `docker images` → list images
- `docker pull nginx` → download image
- `docker run -it ubuntu bash` → interactive container
- `docker stop <id>` → stop container
- `docker rm <id>` → remove container
- `docker rmi <id>` → remove image

---

Docker Images

A Docker image is a layered, read-only template.
It contains everything required to run an application.

Images include:

- Base OS
- Dependencies
- Application code
- Metadata

---

## Image Layers

Docker images are built using layers.
Each `RUN`, `COPY`, or `ADD` instruction creates a new layer.

Example:

- Base OS layer (ubuntu)
- Package install layer
- App files layer
- CMD/ENTRYPOINT metadata

Layers are stacked using a Union File System.

---

## Containers and Writable Layer

When a container starts:

- Image layers remain read-only
- A writable layer is added on top

All runtime changes happen in the writable layer.
Deleting the container removes this layer.

---

## Union File System

Docker uses UnionFS (overlay2 by default).
Multiple layers are merged into a single view.

If a file is modified:

- It is copied to the writable layer
- Changes do not affect the original image

This uses a copy-on-write mechanism.

---

## Where Docker Stores Images (Linux)

Docker data is stored under:

```
/var/lib/docker/
```

Images and layers are mainly inside:

```
/var/lib/docker/overlay2/
```

Each layer has:

- `diff` → filesystem changes
- `lower` → parent layers
- `work` → temporary data

---

## Inspecting Image Layers

View image layers:

```bash
docker history <image_name>
```

Inspect layer digests:

```bash
docker image inspect <image>
```

Each history entry represents one layer.

---

## Layer Caching & Reuse

Docker uses SHA256 hashes for layers.
If layers already exist, Docker reuses them.

Benefits:

- Faster builds
- Less disk usage
- Efficient image sharing

---

## Key Takeaways

- Docker packages apps with all dependencies
- Images are layered and reusable
- Containers are lightweight and isolated
- Docker improves consistency, portability, and deployment speed