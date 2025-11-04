# Shell Scripting – Short Notes

## Hello World Script
A basic shell script starts with a shebang and executes commands line by line.

Example:
- #!/bin/bash tells the system to use Bash
- echo prints output to the terminal

---

## Shebang (#!)
The shebang defines which interpreter runs the script.

Common options:
- #!/bin/bash → Full-featured Bash scripting
- #!/bin/sh → POSIX-compliant, lightweight shell
- #!/usr/bin/env bash → Portable Bash lookup via PATH
- #!/bin/zsh → Z shell scripting
- #!/usr/bin/python3 → Python scripts

---

## Running Shell Scripts
- sh script.sh → runs using sh (not Bash-specific)
- ./script.sh → runs using the shebang interpreter

Bash-specific features require:
- chmod +x script.sh
- ./script.sh

---

## Basic Shell Scripts (Examples)

### Date & Time
Prints current date and time using date command.

### Disk Usage
Uses df -h to show disk usage in human-readable format.

### List Files
Uses ls -l to list files with permissions and details.

### File Check
Checks if a file exists using -f inside if condition.

### Add Numbers
Uses arithmetic expansion $((a + b)) for calculations.

### System Uptime
Uses uptime -p to show readable uptime.

### Check User
Uses id command to verify if a user exists.

### Backup Directory
Uses tar with timestamped filenames for backups.

### Internet Check
Uses ping to test network connectivity.

---

## Variables & Parameter Expansion
Variables are accessed using ${var} syntax.

Examples:
- ${str} → value of variable
- ${#str} → length of string

---

## Case Conversion (Bash-only)
Requires Bash 4+.

- ${var^} → capitalize first letter
- ${var^^} → uppercase entire string
- ${var,} → lowercase first letter
- ${var,,} → lowercase entire string

Note: These do NOT work with /bin/sh.

---

## String Operations

### Uppercase / Lowercase
Uses Bash parameter expansion.

### Reverse String
Uses rev command via pipeline.

### Compare Strings
Uses [[ "$a" == "$b" ]] (Bash-specific).

### Substring
Uses ${str:pos:length} to extract part of a string.

---

## /bin/sh vs /bin/bash

### /bin/sh
- POSIX-compliant
- Faster and portable
- No arrays or advanced string ops

### /bin/bash
- Feature-rich
- Supports arrays, [[ ]], regex, string ops
- Common default shell on Linux

---

## Bash-Specific Features (Fail in sh)
- ${var^^} → bad substitution in sh
- Arrays → syntax error in sh
- [[ condition ]] → not supported in sh

Arithmetic $(( )) works in both.

---

## Choosing sh vs bash
- Simple portable scripts → /bin/sh
- Complex logic, strings, arrays → /bin/bash
- Modern automation → /bin/bash
- Minimal systems (Alpine) → /bin/sh

---

## User Creation Script (Bad Practice)
Creates user and group without validation or safety checks.  
Works but unsafe for production.

---

## User Creation Script (Standard Practice)
Includes:
- Root user check
- Argument validation
- Existing user/group checks
- Error handling
- Optional password setup

This is production-ready scripting style.

---

## Functions & Sourcing Scripts
Functions allow reusable logic across scripts.  
source utils.sh imports functions into another script.

Used for:
- Modularity
- Cleaner code
- Reusability

---

## Timestamped Directory Script
Creates unique directories using date-based timestamps.  
Commonly used for logs, builds, backups.

Key concepts:
- Functions
- Arguments ($1)
- Command substitution $(date)
- mkdir -p

---

## ACL (Access Control Lists)

### What are ACLs?
ACLs allow fine-grained permissions for multiple users and groups.  
They extend basic UNIX permissions.

---

### Viewing ACLs
- getfacl filename
Shows owner, group, mask, and extra ACL entries.

---

### Setting ACLs
- setfacl -m u:user:perm file
- setfacl -m g:group:perm file

---

### Removing ACLs
- Remove one entry → setfacl -x
- Remove all ACLs → setfacl -b

---

### ACLs on Directories
- -R → recursive
- X → execute only for directories

---

### Default ACLs
Default ACLs apply to new files inside a directory.  
Set using setfacl -d.

---

### ACL Mask
Mask defines maximum allowed permissions.  
Even if ACL grants rwx, mask can restrict it.

---

## ACL Automation with Scripts
ACLs can be applied to multiple users using loops.  
Useful for shared directories and team access.

---

## Key Takeaway
Shell scripting automates system tasks efficiently.  
Bash provides powerful features beyond POSIX sh.  
Good scripts follow standards, validation, and safety checks.
