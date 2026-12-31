# Module 3: Linux Administration (Part 2) - Alias, Permissions, SUID

## 1. Alias (short name for a command)
```bash
alias q='whoami'
alias who='whoami; ip a; id'     # many commands
alias install='sudo apt install'
alias                            # list all
unalias q                        # remove
```
Aliases are temporary. To keep them, add the line to `~/.zshrc` (no sudo needed) and reopen the terminal.

## 2. Permissions

| Permission | Number | On a file | On a directory |
|---|---|---|---|
| r (read) | 4 | See contents | List names |
| w (write) | 2 | Change contents | Create, delete, rename (needs x too) |
| x (execute) | 1 | Run it | Enter it (`cd`) |

`ls -l` output: `-rwxr-xr--`
- 1st character: `-` file, `d` directory, `l` link
- Next three: **owner (u)**, then **group (g)**, then **others (o)**
- `ls -ld folder` shows the folder's own permissions.

### chmod with letters
```bash
chmod u+x secret.txt
chmod g+x,o+wx secret.txt
chmod o-rwx secret.txt
chmod a+r secret.txt        # a = all
```

### chmod with numbers
Add the values for owner, group and others.

| Command | Result |
|---|---|
| `chmod 740 f` | rwx r-- --- |
| `chmod 700 f` | rwx --- --- |
| `chmod 774 f` | rwx rwx r-- |
| `chmod 777 f` | everyone has everything (avoid) |

### Scripts
```bash
chmod u+x script
./script
```

### Ownership (needs root)
```bash
sudo chown raj secret.txt            # owner
sudo chown raj:kali secret.txt       # owner and group
```

## 3. SUID (Set User ID)
- A program with SUID runs **with the file owner's permissions**, not the user's.
- Shows as `s` in the owner's execute position. Number: **4**
- Works on compiled programs. Linux **ignores** it on shell scripts.
- It is not always root; it depends on who owns the file.

### Lab demo (own VM only)
```bash
cd ~/Desktop
sudo cp /usr/bin/whoami .
sudo chmod u+s whoami
ls -l whoami
./whoami                    # prints root
rm -f whoami                # clean up
```
The same idea with a copy of `cat` allows reading `/etc/shadow`.

> ⚠️ SUID on root-owned tools is a common **privilege escalation** path. Delete demo copies after practice.

On Kali, `nmap` already gets extra privileges through system configuration, so the class used Parrot for the SUID demo.

## Practice task
1. Create a file where owner = rw, group = r, others = nothing, using numbers.
2. Make a script and run it.

## Quick revision questions
1. What does `x` mean on a directory?
2. `chmod 754` means what?
3. Why is SUID risky?
