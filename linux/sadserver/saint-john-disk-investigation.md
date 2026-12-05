# SadServers – Saint John: What Is Writing to This Log File?

**Difficulty:** Easy perfect for day 1 TICKET.  
**Category:** Linux Process & Disk Management  
**Focus:** Disk investigation, process identification, process ownership, parent-child relationships and termination.

## 1. The Challenge

A developer created a testing program that continuously writes to `/var/log/bad.log`, gradually filling up disk space.

The program is no longer needed. The objective is to identify the process responsible and terminate it without deleting the log file.

### My Investigation Approach - as of today ✨😎

Rather than immediately terminating processes and are not able to answer why we got there to start with, I instead follow a structured troubleshooting process(current iteration, please suggest your approach):

**Filesystem → Directory → File → Process → Ownership → Parent Process → Termination → Verification**

This approach helps establish where the problem originates before taking corrective action.

---

## 2. Filesystem – Establish the Scope

```bash
df -h
```

**Purpose:** Identify filesystems and determine their current disk-space utilization.
-> Here i hope to confirm my serve is not running out of space yet.

Key fields:
- `Filesystem`: Disk partition or filesystem.
- `Size`: Total filesystem capacity.
- `Used`: Occupied space.
- `Avail`: Available space. my important number
- `Use%`: Percentage of space consumed.
- `Mounted on`: Filesystem mount point.

**What I am looking for:** A filesystem approaching full capacity, particularly the root filesystem (`/`) or a dedicated data/log partition.
-> We always look at the available space and not free memory, because Linux hates memory seating freely.

---

## 3. Directory – Locate Where Disk Space Is Being Consumed

```bash
sudo du -xh -d 1 / 2>/dev/null | sort -hr
```

### Understanding the command

| Component | Explanation |
|---|---|
| `sudo` | Executes with elevated privileges to access protected directories. |
| `du` | Disk Usage; measures space occupied by files and directories. |
| `-x` | Restricts the scan to the same filesystem, avoiding other mounted filesystems. |
| `-h` | Human-readable sizes (KB, MB, GB). |
| `-d 1` | Maximum depth 1. Displays the immediate subdirectories of `/` without listing all nested directories. |
| `/` | Starting directory: the root filesystem hierarchy. |
| `2>/dev/null` | Redirects standard error (file descriptor 2) to `/dev/null`, GOAL is to suppressing error messages mainly permission-denied warnings. |
| `\|` | Pipes the output into another command. |
| `sort -hr` | Sorts human-readable sizes numerically in reverse order, placing the largest first. |

**Why `-d 1` matters:** I want a high-level overview first. If `/var` is consuming significant space, I can investigate `/var` separately instead of generating an overwhelming list of every file on the server.

This is what i ran after getting the overview:

```bash
sudo du -xh -d 1 /var 2>/dev/null | sort -hr
```

This narrows the investigation to `/var`.

---

## 4. File – Identify Large or Suspicious Files

If `/var/log` appears to be consuming significant space:

```bash
sudo du -ah /var/log | sort -hr | head -20
```

- `-a`: Includes files as well as directories.
- `head -20`: Displays the 20 largest entries.

**IMPORTANT NOTE:** the largest file is not necessarily the file causing the incident

### Investigation Note: Why the Largest-File Search Did Not Identify `bad.log`

The command:

```bash
sudo du -ah /var/log | sort -hr | head -35
```

ranks files and directories by their current disk usage. However, this only provides a snapshot of space consumption; it does not identify which files are actively growing.

In this challenge, `/var/log/journal` occupied approximately 49 MB, while `/var/log/bad.log` occupied only 16 KB.

This did not mean `bad.log` was harmless. It was a small file being continuously written to, making its growth rate and associated process more important than its current size.

**The distinction:**
- `du` helps identify what is consuming space.
- `watch` helps identify what is growing.
- `tail -f` helps observe incoming log entries.
- `lsof` identifies the process holding the file open.

