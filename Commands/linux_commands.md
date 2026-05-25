# 📂 Linux Basic Commands Reference

> **Section:** 02 — Download → Commands → Linux Basics

---

## 📁 Navigation & Directory Management

| Command | Description |
|---------|-------------|
| `pwd` | Print the current working directory. |
| `ls` | List files and directories in the current directory.
| `ls -l` | Long format listing (permissions, owner, size, date). |
| `ls -a` | Show all files, including hidden (`.`) files. |
| `cd <dir>` | Change directory to `<dir>` (relative or absolute path). |
| `cd ..` | Move up one level. |
| `cd -` | Return to the previous directory. |
| `mkdir <dir>` | Create a new directory named `<dir>`. |
| `mkdir -p <path/to/dir>` | Create nested directories, creating parent directories as needed. |
| `rmdir <dir>` | Remove an empty directory. |
| `rm -r <dir>` | Recursively delete a directory and its contents (use with caution). |

---

## 📄 File Viewing & Editing

| Command | Description |
|---------|-------------|
| `cat <file>` | Concatenate and display the contents of `<file>`. |
| `less <file>` | View `<file>` page‑by‑page, scroll with arrow keys, quit with `q`. |
| `head <file>` | Show the first 10 lines of `<file>`. |
| `head -n 20 <file>` | Show the first 20 lines. |
| `tail <file>` | Show the last 10 lines of `<file>`. |
| `tail -f <file>` | Follow a file in real‑time (useful for logs). |
| `nano <file>` | Simple terminal text editor. |
| `vim <file>` | Powerful modal text editor (press `i` to insert, `Esc` then `:wq` to save & quit). |

---

## 📂 File Operations

| Command | Description |
|---------|-------------|
| `cp <src> <dest>` | Copy file `<src>` to `<dest>`. |
| `cp -r <src_dir> <dest_dir>` | Recursively copy a directory. |
| `mv <src> <dest>` | Move (or rename) file or directory. |
| `rm <file>` | Delete a file. |
| `rm -i <file>` | Interactive delete – prompts before removal. |
| `ln -s <target> <linkname>` | Create a symbolic link. |
| `chmod 755 <file>` | Change permissions (rwxr-xr-x). |
| `chmod u+x <file>` | Add execute permission for the owner. |
| `chown user:group <file>` | Change owner and group. |

---

## 🔍 Searching & Filtering

| Command | Description |
|---------|-------------|
| `grep "pattern" <file>` | Search for *pattern* in `<file>`. |
| `grep -r "pattern" <dir>` | Recursively search within `<dir>`. |
| `find . -name "*.txt"` | Find files named `*.txt` starting from current directory. |
| `locate "filename"` | Quickly locate files (requires `mlocate` database). |
| `awk '{print $1}' <file>` | Print the first column of each line. |
| `sed 's/old/new/g' <file>` | Replace all occurrences of *old* with *new* in `<file>`. |

---

## 📦 Package Management (Debian‑based)

| Command | Description |
|---------|-------------|
| `sudo apt update` | Refresh package index. |
| `sudo apt upgrade` | Upgrade all upgradable packages. |
| `sudo apt install <pkg>` | Install package `<pkg>`. |
| `sudo apt remove <pkg>` | Remove package `<pkg>`. |
| `sudo apt purge <pkg>` | Remove package and its configuration files. |
| `dpkg -i <file.deb>` | Install a local `.deb` package. |
| `apt search <term>` | Search the repositories for `<term>`. |

---

## 🛠️ System Information & Management

| Command | Description |
|---------|-------------|
| `uname -a` | Show kernel and OS information. |
| `cat /etc/os-release` | Display distribution details. |
| `top` | Real‑time view of running processes. |
| `htop` | Improved interactive process viewer (if installed). |
| `ps aux` | List all processes. |
| `kill <PID>` | Terminate process with PID.
| `sudo reboot` | Reboot the system. |
| `sudo shutdown now` | Power off immediately. |
| `df -h` | Show disk usage in human‑readable format. |
| `du -sh <dir>` | Show size of a directory. |
| `free -h` | Display memory usage. |

---

## 🧰 Miscellaneous Useful Commands

- `history` – Show command history.
- `!!` – Repeat the last command.
- `Ctrl + R` – Reverse search through history.
- `clear` – Clear the terminal screen.
- `sudo !!` – Re‑run the previous command with `sudo`.
- `wget <url>` – Download a file from the web (command‑line).
- `curl -O <url>` – Same as `wget` (often pre‑installed).
- `tar -xvf archive.tar.gz` – Extract a tarball.
- `zip -r archive.zip <dir>` – Create a zip archive.
- `unzip archive.zip` – Extract a zip archive.

---

*All commands are presented in a clean, premium‑styled format. Use them as‑is or adapt them to your workflow.*
