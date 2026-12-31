# Module 3: Linux Administration (Part 4) - Links, Processes, Cron, Logs

## 1. Soft Link and Hard Link
```bash
ln -s original.txt soft.txt    # soft (symbolic) link
ln original.txt hard.txt       # hard link
ls -li                         # shows inode numbers
```

| | Soft link | Hard link |
|---|---|---|
| Points to | The file **path** | The same **data (inode)** |
| `ls -l` | Starts with `l`, shows `->` | Looks like a normal file |
| Original deleted or renamed | Link stays but is **broken** | Still works |
| Directories / other disks | Allowed | Not allowed |

Writing through either link changes the same content.

## 2. System Information
```bash
uname -a               # kernel
cat /etc/os-release    # OS name and version
```

## 3. Process Management
A **process** is a running program with a unique **PID**.

| Command | Use |
|---|---|
| `firefox &` | Run in background |
| Ctrl+Z | Suspend |
| Ctrl+C | Stop |
| `jobs` | List this shell's jobs |
| `fg %1` / `bg %1` | Resume in foreground / background |
| `ps` / `ps aux` | This shell's / all processes |
| `ps aux \| grep firefox` | Search |
| `top` | Live view (`k` kill, `d` delay, `q` quit) |
| `htop` | Friendlier view (F3 search, F9 kill) |
| `kill PID` | Ask to terminate (SIGTERM 15) |
| `kill -9 PID` | Force kill (SIGKILL) |

- A program started from a terminal is its **child** process; closing the terminal usually closes it.
- A **suspended** process does not act on a normal `kill` until resumed. Running background processes can be killed normally.
- Ping only hosts you own or may test. Flooding a server is a DoS attack.

## 4. Task Scheduling (cron)
Fields: **minute, hour, day of month, month, day of week**

| Way | Command | Username field |
|---|---|---|
| System crontab | `sudo nano /etc/crontab` | Yes |
| Your own crontab | `crontab -e` | No |

```
# /etc/crontab examples
55 15 * * * kali touch /home/kali/Desktop/chini
48 16 * * * kali echo "I'm a CSP student" > /home/kali/Desktop/hackerschool.txt
18 16 * * * kali mkdir -p /home/kali/Desktop/HS && touch /home/kali/Desktop/HS/students.txt
```
- Use 24-hour time and full paths.
- These run **every day** at that time; delete test entries afterwards.
- Check syntax at **crontab.guru**.

## 5. Logs
Logs tell **what happened, when and how**. Linux: `/var/log`. Windows: Event Viewer.

| Log | Contains | View with |
|---|---|---|
| `boot.log` (and `.1`, `.2`...) | Boot messages | `sudo cat` |
| `apt/history.log` | apt install/remove/upgrade | `cat` |
| `dpkg.log` | Package changes | `less` |
| `wtmp` | Logins, logouts, reboots | `last` |
| `btmp` | Failed logins | `sudo lastb` |
| `/run/utmp` | Users logged in now | `who` |

- Old logs are **rotated** into numbered files.
- Some files differ between Kali versions and Ubuntu.
- Deleting or truncating logs destroys evidence; never do it without permission.

## Quick revision questions
1. Soft vs hard link?
2. `kill` vs `kill -9`?
3. Write a cron entry for 4:00 PM daily.
4. Which command shows failed logins?
