# Docker Containers — Deep Dive (Short Notes)

## What is a Container?
A container is **not** a VM or a mini-OS.  
It is simply a **Linux process** running with isolation.

Container =  
- Linux process  
- Temporary root filesystem  
- Isolation via kernel features

---

## Why Containers Are Ephemeral
Containers are **stateless by design**.

Key points:
- Image layers are read-only
- Container gets a writable layer
- Writable layer exists only while container runs

If the main process exits:
- Container stops
- Writable layer is deleted
- Container disappears

---

## Container = Just a Process
When you run:
```bash
docker run nginx

Docker:

    Does NOT start a VM

    Starts a Linux process on the host

    Applies isolation before running it

That nginx process is the container.
Pseudo-Isolation (Important)

Containers are not fully isolated like VMs.

Facts:

    All containers share the same host kernel

    Container processes appear in ps -ef

    Root inside container ≠ real root on host

    Kernel vulnerabilities can allow escape

So:

    Containers ≠ VMs

    Containers = processes with isolation

How Docker Runs a Container

Modern runtime flow:

docker → containerd → containerd-shim → runc → your app

containerd

    Long-running daemon

    Manages images and containers

containerd-shim

    One per container

    Parent of container process

    Keeps container alive if containerd restarts

runc

    Low-level runtime

    Creates namespaces and cgroups

    Starts the container process

Process Tree View

On the host:

```
containerd
└── containerd-shim
    └── nginx   ← container
```

Inside the container:

- `nginx` sees itself as PID 1
- On host, it's just another PID

---

## PID 1 Rule

The container lifecycle = lifecycle of PID 1.

If PID 1 exits:

    Container stops

    Resources cleaned up

    Writable layer deleted

Examples:

    nginx exits → container exits

    python app.py ends → container exits

    sleep 5 finishes → container exits

Why Containers Feel Isolated

Because of Linux namespaces.

Namespaces give each container its own view of:

- Processes (PID)
- Network (NET)
- Filesystem (MOUNT)
- Hostname (UTS)
- Shared memory (IPC)
- Users (USER)

It feels like a machine, but it isn't one.

---

## Key Namespaces (Short)
PID Namespace

    Container sees its process as PID 1

    Host sees real PID

Network Namespace

    Own IP, routing table, interfaces

    Host only sees veth pair

Mount Namespace

    Own root filesystem (/)

    Uses OverlayFS + chroot

UTS Namespace

    Own hostname

IPC Namespace

    Own shared memory & semaphores

User Namespace

    Root inside container maps to non-root on host

Cgroups — Resource Control

Namespaces isolate visibility.
Cgroups control resources.

Cgroups limit:

    CPU

    Memory

    Disk I/O

    Number of processes

Example:

    Limit container to 256MB RAM

    Limit CPU to 0.5 core

Why Containers Start Fast

Because:

    No kernel boot

    No BIOS

    No virtual hardware

    No guest OS

Container start = start a process
Startup time ≈ milliseconds
Why Containers Are Lightweight

Containers share:

- Host kernel
- CPU scheduler
- Memory management
- OS components

Only isolation layers are added.

---

## Why Containers Fail Easily

A container expects one main process.

If it dies:

- Container dies

Solutions:

- Use one main process per container
- Or use a process manager (advanced cases)

---

## VM vs Container (Core Difference)

**Virtual Machine**

- Has its own kernel
- Runs a full OS
- Heavy and slow

**Container**

- Shares host kernel
- Runs as a process
- Lightweight and fast

Docker runs processes, not OSes.

---

## Summary (Exam-Ready)

    Container = process + isolation

    Runs on host OS, not a VM

    Uses namespaces for isolation

    Uses cgroups for limits

    PID 1 controls container life

    Writable layer is temporary

    Containers are ephemeral

    Isolation is pseudo, not absolute

    Fast startup, low overhead

    Kernel is shared