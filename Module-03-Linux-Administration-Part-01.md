# Module 3: Linux Administration (Part 1) - Users and Groups

## 1. User and Group IDs

| ID range | Belongs to |
|---|---|
| 0 | root |
| 1 - 999 | System and service accounts |
| 1000 and above | Normal users |

- **Primary group:** created with the user, same name as the user.
- **Secondary groups:** other groups the user is added to.

```bash
whoami              # current user
id kali             # UID, GID, groups
groups kali         # groups only
```

## 2. Important Files

| File | Contains |
|---|---|
| `/etc/passwd` | User accounts (readable by all) |
| `/etc/shadow` | Password hashes and password ageing (root only) |
| `/etc/group` | Groups and members |
| `/etc/gshadow` | Group password hashes |

**passwd fields:** `username:x:UID:GID:details:home:shell`

In `shadow`, `*` or `!` means no usable password.

- Passwords are stored as **hashes**, not plain text.
- **Data breach:** an attacker gets data from a company database. Check your email at haveibeenpwned.com and change reused passwords.

## 3. User Management

| Command | Use |
|---|---|
| `sudo adduser chini` | Creates user with password, home and bash |
| `sudo useradd raj` | Creates account only (no password, no home) |
| `sudo useradd -m -s /bin/bash naven` | With home folder and bash |
| `sudo passwd raj` | Set or change password |
| `su chini` | Switch user |
| `sudo su` | Become root |
| `sudo deluser chini` | Delete user, keep home |
| `sudo deluser --remove-home naven` | Delete user and home |
| `sudo userdel -r raj` | Delete user and home |

A normal user cannot enter another user's home (default permissions). root can.

## 4. Group Management

| Command | Use |
|---|---|
| `sudo addgroup hs` / `sudo groupadd hs` | Create group |
| `sudo groupdel hs` | Delete group |
| `sudo gpasswd cs` | Set group password |
| `sudo gpasswd -r cs` | Remove group password |
| `sudo usermod -aG csp raj` | Add user to a group |
| `sudo usermod -aG cs,csp raj` | Add to many groups (no space after comma) |
| `sudo usermod -g csp hulk` | Change **primary** group |
| `sudo gpasswd -d raj csp` | Remove user from a group |

> ⚠️ Always use `-aG`. `-G` without `-a` replaces all secondary groups, and you can lose sudo access.

## 5. Disable and Enable Accounts

```bash
sudo passwd -S hulk        # P = usable password, L = locked, NP = no password
```

| Method | Disable | Enable |
|---|---|---|
| Lock password | `sudo usermod -L hulk` | `sudo usermod -U hulk` |
| Change shell | `sudo usermod -s /usr/sbin/nologin hulk` (or `/bin/false`) | `sudo usermod -s /bin/bash hulk` |
| Account expiry | `sudo chage -E 2026-12-22 hulk` (past date) | `sudo chage -E -1 hulk` |

- `sudo chage -l hulk` shows ageing details.
- Expiry is the clearest method: the user is told the account has expired.
- Locking the password does not block SSH key login. For a leaked or departed account, also expire it.

## Practice task
1. Create a user and a group, add the user, and verify with `id`.
2. Disable the account using all three methods and enable it again.

## Quick revision questions
1. `adduser` vs `useradd`?
2. Primary vs secondary group?
3. Why are hashes kept in `/etc/shadow`?
