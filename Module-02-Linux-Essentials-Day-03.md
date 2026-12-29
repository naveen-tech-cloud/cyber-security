# Module 2: Linux Essentials (Day 3)

## Contents
1. VM Settings
2. Linux File System
3. Shell Basics
4. System Information Commands
5. Navigation Commands
6. Files and Directories
7. Copying Files

---

## 1. VM Settings (as set in class)

| VM | RAM | CPU | Network | Other |
|---|---|---|---|---|
| Kali | 2048 MB | 1–2 | Bridged, Promiscuous: Allow All | |
| Parrot | 2048 MB | 1–2 | Bridged, Promiscuous: Allow All | Video memory 256 MB |
| Metasploitable 2 | 512 MB | 1 | Bridged, Promiscuous: Allow All | Command line only |

- CPU: give 2 if the host has more than 4, otherwise 1.
- Refresh the MAC address under the network settings (switch to **Expert** view to see all options).
- **Devices → Shared Clipboard → Bidirectional** for copy-paste between host and VM (needs Guest Additions).
- **Right Ctrl + F:** enter or exit full screen.

> ⚠️ **Metasploitable 2 safety:** Bridged puts this deliberately vulnerable VM on your real network. At home, use **Host-only** for both Kali and Metasploitable. Never run it bridged on public or shared Wi-Fi.

**Logins:** Kali `kali`/`kali`, Metasploitable `msfadmin`/`msfadmin`

**Desktop environment:** controls the look and icon layout (Kali uses XFCE).

---

## 2. Linux File System
A tree structure that starts at **root `/`**.

| Directory | Contains |
|---|---|
| `/root` | Home of the root (admin) user |
| `/home` | Home folders of normal users (`/home/kali`) |
| `/bin` | Common command binaries |
| `/sbin` | System administration binaries, mostly needing root |
| `/usr` | Programs and shared data (word lists, web shells on Kali) |
| `/etc` | Configuration files (many end in `.conf`) |
| `/lib` | Libraries (dependencies) |
| `/var` | Variable data: logs (`/var/log`), web server files (`/var/www`) |
| `/opt` | Optional, extra software |
| `/tmp` | Temporary files |
| `/media` | External drives (pen drive, hard disk) |

> `/` is the root of the file system. `/root` is the root user's home. They are different.

---

## 3. Shell Basics
Prompt format (simplified): `user@machine:location$`

- `~` = current user's home
- `$` = normal user, `#` = root user
- **Ctrl + Shift + +** zoom in, **Ctrl + -** zoom out
- **Ctrl + C** stops a running command

## 4. System Information Commands

| Command | Use |
|---|---|
| `whoami` | Current username |
| `hostname` | Machine name |
| `hostname -I` | IP addresses of the network interfaces |
| `hostname -i` | IP address the hostname resolves to (often a loopback address) |
| `uname -a` | Kernel and system details |
| `id` | User ID (UID), group ID (GID), groups |
| `date` | Date, time, time zone |
| `ifconfig` / `ip a` | Network interfaces, IP and MAC address |
| `clear` | Clear the screen (Windows: `cls`) |
| `history` | Previously typed commands |

- `eth0` = network interface, `lo` = loopback
- **127.0.0.1** = loopback address (the machine talking to itself)
- Windows equivalent for IP: `ipconfig`
- Kali's default shell is zsh; history is saved in `~/.zsh_history`.

### Help
```bash
hostname --help    # short help
man hostname       # full manual (press q to quit)
```

### Ping (connectivity check)
```bash
ping -c 1 google.com   # send 1 packet
ping -c 4 8.8.8.8      # test by IP (no DNS needed)
```
- Uses **ICMP** echo request and reply.
- `0% packet loss` means the connection works.
- On Linux, ping runs until stopped; use `-c`. Windows sends 4 by default.
- `Temporary failure in name resolution` = DNS lookup failed (often no network).
- No reply does not always mean the server is down; some block ICMP.
- Never flood systems you don't own.

---

## 5. Navigation Commands

| Command | Use |
|---|---|
| `pwd` | Print working directory |
| `ls` | List files and folders |
| `ls -l` | Long listing (permissions, owner, size, date) |
| `ls -a` | Include hidden files |
| `ls -la` | Long listing with hidden files |
| `ls /etc` | List another location |
| `cd Downloads` | Go into a folder |
| `cd ..` | Go one level up |
| `cd -` | Go to the previous location |
| `cd /etc` | Jump using a full path |

- In `ls -l`, a line starting with `d` is a directory and `-` is a file.
- Names starting with `.` are hidden.
- Linux is **case sensitive** (`Downloads` is not `downloads`).
- A normal user cannot open `/root` (Permission denied).

---

## 6. Files and Directories

```bash
touch file1                  # create an empty file
touch file1 file2 file3      # create many files
touch .secret                # create a hidden file
mkdir project                # create a directory
mkdir dir1 dir2              # create many directories
cat file1                    # show file contents
```

### Text editors
| Editor | Type | Note |
|---|---|---|
| `mousepad file` | Graphical | Default on Kali |
| `pluma file` | Graphical | Used on Parrot in class |
| `nano file` | Terminal | Available on most Linux systems |

Editors open existing files or create new ones.
**nano:** Ctrl+O then Enter (save), Ctrl+X (exit).

### echo and redirection
```bash
echo "hello"                  # print on screen
echo "hi sumant" > sumant     # write (overwrites old content)
echo "bye sumant" >> sumant   # append
```
- `>` overwrites, `>>` appends. Both create the file if it does not exist.

---

## 7. Copying Files
```bash
cp chini Downloads    # copy the file into Downloads
```
The original stays where it is. (Moving files: next class.)

---

## Practice task
1. Create a folder `practice` and go into it.
2. Create `notes.txt` with one line using `echo`.
3. Append a second line and check with `cat`.
4. Copy it to `~/Downloads` and confirm with `ls ~/Downloads`.

## Quick revision questions
1. Difference between `/` and `/root`?
2. `>` vs `>>`?
3. `cd ..` vs `cd -`?
4. How do you find your IP address in Linux and Windows?
