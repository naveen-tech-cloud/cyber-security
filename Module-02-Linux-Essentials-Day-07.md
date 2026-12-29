# Module 2: Linux Essentials (Day 7, final)

## Contents
1. cut and awk
2. uniq, split, comm
3. Variables
4. Shell History, Configuration and Banner
5. VirtualBox Network Modes
6. EC-Council Certifications

---

## 1. cut and awk

### cut
```bash
cut -c 1 names.txt             # 1st character of each line
cut -c 1-5 names.txt           # characters 1 to 5
cut -d ':' -f 1 /etc/passwd    # usernames
cut -d ':' -f 1,6 /etc/passwd  # usernames and home folders
```
`-c` characters, `-d` delimiter, `-f` field

### awk
```bash
awk '{print $2}' names.txt              # 2nd column (space is default)
awk -F ':' '{print $1, $6}' /etc/passwd # custom delimiter
ls -l | awk '{print $9}'                # file names
ls -l | awk '{print $NF}'               # last field of every line
```
- `cut` struggles with uneven spacing (as in `ls -l`); `awk` handles it.
- `$NF` also prints the last value of the `total` line.
- Names containing spaces get split.

## 2. uniq, split, comm

```bash
sort names.txt | uniq -d         # show repeated lines
sort names.txt | uniq            # remove duplicates
split -l 5 names.txt             # 5 lines per file: xaa, xab, xac...
comm file1.txt file2.txt         # compare two sorted files
```
- `uniq` only detects **adjacent** duplicates, so sort first.
- `comm` columns: only in file1 | only in file2 | in both. Files must be sorted.

---

## 3. Variables
```bash
a=10
name="Your Name"       # no spaces around =
echo $a
echo "My name is $name"
env                    # list environment variables
```

| Variable | Holds |
|---|---|
| `$HOME` | Home directory |
| `$USER` | Current username |
| `$SHELL` | Default login shell |
| `$PATH` | Folders searched for commands |

---

## 4. Shell History, Configuration and Banner

| Shell | History | Configuration |
|---|---|---|
| zsh (Kali default) | `~/.zsh_history` | `~/.zshrc` |
| bash | `~/.bash_history` | `~/.bashrc` |

### Add a banner
Back up first:
```bash
cp ~/.zshrc ~/.zshrc.bak
nano ~/.zshrc
```
Add at the **end** of the file:
```bash
cat << 'EOF'
 /\_/\
( o.o )
 > ^ <
EOF
echo "Hey there, I am $USER"
```
The `cat << 'EOF'` method keeps ASCII art with quotes or backslashes from breaking.

If the config file gets damaged: `cp ~/.zshrc.bak ~/.zshrc` or `cp /etc/skel/.zshrc ~/`

### "corrupt history file" error
```bash
mv ~/.zsh_history ~/.zsh_history_bad
strings ~/.zsh_history_bad > ~/.zsh_history
fc -R ~/.zsh_history
```
To empty the history: `truncate -s 0 ~/.zsh_history`

---

## 5. VirtualBox Network Modes

An **IP address** identifies a device on a network (`ip a` on Linux, `ipconfig` on Windows).

| Mode | VM ↔ VM | VM → Internet / LAN | LAN → VM |
|---|---|---|---|
| Bridged | Yes | Yes | Yes |
| NAT Network | Yes (same NAT network) | Yes | No (without port forwarding) |
| NAT | No | Yes | No (without port forwarding) |
| Host-only | Yes (same host-only network) | No | No |

- **Bridged:** VM gets an IP from your router, like a separate real device.
- **NAT Network:** VMs share a virtual router.
- **NAT:** each VM has its own virtual router, so two VMs can show the same IP.

> ⚠️ NAT and NAT Network block **incoming** connections only. A VM can still **send** traffic to devices on your LAN and the internet, so an attack tool can still reach them. For full isolation use Host-only or Internal Network.

**Create a NAT Network:** File → Tools → Network Manager → NAT Networks → Create → IPv4 prefix `10.10.10.0/24` → Apply.

**Safe lab choice:** Kali and Metasploitable 2 on the same **NAT Network**.

**Ping:** a reply proves communication. No reply does not prove a device is down.

---

## 6. EC-Council Certifications (as explained in class)

| Exam | Format | Duration |
|---|---|---|
| CEH (Certified Ethical Hacker) | 125 MCQs, proctored | 4 hours |
| CSA (Certified SOC Analyst) | 100 MCQs, proctored | 3 hours |
| CPENT | Practical, open book, report within 7 days | 24 hours (or 2 × 12) |

- Class guidance: score above 70%. CPENT with 90%+ also earns **LPT**.
- CEH's passing score varies by exam form.
- Certifications are valid for 3 years, with renewal fees and credits.
- Check eligibility, price and current rules on **eccouncil.org** before registering.

---

## Practice task
1. Print only usernames and shells from `/etc/passwd`.
2. Find duplicate lines in a test file.
3. Add your own banner to `~/.zshrc`.
4. Ping one VM from another on a NAT Network.

## Quick revision questions
1. `cut` vs `awk`?
2. Why sort before `uniq`?
3. Bridged vs NAT Network vs NAT?
4. Where are zsh history and configuration stored?