When investigating disk incidents, I should not rely exclusively on the largest-file list. I must also investigate the files identified in the incident description and look for continuously growing files.


## Understanding Important Directories Under `/var`

Linux uses `/var` to store variable data generated or maintained by the operating system and applications. Different subdirectories serve different purposes.

| Directory | Purpose | Examples |
|---|---|---|
| `/var/cache` | Stores cached data that applications can recreate or download again. | APT package cache, application caches. |
| `/var/spool` | Holds queued work waiting to be processed. | Print jobs, mail queues, scheduled job queues. |
| `/var/log` | Stores system and application logs. | `syslog`, `auth.log`, application logs. |
| `/var/lib` | Stores persistent application and service state. | Databases, package state, Docker data. |
| `/var/tmp` | Stores temporary files that may survive reboots. | Application temporary data. |

### Why These Directories Matter During Disk Investigation

When investigating disk usage, I should not assume that `/var/log` is always responsible.

I first establish which directory is consuming the most space:

```bash
sudo du -xh -d 1 /var 2>/dev/null | sort -hr
```

I then investigate the directories based on their reported usage and the nature of the incident.

For example:

```bash
# Investigate cache
sudo du -ah /var/cache | sort -hr | head -20

# Investigate queued work
sudo du -ah /var/spool | sort -hr | head -20

# Investigate system and application logs
sudo du -ah /var/log | sort -hr | head -20

# Investigate persistent application data
sudo du -xh -d 1 /var/lib | sort -hr

# Investigate temporary files
sudo du -ah /var/tmp | sort -hr | head -20
```

**Key takeaway:** Directory names help me understand what type of data I am investigating, but disk-usage measurements guide where I investigate first. I should also consider file growth and process activity, not just current file size.

The main difference is the `-a`**;option versus the;**`-x`**;option**. They solve different problems.

| Command  | Meaning                                                                                           |
| -------- | ------------------------------------------------------------------------------------------------- |
| `du -ah` | Shows disk usage for **all files and directories**, in human-readable format.                     |
| `du -xh` | Shows disk usage for directories, in human-readable format, but stays on the **same filesystem**. |

### **1;**`du -ah`

- `-a` = Include all files as well as directories.
- `-h` = Human-readable sizes (KB, MB, GB).

Example:

```
sudo du -ah /var/log
```

Possible output:

```
4.0K    /var/log/auth.log
12M     /var/log/syslog
49M     /var/log/journal
56M     /var/log
```

Use it when you want to identify **which individual files or directories are consuming space**.

### **2;**`du -xh`

- `-x` = Stay on the same filesystem; do not cross into other mounted filesystems.
- `-h` = Human-readable sizes.

Example:

```
sudo du -xh -d 1 /var
```

This helps you investigate the size of directories under `/var` without accidentally scanning other mounted filesystems.

### **3. Combine them when necessary**

You can use both options together:

```
sudo du -xah /var/log
```

This shows individual files and directories while staying on the same filesystem.

**My recommended investigation sequence:**

```
# 1. Identify which filesystem is full
df -h

# 2. Identify the largest directories under /
sudo du -xh -d 1 / 2>/dev/null | sort -hr

# 3. Investigate individual files in the suspicious directory
sudo du -ah /var/log | sort -hr | head -20
```

**Remember:**

- `-a` controls *what gets displayed*: files and directories.
- `-x` controls *where the scan is allowed to go*: the same filesystem only.
- `-h` controls *how sizes are displayed*: human-readable.



**so additional rule**
If you suspect a particular file is growing, monitor it directly:

`watch -n 2 'sudo du -ah /var/log 2>/dev/null | sort -hr | head -20'`

If a particular file keeps increasing in size, investigate it.

For a more targeted search,
`sudo find /var/log -type f -printf '%s %p\n' | sort -nr | head -20`


Once a suspicious file is identified:

```bash
ls -lh /var/log/bad.log
```

Monitor its size drill down version:

