# Linux Class Notes – AWS & Linux Fundamentals

## AWS Fundamentals

### AWS Regions
An AWS Region is a geographically isolated area with multiple Availability Zones.  
Regions are independent and provide fault tolerance, data sovereignty, and low latency.  

Example:
- us-east-1 (N. Virginia)
- ap-south-1 (Mumbai)

Each region has its own resources like EC2, RDS, and S3.

---

### Availability Zones (AZs)
Each region contains multiple AZs, usually 2–6.  
An AZ is a physically separate data center with low-latency connectivity.  

Example:
- ap-south-1a
- ap-south-1b
- ap-south-1c

Using multiple AZs improves availability.

---

### VPC (Virtual Private Cloud)
A VPC is an isolated virtual network inside a region.  
You can create multiple VPCs per region.

A VPC allows you to define:
- IP ranges (CIDR)
- Subnets
- Route tables
- Internet Gateways
- Security Groups and NACLs

---

### Subnets
A subnet is a smaller network inside a VPC.  
Each subnet belongs to exactly one AZ.  
Subnets are commonly divided into public and private.

Best practices:
- Use multiple AZs
- Separate public and private subnets
- Use NAT Gateway for private subnets
- Plan CIDR ranges carefully
- Tag subnets clearly

---

## EC2 Instance Configuration Fields

### Name & Tags
Name is a tag used to identify the instance.  
Additional tags help with organization, cost tracking, and automation.

---

### AMI (Amazon Machine Image)
AMI defines the OS and preinstalled software.  
Examples include Amazon Linux, Ubuntu, and Windows.  
Free Tier users should choose Free Tier eligible AMIs.

---

### Instance Type
Defines CPU, memory, and network performance.  
Examples: t3.micro, m5.large.  
Choose based on workload type.

---

### Key Pair
Used for secure login via SSH or RDP.  
Without a key pair, access may not be possible.

---

### Network Settings
Defines where the instance is launched.

Includes:
- VPC and Subnet
- Public IP assignment
- Security Groups
- Network interfaces

Subnet type determines internet access.

---

### Storage
Defines root and additional EBS volumes.

Options include:
- Volume type (gp3, io2, etc.)
- Size and performance
- Delete on termination
- Encryption settings

---

### Advanced Details
Used mainly for production setups.

Includes:
- IAM instance profile
- Shutdown behavior
- Termination protection
- CloudWatch monitoring
- Placement groups
- User data scripts
- Metadata and security options

---

## Linux Fundamentals

### What is Linux?
Linux is an open-source operating system widely used in servers, cloud, and DevOps.  
It is stable, secure, and highly customizable.

---

### Linux Architecture

#### Kernel
The kernel manages CPU, memory, devices, and filesystems.  
It handles process scheduling, networking, and security.

#### Shell
The shell is a command-line interface to interact with the kernel.  
Common shells include bash, zsh, and sh.

Learning shell commands helps with automation and debugging.

---

## Basic Linux Commands
Used for navigation and file creation.

Commands:
- pwd – show current directory
- cd – change directory
- mkdir – create directory
- rmdir – remove empty directory
- touch – create empty file
- cat – view file content
- echo – print or write text
- history – show command history

---

## File Management Commands
Used to manage files and directories.

Commands:
- ls – list files
- cp – copy files
- mv – move or rename files
- rm – delete files or directories
- find – search files
- du – directory size
- df – disk usage

Use rm carefully, no recycle bin.

---

## Process Management
Processes are running programs.

Commands:
- ps – list processes
- top – real-time process view
- htop – enhanced top
- kill – terminate process
- jobs – list background jobs
- bg / fg – manage background and foreground jobs

---

## Permissions & Ownership
Used to control access to files.

Commands:
- chmod – change permissions
- chown – change owner
- chgrp – change group

Example:
- chmod 755 script.sh
- chown user:group file.sh
