# Module 2: Linux Essentials (Day 5)

## Contents
1. Archiving (continued)
2. Compression and Zip
3. Viewing and Processing Files
4. Streams and Redirection
5. Piping
6. Decoding Challenge

---

## 1. Archiving (continued)

```bash
tar -cf backup.tar hacker joker kiri   # create
tar -tf backup.tar                     # list without extracting
tar -rf backup.tar chini               # add a file
tar -xf backup.tar                     # extract
```
`-r` works only on uncompressed `.tar` files.

> ⚠️ `rm -rf *` deletes everything (except hidden files) in the current folder, without asking. Run `pwd` and `ls` first. Never run it in `/` or system folders.

## 2. Compression and Zip
Reduces file size to save space and transfer easily.

```bash
gzip backup.tar           # makes backup.tar.gz (original is replaced)
gzip -d backup.tar.gz     # decompress (same as gunzip)
gzip -dk file.gz          # decompress and keep the .gz
zip backup.zip f1 f2 f3   # combine and compress
unzip -l backup.zip       # list contents
unzip backup.zip          # extract
```

| Tool | Combines files | Compresses |
|---|---|---|
| tar | Yes | No (unless `-z`) |
| gzip / bzip2 | No | Yes |
| zip | Yes | Yes |

- `.tar` = archived, `.gz` = compressed, `.tar.gz` = both
- `zip error: Nothing to do!` usually means the file names are wrong or you are in the wrong folder.
- `truncate` removes content; compression does not lose data.

---

## 3. Viewing and Processing Files

| Command | Use |
|---|---|
| `cat -n file` | Show with line numbers |
| `wc file` | Lines, words, bytes |
| `wc -l file` | Line count only |
| `more file` | Page by page (Space: next page, q: quit) |
| `less file` | Scroll up and down, `/word` to search, q to quit |
| `head file` | First 10 lines |
| `head -15 file` | First 15 lines |
| `tail file` | Last 10 lines |
| `tail -15 file` | Last 15 lines |
| `sort file` | Alphabetical order |
| `sort -r file` | Reverse order |

- `cat -n` and `sort` do not change the original file.
- `wc -l` counts newline characters, so it can show one less than `cat -n` if the last line has no newline.

### rockyou.txt
A common password word list in Kali (about **1.4 crore** lines), used in authorized password testing.
```bash
cd /usr/share/wordlists
sudo gzip -dk rockyou.txt.gz
head rockyou.txt
```

---

## 4. Streams and Redirection

| Stream | Number | Meaning |
|---|---|---|
| stdin | 0 | Input (keyboard by default) |
| stdout | 1 | Normal output |
| stderr | 2 | Error messages |

| Symbol | Use | Example |
|---|---|---|
| `>` | Save output (overwrite) | `date > date.txt` |
| `>>` | Append output | `id >> date.txt` |
| `<` | Take input from a file | `cat < names.txt` |
| `2>` | Save errors | `cat /etc/shadow 2> error.txt` |
| `2>/dev/null` | Discard errors | `find / -name "*.txt" 2>/dev/null` |

- `/dev/null` is a "black hole": anything sent there is discarded.
- `command > all.txt 2>&1` saves output and errors together.
- `sort names.txt > sorted_names.txt` saves sorted output to a new file.

## 5. Piping `|`
Output of one command becomes input of the next.

```bash
cat names.txt | wc -l          # count lines
echo -n "naven" | md5sum       # MD5 hash
echo -n "chini" | sha1sum      # SHA-1 hash
```
> Use `echo -n`. Plain `echo` adds a newline, which changes the hash.

---

## 6. Decoding Challenge (done without AI)
1. The text was in **binary** → converted to plain text (ASCII).
2. The result was **NATO phonetic alphabet** words (Alpha = A, Bravo = B, Charlie = C).
3. Taking the first letter of each word revealed the message and the flag.

**Lesson:** identify the format first; data can be encoded in several layers.

---

## Practice task
1. Archive three files, add a fourth, and list the contents.
2. Compress and decompress the archive.
3. Save the last 5 lines of `/etc/passwd` to a file using `>`.
4. Count files in `/etc` using `ls /etc | wc -l`.

## Quick revision questions
1. `tar` vs `gzip` vs `zip`?
2. `more` vs `less`?
3. `>` vs `>>` vs `2>`?
4. What is `/dev/null`?
5. What does a pipe do?