```bash
watch -n 2 'ls -lh /var/log/bad.log'

watch -n 1 'stat -c "%n %s bytes" /var/log/bad.log'
```

Follow incoming log entries:

```bash
tail -f /var/log/bad.log
```

**What I am looking for:** A file whose size continues increasing or whose contents show repeated application output.

---

## 5. Process – Identify What Is Writing to the File

Confirm which files are actively being written to :
`sudo lsof +D /var/log`
`sudo lsof /var/log/* 2>/dev/null`
Here we Look for:
- Files opened for writing.
- Unexpected application processes.
- Processes repeatedly writing to log files.

```bash
sudo lsof /var/log/bad.log
```

`lsof` means List Open Files.

It identifies processes currently holding the specified file open.

Important output fields:

| Field | Meaning |
|---|---|
| COMMAND | Program name. |
| PID | Process ID. |
| USER | User running the process. |
| FD | File descriptor and access mode. |
| NAME | File being accessed. |

For example, `3w` indicates file descriptor 3 opened for writing.

Let's break this down using your actual output:

```
COMMAND   PID  USER   FD   TYPE DEVICE SIZE/OFF   NODE NAME
badlog.py 591 admin    3w   REG  259,1    50757 265802 /var/log/bad.log
```

The important column is **FD**, which means *File Descriptor*.

### **5.1. What is a file descriptor?**

Linux represents an open file using a number called a file descriptor (FD).

Think of it as a handle that a process uses to access an open file.

For example, Linux gives every process three standard file descriptors:

| FD | Name   | Purpose                                   |
| -- | ------ | ----------------------------------------- |
| 0  | stdin  | Standard input (input)   |
| 1  | stdout | Standard output (output) |
| 2  | stderr | Standard error (terminal error output)  |

When a program opens another file, Linux assigns it another available descriptor, often starting at 3.

### **5.2. So meanin of **`3w`**


```
FD
3w
```

It consists of:

- `3` = File descriptor number 3.
- `w` = The file is open for writing.

So Python process 591 has file descriptor 3 associated with `/var/log/bad.log`, opened for writing.

Other common `lsof` FD indicators include:

| Indicator | Meaning                            |
| --------- | ---------------------------------- |
| `0r`      | FD 0, open for reading             |
| `1w`      | FD 1, open for writing             |
| `2w`      | FD 2, open for writing             |
| `3r`      | FD 3, open for reading             |
| `3w`      | FD 3, open for writing             |
| `4u`      | FD 4, open for reading and writing |

### **5.3. How does this connect the process to the log?**

Think about what happened:

1. `badlog.py` runs.
2. The Python program opens `/var/log/bad.log`.
3. Linux assigns the opened file descriptor `3`.
4. The program uses that descriptor to write data to the file.

You can actually inspect this relationship through `/proc`:

```
ls -l /proc/591/fd/
```

You may see something like:

```
0 -> /dev/null
1 -> /dev/null
2 -> /dev/null
3 -> /var/log/bad.log
```

This shows where each file descriptor points.

The important relationship is:

**Python process**

PID 591 · badlog.py

**File descriptor 3**

Open for writing

**/var/log/bad.log**

### **5.4. One important distinction**

`3w` proves that the process has the file open for writing. It does not, by itself, prove that the process is writing at that exact moment.

so:::
**The takeaway here is:** `lsof` helps answer *which process has this file open, and how is it accessing it?* In above example the investiation sow, it connected `badlog.py` (PID 591) to the log file through file descriptor 3w.

I discovered this as an alternative:

```bash
sudo fuser -v /var/log/bad.log
```

This identifies processes accessing the file.

---

## 6. Process Ownership – Inspect the Running Program

Once the PID is identified:

```bash
ps -fp PID
```

For more detailed information:

```bash
ps -p PID -o pid,ppid,user,stat,etime,%cpu,%mem,cmd
```

Important fields:

