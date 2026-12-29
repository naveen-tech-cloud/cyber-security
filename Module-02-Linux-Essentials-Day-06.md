# Module 2: Linux Essentials (Day 6)

## Contents
1. locate
2. find
3. grep
4. sed
5. Absolute and Relative Paths

---

## 1. locate
Fast file search using a database.

```bash
sudo updatedb                  # update the database first
locate rockyou.txt
locate -i sshd_config          # ignore case
locate -c ".conf"              # count matches
locate "*.conf" | wc -l        # same idea using a pipe
```
Install if missing: `sudo apt install plocate`

## 2. find
Searches the file system live. Usually pre-installed, so it is useful where `locate` is not available.

```bash
find <where> <conditions>
```

| Command | Finds |
|---|---|
| `sudo find / -type f -name rockyou.txt` | A file by name |
| `sudo find / -type d -name wordlists` | A directory |
| `sudo find / -type f -name "*.conf"` | All `.conf` files (keep the quotes) |
| `find / -iname "readme*"` | Name match, ignoring case |
| `find / -user kali` | Items owned by kali |
| `find / ! -user root` | Items not owned by root |
| `find / -mtime 7` | Modified about 7 days ago (7 to 8 days) |
| `find / -mtime +7` | Modified 8 or more days ago |
| `find / -mtime -7` | Modified within the last 7 days |

- `-type f` = file, `-type d` = directory. Leave out `-type` to get both.
- Add `2>/dev/null` to hide errors.
- Hidden files start with a dot: `-name ".bashrc"`
- Old dates on a new VM usually come from the installed packages.

---

## 3. grep
Prints lines that match a word or pattern.

```bash
grep Stark marvel.txt
grep -i cartel about.txt        # ignore case
grep -w John contacts.txt       # whole word only (not Johnson)
grep "^J" contacts.txt          # lines starting with J
grep "com$" contacts.txt        # lines ending with com
grep "^J.*com$" contacts.txt    # both, in one command
grep "@" contacts.txt > emails.txt
locate "*.nse" | grep ftp       # Nmap FTP scripts
grep "^root:" /etc/passwd       # only the root user's entry
```
- `^` = start of line, `$` = end of line
- `grep -oE '[[:alnum:]._+-]+@[[:alnum:].-]+' file` prints only the email addresses.

### /etc/passwd
`root:x:0:0:root:/root:/usr/bin/zsh`

username : password marker : UID : GID : full name : home : shell

`x` means the password hash is stored in `/etc/shadow`.

---

## 4. sed (stream editor)
Print, delete, search and replace. By default the **original file is not changed**.

### Print
```bash
sed -n '7p' names.txt        # line 7
sed -n '2,5p' names.txt      # lines 2 to 5
sed -n '2p;5p' names.txt     # lines 2 and 5
sed -n '8,$p' names.txt      # line 8 to the end
sed -n '$p' names.txt        # last line
```

### Delete (in output)
```bash
sed '9d' names.txt           # line 9
sed '2,9d' names.txt         # lines 2 to 9
sed '2,$d' names.txt         # line 2 to the end
sed '/leader/d' about.txt    # lines containing "leader"
```

### Search and replace
```bash
sed 's/legal/illegal/' real.txt                      # first match on each line
sed 's/legal/illegal/g' real.txt                     # every match
sed '3s/legal/illegal/' real.txt                     # only line 3
sed '1,3s/legal/illegal/' real.txt                   # lines 1 TO 3 (includes 2)
sed '1s/legal/illegal/;3s/legal/illegal/' real.txt   # only lines 1 and 3
sed 's/leader//' about.txt                           # remove a word
sed 's/^/#/' real.txt                                # add # at the start
sed 's/$/#/' real.txt                                # add # at the end
```
- `illegal` also contains `legal`. Use `\blegal\b` to match only the whole word.
- `#` at the start of a line comments it out in many config files.

### Saving changes
```bash
sed 's/old/new/g' file > newfile       # save to a new file
sed -i.bak 's/old/new/g' file          # edit the file, keep a .bak copy
```
Never use `sed 's/a/b/' file > file`; it empties the file.

---

## 5. Absolute and Relative Paths

| Type | Starts with `/` | Works from | Example |
|---|---|---|---|
| Absolute | Yes | Anywhere | `/usr/share/wordlists/rockyou.txt` |
| Relative | No | Depends on current folder | `share/wordlists/rockyou.txt` (from `/usr`) |

---

## Practice task
1. Find all `.txt` files under your home folder and count them.
2. Print lines 3 to 6 of `/etc/passwd`.
3. Use `grep` to show your own user's entry in `/etc/passwd`.
4. Replace a word in a test file and save it to a new file.

## Quick revision questions
1. `locate` vs `find`?
2. `grep -i` vs `grep -w`?
3. `sed '2,5d'` vs `sed '2d;5d'`?
4. Absolute vs relative path?
