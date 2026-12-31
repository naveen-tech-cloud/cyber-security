# Module 3: Linux Administration (Part 5) - Web Logs, Disk, Services, SSH

## 1. Apache and Authentication Logs
```bash
sudo service apache2 start
```
Open `http://<server-IP>` from another device on the same network.

```bash
cd /var/log/apache2
cat access.log
awk '{print $1}' access.log | sort | uniq          # unique visitor IPs
awk '{print $1}' access.log | sort | uniq -c       # requests per IP
awk '{print $1, $4}' access.log > visitors.txt     # IP and time
```
Each entry has: IP, time, request, status code, size, user agent.

**Authentication log** (logins, `su`, `sudo`, failures):
```bash
sudo apt install rsyslog
sudo cat /var/log/auth.log
```
Repeated failures can indicate a password attack.

> A VPN does not make illegal activity legal or guarantee anonymity.

## 2. Disk and Memory

| Command | Shows |
|---|---|
| `free -h` | RAM total, used, free |
| `df -h` | Space per file system |
| `df -h -x tmpfs` | Same, excluding tmpfs |
| `du -sh folder` | Total size of a folder |
| `du -h folder` | Size of each subfolder |
| `ncdu folder` | Interactive view (`sudo apt install ncdu`) |

## 3. Services
```bash
sudo service ssh start      # also: status, stop, restart
sudo netstat -tuln          # listening ports (or: ss -tuln)
```

| Service | Default port |
|---|---|
| SSH | 22 |
| HTTP | 80 |

**IP address** identifies the device; **port** identifies the service on it. A packet carries source IP and port, destination IP and port, and data.

## 4. SSH (Secure Shell)
Gives secure **shell access** to a remote machine.

**Four conditions**
1. Client and server can reach each other.
2. You have the server's IP, username and password.
3. SSH service is running on the server.
4. SSH client is installed on your machine.

```bash
ssh kali@192.168.1.84
ssh -p 2220 user@host       # custom port
exit
```
Connect only with the owner's permission.

### Install SSH server (on the Chu VM)
```bash
sudo apt update
sudo apt install net-tools openssh-server
sudo service ssh start
ifconfig
```
Old, weak-password lab VMs are safest on a **NAT Network** (not Bridged).

## 5. SSH Secure Configuration (continues next class)
1. **Use a supported OS and updated software.** Check `/etc/os-release`. Repositories are listed in `/etc/apt/sources.list`.
2. **Never keep default passwords** (`passwd` to change). This also applies to routers and CCTV cameras.
3. **Hide system details in banners:**

| Location | Shown |
|---|---|
| `/etc/issue` | On the local console before login |
| `/etc/motd` | After login, including SSH |
| `/etc/update-motd.d/` | Scripts that generate login messages |

```bash
sudo nano /etc/issue
sudo nano /etc/motd
sudo chmod -x /etc/update-motd.d/*    # disable scripts (reversible)
```

## 6. Practice Platform: OverTheWire Bandit
Linux command challenges over SSH: **overthewire.org → Wargames → Bandit**
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```
- The level 0 password is on the site.
- Hint: to read a file named `-`, use `cat ./-`
- Do not publish level passwords.

## Quick revision questions
1. `df` vs `du`?
2. What are the four SSH conditions?
3. Why hide login banners?