- `PID`: Process ID.
- `PPID`: Parent Process ID.
- `USER`: Process owner.
- `STAT`: Process state.
- `ETIME`: Elapsed running time.
- `%CPU`: CPU utilization.
- `%MEM`: Memory utilization.
- `CMD`: Executed command and arguments.

To inspect the actual command line:

```bash
sudo tr '\0' ' ' < /proc/PID/cmdline
```

**What I am looking for:** The executable, its arguments, the user running it and how long it has been running.

---

## 7. Parent Process – Trace the Process Origin

```bash
pstree -sp PID
```

Displays the process ancestry, showing which processes started or launched the process.

### Reading the Process Tree

```bash
pstree -sp PID
```

Displays the ancestry of a process, tracing it backwards from the target process to its parent processes and ultimately the process that started the chain.

**Example output:**

```text
systemd(1)───sshd(850)───bash(920)───python3(1250)
```

**How to read the tree:**

We read the tree from left to right like arabs👌😎, starting with the oldest ancestor and moving towards the target process.

```text
systemd (PID 1)
    |
    └── sshd (PID 850)
            |
            └── bash (PID 920)
                    |
                    └── python3 (PID 1250)  <-- Target process
```

In this example:

1. `systemd (PID 1)` is the initial system process and ancestor of this process chain.
2. `sshd (PID 850)` represents the SSH service handling the connection.
3. `bash (PID 920)` is the shell started for the SSH session.
4. `python3 (PID 1250)` is the target process running under that shell.

HUMAN READ: Python3 Was started with BASH which was started with SSH connection which was launched with systemd. which is  usually process 1 in the boot process. Actually i should do a readme for LINUX BOOT process.

**Understanding the relationship:**

- `systemd` is an ancestor of all the processes shown.
- `sshd` is the parent of `bash`.
- `bash` is the immediate parent of `python3`.
- `python3` is the child process I am investigating.


**Why this matters:**

Identifying the parent process helps me understand how a process was launched. This is now the thing that makes me pround. 
I saw an article saying If the parent is a service manager or supervisor, terminating the child alone may not solve the problem permanently because the parent could restart it.

Here are practical examples of what that means.

### **1. Parent is;**`systemd`**;(service manager)**

Example:

```
systemd(1)───python3(1250)
```

Suppose `python3` is the bad file so its writing continuously to a log file.

Inspect its parent:

```
ps -fp 1
```

If the Python process is managed by a systemd service, killing the Python PID may only stop it temporarily. 
Systemd may restart it if the service has a restart policy. You see why its a poor way of solving without knowing parent.

Investigate:

```
systemctl status name-of-service
```

To stop the service properly:

```
sudo systemctl stop name-of-service
```

### **2. Parent is**`supervisord`**;(process supervisor)**

Example:

```
systemd(1)───supervisord(700)───python3(1250)
```

`supervisord` manages application processes and can automatically restart them when they exit.

Instead of repeatedly killing Python, investigate the supervisor configuration and stop the managed program:

```
sudo supervisorctl status
```

Then:

```
sudo supervisorctl stop program-name
```

### **3. Parent is;**`cron`**;(scheduled task)**

Example:

```
systemd(1)───cron(600)───sh(1100)───python3(1250)
```

The process may have been launched by a scheduled cron job.

Killing Python may not solve the problem permanently because cron could launch it again at the next scheduled execution.

Investigate:

```
crontab -l
```

Also check system-wide scheduled jobs under `/etc/cron.d/` and `/etc/crontab`.

### *Quick reference- to update*

| Parent process | What it suggests                | What to investigate     |
| -------------- | ------------------------------- | ----------------------- |
| `systemd`      | System service management       | `systemctl status`      |
| `supervisord`  | Application process supervision | `supervisorctl status`  |
| `cron`         | Scheduled execution             | `crontab -l`            |
| `bash`         | Shell-launched process          | Shell command/script    |
| `sshd`         | SSH session ancestry            | Login session and shell |

**My DevOps principle-that i ahve adopted:** Don't just terminate a process; understand what manages it. If a service manager or supervisor owns the process lifecycle, stop or correct it at that level to prevent automatic restarts.

