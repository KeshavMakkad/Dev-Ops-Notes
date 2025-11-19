# Docker Volumes — Complete Deep Dive (Short Notes)

## Why Do We Need Volumes?
Containers are **ephemeral** by nature.  
They use a union filesystem with:
- Read-only image layers
- A temporary writable layer

When a container is **removed**, the writable layer is destroyed.  
Any data stored inside the container is lost.

To persist data beyond container lifecycle, we use:
- Volumes
- Bind mounts

Note:
- Stopping a container keeps data
- Removing a container deletes writable layer

---

## Types of Docker Storage
Docker supports four storage types:
1. Anonymous Volume
2. Named Volume
3. Bind Mount
4. tmpfs Mount

---

## Anonymous Volume
Created automatically by Docker.  
Docker assigns a random name.

Characteristics:
- No user-defined name
- Managed by Docker
- Deleted only when container is removed with `--rm`

Example:
```bash
docker run -d -v /data nginx
```

Use cases:

- Short-lived containers
- Temporary storage

---

## Named Volume

Explicitly created and named by the user.
Managed fully by Docker.

Characteristics:

- Persists even after container deletion
- Stored under Docker volume directory
- Recommended for production

Example:

```bash
docker volume create mydata
docker run -d -v mydata:/var/lib/mysql mysql:8
```

Use cases:

- Databases
- File uploads
- Persistent application data

---

## Bind Mount

Maps a host directory directly into the container.

Characteristics:

- Host controls the data
- Changes reflect instantly
- Requires absolute path
- Not managed by Docker

Example:

```bash
docker run -d -v $(pwd)/site:/usr/share/nginx/html nginx
```

Use cases:

- Local development
- Live code reload
- Logs and config files
- Secrets and certificates

---

## tmpfs Mount

Mounts a directory into RAM.

Characteristics:

- Extremely fast
- Data is not written to disk
- Data disappears when container stops

Example:

```bash
docker run -d --tmpfs /cache nginx
```

Use cases:

- Sensitive data
- Temporary caches
- High-speed storage

---

## Volume Comparison
Type	Persistent	Stored Where	Best For
Anonymous	Yes	Docker volumes directory	Temporary storage
Named	Yes	Docker volumes directory	Databases
Bind Mount	Yes	Host filesystem	Development
tmpfs	No	RAM	Secure temp data

---

## Where Docker Stores Volumes

Default Docker volume path:

```
/var/lib/docker/volumes/
```

Named volumes data lives inside:

```
/var/lib/docker/volumes/<volume_name>/_data/
```

Notes:

- Docker manages permissions and metadata
- Bind mounts are NOT stored here

---

## Real-World Usage
Named Volumes

    MySQL, PostgreSQL, MongoDB

    Redis persistence

    Media and uploads

Bind Mounts

    Local dev environments

    Config injection

    Host log collection

tmpfs

    Secrets

    Build caches

    Temporary runtime data

Anonymous Volumes

    Test containers

    Disposable workloads

Key Takeaways

- Containers are stateless by default
- Volumes provide persistence
- Named volumes are best for production
- Bind mounts are best for development
- tmpfs is fast but non-persistent
- Docker volumes live under `/var/lib/docker/volumes`