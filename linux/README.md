# Linux and Shell

Everyday terminal commands for files, permissions, processes, logs and networking.

> **Tested with:** Bash on Ubuntu 22.04/24.04. Most commands also work on macOS, WSL and Cygwin, but flags can differ.
> Official docs: run `man COMMAND` or see [man7.org](https://man7.org/linux/man-pages/).

## Navigation and files

| Command | Purpose | Example |
|---|---|---|
| `pwd` | Show current folder | `pwd` |
| `ls` | List files | `ls -lah` (long, all, human sizes) |
| `cd` | Change folder | `cd ~/projects` · `cd ..` · `cd -` (previous) |
| `mkdir` | Make folder | `mkdir -p logs/2026/dec` |
| `cp` | Copy | `cp -r src/ backup/` |
| `mv` | Move or rename | `mv old.txt new.txt` |
| `rm` | Delete | `rm file.txt` · `rm -r folder/` |
| `cat` / `less` | Read a file | `less /var/log/syslog` (press `q` to quit) |
| `head` / `tail` | Start / end of file | `tail -n 50 app.log` · `tail -f app.log` (live) |

> ⚠️ **`rm -rf` has no undo and no recycle bin.** Double-check the path, and never run it with `sudo` on `/` or a variable that might be empty.

## Searching

```bash
grep -rn "ERROR" /var/log/            # find text in files, show line numbers
grep -i "timeout" app.log | wc -l     # count matches, case-insensitive
find . -name "*.py" -mtime -7         # .py files changed in the last 7 days
find /tmp -type f -size +100M         # files bigger than 100 MB
```

## Permissions

```bash
ls -l script.sh            # -rwxr-xr-- = owner / group / others
chmod +x script.sh         # make executable
chmod 644 config.yml       # owner read/write, others read
sudo chown user:group file # change owner
```

| Number | Meaning |
|---|---|
| 7 | read + write + execute |
| 6 | read + write |
| 5 | read + execute |
| 4 | read only |

## Processes and services

```bash
ps aux | grep python       # find running Python processes
top                        # live view (or `htop` if installed)
kill PID                   # ask a process to stop
kill -9 PID                # force stop (last resort)
systemctl status nginx     # check a service
sudo systemctl restart nginx
journalctl -u nginx -n 100 --no-pager   # last 100 log lines for a service
```

## Disk and memory

```bash
df -h          # free disk space per drive
du -sh *       # size of each item in the current folder
free -h        # RAM usage
```

## Networking and troubleshooting

Handy for telecom, DevOps and server work:

| Command | Purpose | Example |
|---|---|---|
| `ping` | Is the host reachable? | `ping -c 4 8.8.8.8` |
| `traceroute` / `tracepath` | Which hops does traffic take? | `traceroute google.com` |
| `ip a` | Show IP addresses | `ip a show eth0` |
| `ip route` | Show routing table | `ip route` |
| `ss` | Open ports / connections | `ss -tulpn` |
| `curl` | Test an HTTP endpoint | `curl -I https://example.com` |
| `dig` / `nslookup` | DNS lookup | `dig +short github.com` |
| `ssh` | Log in to a remote machine | `ssh user@10.0.0.5` |
| `scp` | Copy files over SSH | `scp file.txt user@10.0.0.5:/tmp/` |

## Package management

| Distro | Install | Update everything |
|---|---|---|
| Ubuntu / Debian | `sudo apt install PACKAGE` | `sudo apt update && sudo apt upgrade` |
| Fedora / RHEL | `sudo dnf install PACKAGE` | `sudo dnf upgrade` |
| Arch | `sudo pacman -S PACKAGE` | `sudo pacman -Syu` |
| macOS (Homebrew) | `brew install PACKAGE` | `brew upgrade` |

## Useful links

- [explainshell.com](https://explainshell.com/) — paste any command, see what each part means
- [tldr pages](https://tldr.sh/) — short, practical examples for thousands of commands
- [The Linux Command Line (free book)](https://linuxcommand.org/tlcl.php)
- [ShellCheck](https://www.shellcheck.net/) — finds bugs in shell scripts