I should therefore investigate the parent process before deciding on the corrective action.


To inspect the immediate parent:

```bash
ps -fp PPID
```

**Why this matters:** as we had mentioned a process may have been launched by a shell, systemd service, scheduled task or another application. Understanding its origin helps.
---

````
## Process Inspection and Lifecycle Investigation

### 1. Inspect the Process to get the `process ID` and the `Parents proccess id`

After identifying the process using `fuser` or `lsof`, drill down:

```bash
ps -f PID
````

The objective is to understand the process's identity, execution details and parent process.

However, `ps -f PID` does not reliably provide the full-format process information for a specific PID. Use:

```
ps -fp PID
```

The `-p` option selects the specified process ID, while `-f` requests full-format output.

Useful fields:

| Field | Meaning                   |
| ----- | ------------------------- |
| UID   | User running the process  |
| PID   | Process ID                |
| PPID  | Parent Process ID         |
| C     | CPU utilization factor    |
| STIME | Process start time        |
| TTY   | Controlling terminal      |
| STAT  | Process state             |
| TIME  | Total CPU time consumed   |
| CMD   | Command and its arguments |

To inspect the command-line arguments directly:

```
sudo tr '\0' ' ' < /proc/PID/cmdline

NEXT: We ass the PROC- the imaginary file

```

`/proc/PID/cmdline` contains the command-line arguments separated by null characters. `tr` converts these separators into spaces for readability.

### **2. Understand the Parent Process**

Inspect the current parent process:

```
ps -fp PPID
```

For example, if the process has PPID 1:

```
ps -fp 1
```

This identifies the initial process (PID 1), which is typically `systemd` on modern Linux systems.

Trace the current process ancestry:

```
pstree -sp PID
```

This displays the process and its current parent hierarchy.

**Important:** The current parent is not necessarily the original launcher. A process whose original parent exits can be reparented to PID 1.

### **3. Inspect the Process Control Group**


When the process tree does not sufficiently explain how a process is managed, inspect its cgroup:

This is particularly useful. It can reveal whether the process belongs to a systemd service, user session, or another control group.

```
cat /proc/PID/cgroup
```

ONLINE Notes showed that a control group (cgroup) organizes processes so Linux can manage and monitor resources such as CPU and memory. You now see why its a gem

It also helps establish which service or control group a process belongs to.

For example:

```
0::/system.slice/cron.service
```

This indicates that the process belongs to the `cron.service` control group.

Unlike PPID, which identifies the current parent process, the cgroup provides information about the process's service or resource-management grouping.

### **4. Useful**`/proc/PID/`**Files**

Linux exposes process-specific information through the `/proc` virtual filesystem.

| File                | Purpose                                                                 |
| ------------------- | ----------------------------------------------------------------------- |
| `/proc/PID/cmdline` | Command and arguments used to start the process.                        |
| `/proc/PID/status`  | Process details including state, PID, PPID, UID and memory information. |
| `/proc/PID/cgroup`  | Control group membership.                                               |
| `/proc/PID/environ` | Environment variables available to the process.                         |
| `/proc/PID/fd/`     | Symbolic links to the process's open file descriptors.                  |
| `/proc/PID/exe`     | Symbolic link to the executable being run.                              |
| `/proc/PID/cwd`     | Symbolic link to the process's current working directory.               |
| `/proc/PID/io`      | Process I/O accounting information, including bytes read and written.   |
| `/proc/PID/stat`    | Detailed process statistics, including state, parent PID and CPU usage. |

Useful inspection commands:

```
cat /proc/PID/status
cat /proc/PID/cgroup
cat /proc/PID/io
ls -l /proc/PID/fd/
readlink /proc/PID/exe
readlink /proc/PID/cwd
```

**Note:** Access to some process information may require elevated privileges. 

### **5. Identify the Managing Service**

Once the cgroup indicates a systemd service, investigate the service:

```
systemctl status PID
```

This can reveal:

- The systemd unit associated with the process.
- The service's active state.
- Its main process ID.
- Other processes within its cgroup.
- Recent service logs.

For example, a process belonging to `cron.service` may have been launched by a scheduled cron job.

Inspect the relevant scheduled jobs:

```
crontab -l
sudo crontab -u USER -l
cat /etc/crontab
ls -l /etc/cron.d/
```

Inspect recent cron logs:

```
journalctl -u cron.service
```

IMPORTANT NOTE I found: On systems where the service is named `crond`, use:

```
journalctl -u crond.service
```

The objective is to establish how the process is launched and what mechanism may restart it.

**Important:** Do not stop an entire service such as cron simply because it launched one unwanted process. Identify and correct the specific scheduled job where possible.- Should I also talk about how to create cron jobs. Maybe i will!

### **6. Corrective Action**

Once the process owner and launch mechanism are understood:

- Remove or disable the unwanted scheduled job if applicable.
- Stop the responsible service if the service itself is the source of the problem.
- Terminate an individual process if appropriate.

Graceful termination:

## 8. Termination – Stop the Unwanted Process

After confirming the process is responsible:

```bash
sudo kill PID
```

By default, this sends SIGTERM (signal 15), requesting graceful termination.

If the process refuses to terminate after investigation:

```bash
sudo kill -9 PID
```

SIGKILL forcibly terminates the process and should be a last resort.

**Important:** The challenge specifically requires retaining `/var/log/bad.log`. Do not delete it.

---

## 9. Verification – Confirm the Resolution.😎😎

Check whether the process is still running:

```bash
ps -p PID
```

Check whether any process still holds the file open:

```bash
sudo lsof /var/log/bad.log
```

Confirm the log file still exists:

```bash
ls -lh /var/log/bad.log
```

Check filesystem utilization again:

```bash
df -h
```

Monitor the file to establish that it is no longer growing. And brag about it, especially if it was a crisis 

**Expected result:**
- The unwanted process is terminated.
- The log file remains intact.
- No unwanted process continues writing to it.
- Disk utilization is checked again to confirm recovery.

---

## 10. Complete Investigation Flow

```text
## **Complete Disk Investigation Workflow**

