# Linux Fundamentals, Architecture and File System Hierarchy

## 1. Introduction to Linux

Linux is an open-source operating system that manages hardware and software resources. It is widely used in servers, cloud computing, networking and system administration.

### Popular Linux Distributions
- Ubuntu
- Amazon Linux
- Debian
- Red Hat Enterprise Linux (RHEL)
- Fedora

### Why Linux is used in Cloud Computing
- Open-source and cost-effective.
- Stable and reliable for server environments.
- Strong security and permission management.
- Supports automation using shell scripting.
- Compatible with cloud platforms like AWS.

## 2. Linux Fundamentals

Important Linux components:

| Component | Description |
|---|---|
| Kernel | Core of the operating system |
| Shell | Interface between user and OS |
| Terminal | Application used to enter commands |
| File System | Organizes files and directories |
| Process | A running program |
| User | Account used to access the system |
| Permissions | Controls file and directory access |
| Package Manager | Installs and manages software |

### Basic Linux Commands

| Command | Purpose |
|---|---|
| `pwd` | Displays current directory |
| `ls` | Lists files and directories |
| `cd` | Changes directory |
| `mkdir` | Creates a directory |
| `touch` | Creates an empty file |
| `cat` | Displays file contents |
| `cp` | Copies files |
| `mv` | Moves or renames files |
| `rm` | Removes files |
| `whoami` | Displays current user |
| `uname -a` | Displays system information |
| `df -h` | Displays disk usage |
| `free -h` | Displays memory usage |

## 3. Linux Architecture

Linux follows a layered architecture consisting of:

1. **Hardware:** Physical components such as CPU, RAM, storage and network devices.
2. **Kernel:** Manages processes, memory, devices, file systems and networking.
3. **System Libraries:** Provide functions that applications use to interact with the kernel.
4. **Shell:** Interprets user commands and communicates with the operating system.
5. **Applications:** Programs and utilities used by users.

### Kernel vs Shell

| Kernel | Shell |
|---|---|
| Core of Linux | User interface to the OS |
| Manages hardware and resources | Interprets commands |
| Operates in kernel space | Usually operates in user space |

## 4. Linux File System Hierarchy

Linux uses a hierarchical file system structure that starts from the root directory `/`.

| Directory | Purpose |
|---|---|
| `/` | Root directory |
| `/home` | Personal directories of regular users |
| `/root` | Home directory of root user |
| `/etc` | System configuration files |
| `/var` | Logs and frequently changing data |
| `/bin` | Essential user commands |
| `/sbin` | System administration commands |
| `/boot` | Boot-related files |
| `/dev` | Device files |
| `/tmp` | Temporary files |
| `/usr` | Applications and utilities |
| `/opt` | Optional third-party software |
| `/mnt` | Mount point for file systems |
| `/media` | Removable media mount points |
| `/proc` | Virtual process and kernel information |
| `/sys` | Kernel and device information |

### Practical Commands

```bash
# Explore the root directory
cd /
ls

# Explore configuration files
cd /etc
ls

# Explore system logs
cd /var/log
ls

# Display CPU information
cat /proc/cpuinfo

# Check disk usage
df -h

# Check memory usage
free -h

# Display system information
uname -a
```

## 5. Linux in Cloud Computing

Linux is widely used in cloud environments, especially AWS EC2 instances.

Cloud engineers use Linux to:
- Manage cloud-based servers.
- Monitor CPU, memory and disk usage.
- Troubleshoot application issues.
- Configure system services.
- Manage users and permissions.
- Inspect system logs.

## 6. Key Learnings

- Understood Linux fundamentals and its essential components.
- Learned the five layers of Linux architecture.
- Understood the difference between Kernel and Shell.
- Explored the Linux file system hierarchy.
- Learned basic commands for navigating directories and inspecting system information.
- Understood the importance of Linux in cloud infrastructure and AWS EC2 administration.

---

**Next Learning Goals:**
- Linux users and groups.
- File ownership and permissions.
- User and group management commands.
- Practical Linux system administration.
