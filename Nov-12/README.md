# Docker Images & Dockerfile — Short Notes

## What is a Docker Image?
A Docker image is more than a blueprint.  
It is a **read-only, layered filesystem** built from a Dockerfile.  

When you run an image:
- Docker creates a container
- A writable layer is added on top
- The image layers remain unchanged

Containers are running instances of images.

---

## Dockerfile Basics
A Dockerfile is a recipe that defines how an image is built.  
Each instruction creates a new image layer.

Minimal example:
```Dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["python", "app.py"]

FROM — Base Image

Defines the starting image.

Syntax:

FROM image:tag

Examples:

    ubuntu:22.04

    python:3.12-slim

    node:20-alpine

Best practices:

    Use lightweight images (-slim, -alpine)

    Always pin versions

    Use scratch for minimal binaries

RUN — Build-time Commands

Executes commands during image build.
Creates a new layer each time.

Examples:

```dockerfile
RUN apt-get update && apt-get install -y curl
RUN pip install flask
```

Best practices:

- Combine commands to reduce layers
- Clean package caches
- Prefer multi-stage builds

---

## CMD — Default Runtime Command

Defines what runs when the container starts.

Syntax:

```dockerfile
CMD ["executable", "arg1"]
```

Notes:

- Can be overridden at runtime
- Only one CMD is effective
- Use exec (JSON) form

---

## ENTRYPOINT — Fixed Main Command

Defines the main application.

Example:

```dockerfile
ENTRYPOINT ["python", "app.py"]
```

Arguments passed at runtime are appended automatically.

Best practice:

- ENTRYPOINT → executable
- CMD → default arguments

---

## ENTRYPOINT + CMD Together

Used for flexibility.

Example:

```dockerfile
ENTRYPOINT ["echo"]
CMD ["Hello"]
```

Concept:

- ENTRYPOINT = fixed command
- CMD = default parameters

---

## COPY vs ADD
COPY

Simple and predictable file copy.

COPY . /app

Best practice:

    Prefer COPY for local files

ADD

Supports:

    Remote URLs

    Auto-extract tar files

Use only when those features are required.
ENV — Environment Variables

Used to define environment variables inside the image.

Example:

```dockerfile
ENV PORT=8080
```

Best practices:

- Use ENV for static config
- Use `docker run -e` for dynamic values

---

## Real-World Flask Image (Summary)

Key steps:

    Use slim base image

    Copy dependency files early

    Install dependencies

    Copy app code

    Expose port

    Use ENTRYPOINT + CMD

Build & run:

docker build -t flask-app .
docker run -p 8080:8080 flask-app

Docker Image Best Practices

    Use minimal base images

    Combine RUN instructions

    Leverage build cache

    Remove temp files

    Avoid running as root

    Scan images for vulnerabilities

    Never hardcode secrets

    Pin image versions

    Use multi-stage builds

    Add HEALTHCHECK where needed

Secure Image Example (Concept)

    Non-root user

    Cached dependency install

    Minimal image size

Benefits:

    Better security

    Smaller images

    Faster builds

Inspecting Docker Images

- `docker history image` → view layers
- `docker inspect image` → metadata
- `docker scan image` → vulnerability scan
- `trivy image image` → deep security scan

---

## Build Command Reminder

```bash
docker build -t <lowercase-image-name> -f Dockerfile .
```

---

## Key Takeaways

Docker images are layered and immutable.
Dockerfiles define image structure step by step.
Good Dockerfiles are small, secure, and reproducible.