FILESYSTEM
    |
    |-- df -h
    v
DIRECTORY
    |
    |-- du -xh -d 1 /
    |-- du -xh -d 1 /var
    v
FILE
    |
    |-- du -ah /var/log
    |-- find /var/log -type f
    |-- watch / stat
    v
PROCESS IDENTIFICATION
    |
    |-- fuser -v /path/to/file
    |-- lsof /path/to/file
    v
PROCESS INSPECTION
    |
    |-- ps -fp PID
    |-- /proc/PID/cmdline
    |-- /proc/PID/status
    v
PROCESS LIFECYCLE
    |
    |-- ps -fp PPID
    |-- pstree -sp PID
    |-- cat /proc/PID/cgroup
    |-- systemctl status PID
    |-- journalctl -u SERVICE
    |-- inspect cron / supervisor configuration
    v
CORRECTIVE ACTION
    |
    |-- Disable the unwanted launch mechanism
    |-- Stop the responsible service or process
    v
VERIFICATION
    |
    |-- ps -p PID
    |-- lsof /path/to/file
    |-- fuser -v /path/to/file
    |-- watch file size
    |-- df -h
```


## summary

1. `df` establishes filesystem-level utilization.
2. `du` helps locate directories and files consuming space.
3. `watch` and `tail -f` help identify continuously growing files.
4. `lsof` connects an open file to the process accessing it.
5. `ps` reveals process details, ownership and parent PID.
6. `pstree` helps trace process ancestry.
7. `kill` provides a controlled way to terminate unwanted processes.
8. Verification is essential: stopping a process does not automatically guarantee that disk space has been recovered.



**The objective is not just to fix the immediate problem, but to understand the system well enough to prevent recurring incidents. In thaht spirit improve my algorithm**