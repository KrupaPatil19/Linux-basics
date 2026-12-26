# Linux File Management and Viewing Commands

## Overview

This documentation covers essential Linux commands used for file management, directory operations, and viewing file contents.

These commands are particularly useful in Linux system administration, cloud infrastructure management, and troubleshooting applications running on AWS EC2 instances.

## 1. cp – Copy Files and Directories

The `cp` command copies files and directories from one location to another.

**Syntax:**
```bash
cp source destination
```

**Examples:**
```bash
cp file.txt backup.txt
cp file.txt /home/ubuntu/
cp -r project/ project_backup/
cp -p config.txt config_backup.txt
```

**Important options:**

| Option | Description |
|---|---|
| `-r` | Copy directories recursively |
| `-i` | Prompt before overwriting |
| `-v` | Display copied files |
| `-p` | Preserve file permissions and timestamps |

**Practical application:**

Creating backups of configuration files before making changes to a Linux server.

```bash
cp -p /etc/ssh/sshd_config /etc/ssh/sshd_config.backup
```

## 2. mv – Move and Rename Files

The `mv` command moves files and directories or renames them.

**Syntax:**
```bash
mv source destination
```

**Examples:**
```bash
mv old.txt new.txt
mv report.txt /home/ubuntu/documents/
mv old_project new_project
```

**Important options:**

| Option | Description |
|---|---|
| `-i` | Prompt before overwriting |
| `-v` | Display moved files |
| `-n` | Prevent overwriting existing files |

**Practical application:**

Organizing application log files into archive directories.

```bash
mv application.log /var/log/archive/
```

## 3. cat – Display and Concatenate Files

The `cat` command displays file contents, combines multiple files, and creates simple text files.

**Examples:**
```bash
cat notes.txt
cat file1.txt file2.txt
cat > notes.txt
cat >> notes.txt
```

- `cat filename`: Displays file contents.
- `cat > filename`: Creates or overwrites a file.
- `cat >> filename`: Appends content to a file.

Press `Ctrl + D` to finish entering content.

**Practical application:**

Inspecting Linux system information.

```bash
cat /etc/os-release
```

## 4. less – View Files Page by Page

The `less` command allows users to navigate through large files without loading their entire contents into the terminal display.

**Syntax:**
```bash
less filename
```

**Example:**
```bash
less /var/log/syslog
```

**Navigation shortcuts:**

| Key | Function |
|---|---|
| Space | Next page |
| b | Previous page |
| Up/Down | Move line by line |
| /keyword | Search for a keyword |
| n | Next search result |
| q | Exit |

**Practical application:**

Inspecting large system log files during troubleshooting.

## 5. head – Display the Beginning of Files

The `head` command displays the first 10 lines of a file by default.

**Examples:**
```bash
head file.txt
head -n 5 file.txt
head -n 20 application.log
```

**Important option:**

`-n` specifies the number of lines to display.

**Practical application:**

Quickly inspecting the initial entries of an application log.

## 6. tail – Display the End of Files

The `tail` command displays the last 10 lines of a file by default.

**Examples:**
```bash
tail file.txt
tail -n 20 application.log
```

### Important option: -f

The `-f` option continuously monitors a file and displays new lines as they are added.

```bash
tail -f application.log
```

Press `Ctrl + C` to stop monitoring.

**Practical application:**

Monitoring application logs in real time on an AWS EC2 Linux instance.

This is useful for identifying errors and monitoring application activity.

## 7. Comparison of Commands

| Command | Purpose |
|---|---|
| cp | Copy files and directories |
| mv | Move or rename files |
| cat | Display or concatenate files |
| less | View files page by page |
| head | Display the beginning of files |
| tail | Display the end of files |

## 8. Practical Lab

The following exercise combines all six commands.

```bash
mkdir linux-command-practice
cd linux-command-practice

cat > notes.txt
Linux commands practice
Learning file management commands
Ctrl+D

cp notes.txt backup.txt

mv backup.txt final_notes.txt

cat notes.txt

head -n 1 notes.txt

tail -n 1 notes.txt

less notes.txt

ls -l
```

### Learning Outcomes

After completing this session, I can:

- Copy files and directories using `cp`.
- Move and rename files using `mv`.
- Display and append file contents using `cat`.
- Navigate large files using `less`.
- Inspect the beginning of files using `head`.
- Inspect the end of files and monitor live logs using `tail -f`.
- Apply these commands to basic Linux server administration and cloud troubleshooting.

## 9. Key Takeaway

Linux file management and viewing commands are fundamental tools for system administrators and cloud engineers.

Understanding these commands helps in managing server files, maintaining configuration backups, inspecting system logs, and troubleshooting applications running on cloud infrastructure.

**Learning Track:** Linux Fundamentals → File Management → Linux Administration → Cloud Engineering.
