# Module 3: Linux Administration (Part 3) - SGID, Sticky Bit, sudo

## 1. SGID (number 2)
Shows as `s` in the group execute position.

- **On a program:** runs with the file's **group** permissions.
- **On a directory:** new files inside get the **directory's group**, not the creator's primary group. Useful for shared team folders.

```bash
mkdir project
sudo chown kali:hs project
sudo chmod 770 project
sudo chmod g+s project
ls -ld project
```

## 2. Sticky Bit (number 1)
- Set on directories. Shows as `t` in the others execute position.
- Files can be deleted or renamed only by the **file owner, directory owner or root**.
- Example: `/tmp`

```bash
chmod 777 shared_folder
chmod o+t shared_folder
ls -ld shared_folder
```

## 3. Special Permissions with Numbers
The first digit: **4** SUID, **2** SGID, **1** sticky.

```bash
chmod 4764 file1
chmod 2774 file2
chmod 1775 directory1
```

**Capital `S` or `T`:** the special bit is set, but the matching `x` permission is missing.

## 4. Finding Special Permissions
```bash
sudo find / -type f -perm -u=s 2>/dev/null    # SUID files
sudo find / -type f -perm -g=s 2>/dev/null    # SGID files
sudo find / -type d -perm -o=t 2>/dev/null    # sticky directories
```
The `-` before `u=s` means "has at least this bit".

## 5. sudo Rights
- On Kali and Ubuntu, members of the **sudo** group can run any command as root.
- Rules are in `/etc/sudoers`. Edit only with **`sudo visudo`**, which checks syntax before saving.
- `sudo -l` shows your sudo rights.

**Rule format:** `who  hosts=(user:group)  commands`

```
%sudo   ALL=(ALL:ALL) ALL                               # group (%)
peter   ALL=(ALL:ALL) ALL                               # one user
peter   ALL=(ALL:ALL) /usr/bin/cat                      # one command
%hs     ALL=(ALL:ALL) /usr/bin/cat, /usr/bin/nmap       # multiple commands
```

```bash
sudo usermod -aG sudo peter     # give sudo (log in again)
sudo gpasswd -d peter sudo      # remove
```

> ⚠️ "Only one command" is not automatically safe. `cat` as root can read any file, and some tools can open a root shell. Give the least access needed and remove demo rules afterwards.

## Practice task
1. Make a shared folder with SGID and create files as two users.
2. Add the sticky bit and try deleting the other user's file.

## Quick revision questions
1. SUID vs SGID vs sticky bit?
2. Why use `visudo`?
3. What does `sudo -l` show?
