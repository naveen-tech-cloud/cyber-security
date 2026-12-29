# Module 2: Linux Essentials (Day 4)

## Contents
1. Copy, Move, Remove
2. Useful Commands and Shortcuts
3. Package Management
4. Tools from GitHub
5. File Size (truncate)
6. Archiving (tar)

---

## 1. Copy, Move, Remove

| Command | Use |
|---|---|
| `cp Robert Hulk/` | Copy a file into a directory |
| `cp chini bunny` | Copy contents into a new file |
| `cp Javis hs` | Overwrites `hs` if it already exists |
| `cp -r dir1 dir2` | Copy a directory |
| `mv king Peter/` | Move a file |
| `mv hs cs` | Rename a file or directory |
| `rm file1 file2` | Remove files |
| `rmdir Steve` | Remove an **empty** directory |
| `rm -r Hulk` | Remove a directory with its contents |

> ⚠️ `cp` and `mv` overwrite without asking, and `rm` has no recycle bin. Use `-i` to be asked first (`rm -ri folder`).

## 2. Useful Commands and Shortcuts

| Command / Key | Use |
|---|---|
| `cd` | Go to your home directory |
| ↑ / ↓ | Previous commands |
| `Tab` | Auto-complete names |
| `file secret` | Find the real file type (extension may be missing) |
| `xdg-open secret` | Open with the default application |
| `tree` | Show directory structure (`tree -a` includes hidden files) |
| `whatis hydra` | One-line description of a command |
| `whereis hydra` | Location of the program and its manual |

**Running multiple commands**
```bash
hostname ; pwd      # runs both, even if the first fails
hostname && pwd     # runs the second only if the first succeeds
```

---

## 3. Package Management
Installing, updating and removing software.

| Type | Example | Behaviour |
|---|---|---|
| Low-level | `dpkg` (Debian), `rpm` (Red Hat) | Installs a downloaded file; does not fetch dependencies |
| High-level | `apt` (Debian), `yum`/`dnf` (Red Hat) | Downloads from repositories and handles dependencies |

`sudo` runs a command with root privileges.

### dpkg
```bash
sudo dpkg -i package.deb     # install
dpkg --list                  # list installed packages (q to quit)
sudo dpkg -r packagename     # remove, keep config files
sudo dpkg -P packagename     # purge (capital P)
```
- Removal uses the **package name**, not the file name (Angry IP Scanner's package is `ipscan`).
- Dependency error? Run `sudo apt --fix-broken install`.

### apt
**Repository:** an online server that stores packages (like Play Store).
Repository settings: `/etc/apt/sources.list` and `/etc/apt/sources.list.d/`

```bash
sudo apt update                          # refresh the package list
apt-cache search cup                     # search
sudo apt install cup                     # install
sudo apt remove cup                      # remove, keep config files
sudo apt purge cup                       # remove with system config files
apt list --upgradable                    # packages with updates
sudo apt install --only-upgrade hydra    # update one package
```

**Updating the whole Kali system** (recommended by Kali):
```bash
sudo apt update && sudo apt full-upgrade
```
Take a VM snapshot first.

> `apt update` only refreshes the list. It installs nothing and takes no package name.

---

## 4. Tools from GitHub
Use this when a tool is not in the repositories.

1. Search: `toolname github`
2. On the repository page: **Code** → copy the URL.
3. In the terminal (**Ctrl + Shift + V** to paste):
```bash
git clone <repository-url>
cd <folder>
```
Read the `README` for setup steps.

- **Git** is the tool; **GitHub** is the website.
- Anyone can publish on GitHub. Check the author and code before running anything.
- ⚠️ Some class examples are denial-of-service or phishing type tools. Use them only in your own lab or with written permission.

---

## 5. File Size (truncate)
```bash
ls -lh file.txt              # size in readable form
truncate -s 0 file.txt       # empty the file (contents are lost)
truncate -s +60 file.txt     # add 60 null bytes
truncate -s -50 file.txt     # remove 50 bytes from the end
```

## 6. Archiving (tar)
Combines many files into **one file**. Plain `tar` does **not** compress.

```bash
tar -cf avengers.tar Loki Thor Steve    # create
tar -tf avengers.tar                    # list contents
tar -xf avengers.tar                    # extract
tar -czf avengers.tar.gz Loki Thor      # create with gzip compression
```
- `c` create, `x` extract, `t` list, `f` file name, `z` gzip
- Use `file name` to identify an archive with no extension.

---

## Practice task
1. Create three files and archive them into `test.tar`.
2. Delete the originals, extract, and check with `ls`.
3. Install a package with `apt`, run it, then purge it.

## Quick revision questions
1. `cp` vs `mv`?
2. `rmdir` vs `rm -r`?
3. `dpkg` vs `apt`?
4. `apt update` vs `apt full-upgrade`?
5. Archiving vs compression?
