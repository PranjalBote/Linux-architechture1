# Linux-Architechture  🐧

---

## 1. Hardware Layer

### What it is
- Physical components of the system

### Examples
- CPU
- RAM
- Hard Disk / SSD
- Network Card
- Keyboard, Mouse

Linux communicates with hardware **only through the kernel**.

---

## 2. Kernel (Core of Linux)

### What is the Kernel?
The kernel is the **heart of the Linux operating system**.  
It manages hardware and system resources.

### Key Responsibilities
- Process management
- Memory management
- Device management
- File system management
- Network management
- Security & access control

---

### Kernel Components

#### a) Process Management
- Creates, schedules, and terminates processes
- Uses scheduling algorithms
- Commands related: `ps`, `top`, `htop`

#### b) Memory Management
- Manages RAM and virtual memory
- Handles paging and swapping
- Commands: `free`, `vmstat`

#### c) Device Drivers
- Interface between hardware and OS
- Located in `/lib/modules`
- Enables hardware communication

#### d) File System Management
- Manages files and directories
- Supports ext4, xfs, btrfs, etc.
- Everything is treated as a file

#### e) Network Management
- Handles TCP/IP stack
- Manages ports, sockets, packets
- Commands: `ip`, `ss`, `netstat`

#### f) Security Management
- User permissions
- Access control
- SELinux / AppArmor
- Firewall (iptables, nftables)

---

## 3. System Libraries

### What are System Libraries?
- Provide functions used by applications
- Act as a bridge between applications and kernel

### Examples
- GNU C Library (glibc)
- Libraries for file I/O, networking, memory

Applications **do not directly talk to the kernel** — they use libraries.

---

## 4. Shell

### What is Shell?
- Command-line interpreter
- Interface between user and OS

### Popular Shells
- bash (Bourne Again Shell)
- sh
- zsh
- fish

### Responsibilities
- Executes user commands
- Runs scripts
- Manages environment variables

---

## 5. User Applications

### What are Applications?
- Programs used by users

### Examples
- Firefox
- VLC
- Text editors (nano, vim)
- Servers (Apache, Nginx, MySQL)

Applications run in **user space**, not kernel space.

---

## Kernel Space vs User Space

### Kernel Space
- Runs kernel code
- Full access to hardware
- Highly protected

### User Space
- Runs applications
- Limited access
- Safer environment


---

## Linux Architecture (Cybersecurity View)

### Why Kernel Security is Important
- Kernel compromise = full system control
- Rootkits target kernel

### SOC-Relevant Areas
- `/proc` → process info
- `/sys` → kernel info
- `/var/log` → logs
- Kernel logs → `dmesg`

---

## Monolithic Kernel (Linux Type)

Linux uses a **Monolithic Kernel**:
- All core services run in kernel space
- Faster performance
- Supports loadable kernel modules

