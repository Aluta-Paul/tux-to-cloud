# SadServers – Saint John: Process Investigation

This note documents how I traced a process writing to `/var/log/bad.log`, established how it was launched, and attempted to terminate it.

For the broader disk investigation, see [Saint John – Disk Investigation](https://github.com/Aluta-Paul/tux-to-cloud/blob/master/linux/sadserver/saint-john-disk-investigation.md).

## 1. Check Filesystem Usage

I first wanted to establish whether the filesystem was actually running out of space.

```bash
df -h
```

**Relevant output:**

```text
Filesystem       Size  Used Avail Use% Mounted on
/dev/nvme0n1p1   7.7G  1.3G  6.0G  18% /
/dev/nvme0n1p15  124M   11M  114M   9% /boot/efi
```

**What I found:**

The root filesystem was only 18% used, with 6GB available. I still needed to investigate the directories and identify the process responsible for the growing log.

## 2. Identify the Largest Directories

I needed to see which directories were consuming space across the root filesystem.

```bash
sudo du -xh -d 1 / 2>/dev/null | sort -hr
```

**Output:**

```text
1.3G    /
839M    /usr
375M    /var
61M     /boot
11M     /home
3.9M    /etc
40K     /tmp
28K     /root
```

**What I found:**

`/var` was using 375MB, making it a useful place to investigate further because it contains system and application logs.

## 3. Identify Large Files Under `/var/log`

I wanted to identify the largest log files and directories.

```bash
du -ah /var/log | sort -rh | head -n 20
```

**Relevant output:**

```text
56M     /var/log
49M     /var/log/journal
6.1M    /var/log/cast
636K    /var/log/cloud-init.log
44K     /var/log/bad.log
```

**What I found:**

The journal directory was the largest, but `/var/log/bad.log` was also present. File size alone does not establish which file is actively growing, so I needed to monitor it. and recall SADSERVER SAID tis is te file to watch. In prod i may look at them all but i ave 10 minutes only here LOL

## 4. Monitor the Suspected Log File

I wanted to observe whether `bad.log` was continuing to grow.

```bash
watch 'ls -lh /var/log/bad.log'

watch -n 1 'stat -c "%n %s bytes" /var/log/bad.log'
```

This repeatedly displays the file's size and modification details. in first 4 seconds it had grown by +6KB

## 5. Identify the Process Writing to the File

Once I had identified the suspicious file, I needed to establish which process had it open.

```bash
sudo lsof /var/log/bad.log
```

**Output:**

```text
COMMAND   PID  USER   FD   TYPE DEVICE SIZE/OFF   NODE NAME
badlog.py 591 admin    3w   REG  259,1    50757 265802 /var/log/bad.log
```

**What I found:**

- Process: `badlog.py`
- PID: `591`
- User: `admin`
- File descriptor: `3w`

The `w` indicates that the file descriptor was opened for writing. This connected the Python process to the log file.

### **5.1. What is a file descriptor?**

Linux represents an open file using a number called a file descriptor (FD).

Think of it as a handle that a process uses to access an open file.

For example, Linux gives every process three standard file descriptors:

| FD | Name   | Purpose                                   |
| -- | ------ | ----------------------------------------- |
| 0  | stdin  | Standard input (usually keyboard input)   |
| 1  | stdout | Standard output (usually terminal output) |
| 2  | stderr | Standard error (usually terminal output)  |

When a program opens another file, Linux assigns it another available descriptor,

Think about what happened:

1. `badlog.py` runs.
2. The Python program opens `/var/log/bad.log`.
3. Linux assigns the opened file descriptor `3`.
4. The program uses that descriptor to write data to the file.

`3w` proves that the process has the file open for writing. It does not, by itself, prove that the process is writing at that exact moment.

## 6. Inspect the Process and Its Parent

I wanted to understand how the process was running and identify its parent process.

```bash
ps -fp 591
```

**Output:**

```text
UID    PID  PPID  C STIME TTY  TIME CMD
admin  591  1     0 13:29 ?    0:00 /usr/bin/python3 /home/admin/badlog.py
```

The process was running as `admin`, using Python, with PPID `1`.

I then checked what PID 1 represented.

```bash
ps -fp 1
```

**Output:**

```text
UID   PID  PPID  C STIME TTY  TIME CMD
root  1    0     0 13:28 ?    0:01 /sbin/init
```

**What I found:**

PID 1 was `/sbin/init`. The Python process had PID 1 as its current parent.

However, this did not establish how the script was originally launched.

## 7. Inspect the Process Control Group

Since the process tree only showed its current parent, But wat exactly launced it? I needed another way to establish which service or control group managed the process.

```bash
cat /proc/591/cgroup
```

**Output:**

```text
0::/system.slice/cron.service
```

**What I found:**

The process belonged to `cron.service`.

This was an important clue. Although its current parent was PID 1, its control group associated it with the cron service.

## 8. Identify the Managing Service

I wanted to inspect the service and understand why the Python process belonged to it.

```bash
systemctl status 591
```

**Relevant output:**

```text
cron.service - Regular background program processing daemon
Active: active (running)

Main PID: 564 (cron)

CGroup: /system.slice/cron.service
         ├─564 /usr/sbin/cron -f
         └─591 /usr/bin/python3 /home/admin/badlog.py
```

**What I found:**

The process was running within the cron service's control group. The output also showed the cron daemon and the Python process as separate processes.

Although they are separate processes, both belong to the same control group, `/system.slice/cron.service`. This indicates that the ***Python script was running under the cron service's*** management context.

**Why this matters:** Instead of simply killing the `Python process`, I needed to investigate cron to establish how the script was being launched. Otherwise, the ***scheduled job could start it again***, making the problem recur.

## 9. Inspect Cron Configuration

I wanted to check the system-wide cron configuration for the unwanted job.

```bash
cat /etc/crontab
```

This displayed the system-wide scheduled jobs. The `badlog.py` command was not listed there, so I needed to investigate cron's logs and user-specific schedules.

## 10. Trace the Original Launch Command

I needed to establish what cron had actually executed.

```bash
journalctl -u cron.service
```

**Relevant output:**

```text
(CRON) INFO (Running @reboot jobs)
(admin) CMD (/home/admin/badlog.py &)
```

**What I found:**

This identified the launch mechanism.

Cron executed `/home/admin/badlog.py &` as user `admin` during startup.

The `&` runs the command in the background. The launching shell can exit, leaving the Python process reparented to PID 1.

This explained why the process tree showed PID 1 as its current parent while the cgroup identified `cron.service`.

## 11. Terminate the Process

After identifying the process and tracing its launch mechanism, I attempted to terminate the running process.

```bash
sudo kill 591
```

`kill` sends SIGTERM by default, allowing the process to terminate gracefully.

The scheduled job also needs to be addressed; otherwise, it may launch again on the next reboot.

## 12. Verification

After termination, I would verify that the process had stopped and that the log was no longer being written to.

```bash
ps -p 591
sudo lsof /var/log/bad.log
sudo fuser -v /var/log/bad.log
watch 'ls -lh /var/log/bad.log'
df -h
```

The checks establish whether the process is gone, whether another process still has the log open, whether the file continues growing, and the current filesystem utilization.

**Note:** Stopping the writer does not automatically recover the disk space already occupied by the log file. The log should remain intact when retention is required.

---

## Investigation Flow

```text
FILESYSTEM
    |
    |-- df -h
    v
DIRECTORY
    |
    |-- du -xh -d 1 /
    v
FILE
    |
    |-- du -ah /var/log
    |-- watch file size
    v
PROCESS IDENTIFICATION
    |
    |-- lsof /path/to/file
    |-- fuser -v /path/to/file
    v
PROCESS INSPECTION
    |
    |-- ps -fp PID
    |-- ps -fp 1
    v
PROCESS LIFECYCLE
    |
    |-- pstree -sp PID
    |-- cat /proc/PID/cgroup
    |-- systemctl status PID
    |-- journalctl -u SERVICE
    |-- inspect cron configuration
    v
CORRECTIVE ACTION
    |
    |-- Stop the unwanted process
    |-- Address the launch mechanism
    v
VERIFICATION
    |
    |-- ps -p PID
    |-- lsof /path/to/file
    |-- fuser -v /path/to/file
    |-- watch file size
    |-- df -h
```

WOW DONE! In 8.9 Minutes but te notes took almost wole weekend LOL, so a start would be appreciated.