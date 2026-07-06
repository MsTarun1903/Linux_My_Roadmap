# Linux for DevOps — Your Study Plan

> A 6-week foundation-building phase using your Ubuntu Server VM on VirtualBox
> Mentor: Morgan, Staff DevOps Engineer

---

## Table of Contents

1. [Why This Phase Matters](#1-why-this-phase-matters)
2. [How to Use This Document](#2-how-to-use-this-document)
3. [Environment Setup — Getting Your VM Ready](#3-environment-setup--getting-your-vm-ready)
4. [The 6-Week Schedule (At a Glance)](#4-the-6-week-schedule-at-a-glance)
5. [Week 1 — Terminal and Filesystem Fundamentals](#5-week-1--terminal-and-filesystem-fundamentals)
6. [Week 2 — Users, Permissions, and Package Management](#6-week-2--users-permissions-and-package-management)
7. [Week 3 — Text Processing, Editors, and Environment](#7-week-3--text-processing-editors-and-environment)
8. [Week 4 — Processes, systemd, and Services](#8-week-4--processes-systemd-and-services)
9. [Week 5 — Linux Networking Essentials](#9-week-5--linux-networking-essentials)
10. [Week 6 — Disk, Cron, Logs, and Troubleshooting](#10-week-6--disk-cron-logs-and-troubleshooting)
11. [Daily and Weekly Time Allocation](#11-daily-and-weekly-time-allocation)
12. [Resources](#12-resources)
13. [Progress Tracking Checklist](#13-progress-tracking-checklist)
14. [What Comes After Linux](#14-what-comes-after-linux)

---

## 1. Why This Phase Matters

Linux isn't "an operating system" for DevOps work — it's the environment. Every AWS EC2 instance you'll launch, every Docker container you'll run, every Kubernetes pod, every CI runner, every production server — they all run Linux underneath. When something breaks in production at 2am, you don't have a GUI. You have a black terminal and dwindling time.

Your senior engineer was right to put this first. Cert holders who skip Linux fluency plateau fast because they can't debug what's actually happening — they just know that "the deploy failed" without being able to trace it. You're going to build the foundation that lets you actually understand what your systems are doing.

This phase is 6 weeks of what will feel like slow, unglamorous work. It's the most valuable 6 weeks in your entire DevOps journey. I mean that literally.

---

## 2. How to Use This Document

Same study loop as the AWS plan:

1. Read the concept
2. Do the hands-on exercises on your Ubuntu Server VM
3. Write recall — close the source, write everything you remember
4. When you can explain it out loud without notes, move on

**Important note on your Git Bash experience:** Git Bash on Windows emulates a Unix shell but underneath it's still Windows. Permissions aren't real. There's no package manager. There's no systemd, no cron, no /etc/hosts that anything reads. So when you start on Ubuntu Server, expect a few "wait, why doesn't this work?" moments. That's fine — you're now on real Linux. This is what you actually need to learn.

The commands you know from Git Bash (`cd`, `ls`, `mkdir`, `rm`) will work. Almost everything else is new territory.

---

## 3. Environment Setup — Getting Your VM Ready

Before Week 1, spend an evening getting your setup right. Saves you hours of pain later.

### VirtualBox network configuration

Your VM by default uses NAT, which gives it internet access but makes SSH from your Windows host difficult. Two options — pick one:

**Option A (recommended for beginners): Add a Host-Only Adapter**

1. Shut down the VM
2. VirtualBox Manager → File → Host Network Manager → create a new Host-Only Network if none exists
3. Select your VM → Settings → Network
4. Adapter 1: leave as NAT (this is your internet)
5. Adapter 2: enable it, set to Host-Only Adapter, select the network you created
6. Boot the VM

Inside the VM, check with `ip addr` — you should see two interfaces (typically `enp0s3` for NAT and `enp0s8` for host-only). On Ubuntu Server 24.04, the second interface may not get an IP automatically. If not, edit `/etc/netplan/50-cloud-init.yaml` (or the file that's there) to add DHCP for the second interface, then run `sudo netplan apply`.

**Option B (simpler if your home network supports it): Bridged Adapter**

Change Adapter 1 from NAT to Bridged Adapter. The VM gets its own IP on your home network and you SSH directly. Less isolated but much simpler.

### SSH from Windows to your VM

Windows 10/11 has OpenSSH built in. Open **Windows Terminal** (install from Microsoft Store if needed), and connect:

```bash
ssh yourusername@your-vm-ip
```

Do all your work this way — not through the VirtualBox console window. Copy/paste actually works, the terminal is bigger, and it's the same experience you'll have with real cloud servers later.

### Snapshots are your safety net

Before doing anything risky (installing something big, editing system config), take a snapshot: right-click VM in VirtualBox Manager → Snapshots → Take. If you break the system, restore in seconds. This is one of the biggest advantages of learning on a VM.

**Take an initial snapshot right now, before you start Week 1. Call it "fresh-install."**

---

## 4. The 6-Week Schedule (At a Glance)

| Week | Focus | Key Skills |
|---|---|---|
| 1 | Terminal and Filesystem | Navigation, file ops, viewing files, getting help |
| 2 | Users, Permissions, Packages | Users, groups, chmod, sudo, apt, SSH keys |
| 3 | Text Processing and Editors | grep, sed, awk, vim/nano, environment vars |
| 4 | Processes and systemd | ps, top, kill, systemctl, journalctl |
| 5 | Linux Networking | ip, ss, curl, dig, ufw, /etc/hosts |
| 6 | Disk, Cron, Logs | df, du, cron, /var/log, troubleshooting |

---

## 5. Week 1 — Terminal and Filesystem Fundamentals

### Concepts

- The shell (bash) and what it does — a program that reads your commands and executes them
- Prompt anatomy: `user@hostname:~$` — user, host, current directory, prompt symbol
- Absolute vs relative paths (`/home/user/file` vs `./file`)
- **Filesystem Hierarchy Standard (FHS)** — every Linux system follows this layout:
  - `/` — root of everything
  - `/etc` — system configuration files
  - `/home` — user home directories
  - `/var` — variable data (logs, databases, mail)
  - `/var/log` — log files live here
  - `/tmp` — temporary files, cleared on reboot
  - `/usr` — user applications and libraries
  - `/opt` — optional third-party software
  - `/root` — the root user's home directory (not the same as `/`)
  - `/bin`, `/sbin` — essential binaries
  - `/dev` — device files
  - `/proc` — kernel and process info (virtual)
- Hidden files (dotfiles) — anything starting with `.` is hidden from `ls` by default
- Symbolic links (`ln -s`) vs hard links
- Tab completion, command history, keyboard shortcuts (`Ctrl+A`, `Ctrl+E`, `Ctrl+R`, `Ctrl+L`)
- Man pages, `--help`, `apropos`

### Commands to master

`pwd`, `cd` (with `-`, `..`, `~`), `ls` (with `-l`, `-a`, `-h`, `-lh`, `-lt`, `-R`), `mkdir` (with `-p`), `rmdir`, `rm` (with `-r`, `-f`, and understanding why `rm -rf` is dangerous), `cp` (with `-r`), `mv`, `touch`, `cat`, `less`, `more`, `head`, `tail`, `tail -f`, `file`, `stat`, `which`, `whereis`, `man`, `apropos`, `history`

### Hands-on exercises

1. SSH into your VM from Windows Terminal. Use only the SSH terminal, no VirtualBox console.
2. Take a tour of the filesystem. Navigate to every major directory listed above. Look inside `/etc`, `/var/log`, `/proc`. Don't touch anything — just look.
3. Create a nested directory structure: `mkdir -p ~/projects/week1/notes/day1`. Then navigate through it using only `cd` and tab completion.
4. Run `ls -la` in your home directory. Identify every dotfile. View `~/.bashrc` with `less`.
5. Create a file with `touch test.txt`. Copy it with `cp`, rename it with `mv`, then delete it.
6. Open two SSH sessions to the VM. In one: `tail -f /var/log/syslog`. In the other, do things (SSH in as another user, install a package). Watch the log stream in real time.
7. Read `man ls` — actually read it. Learn 5 new flags you didn't know. Try them.
8. Use `Ctrl+R` to search your command history for a command you ran earlier.

### Recall checkpoint

- What does `~` mean? What does `-` mean when used with `cd`?
- What's the difference between `/etc`, `/var`, and `/usr`?
- What does `ls -la` show that plain `ls` doesn't?
- What's a dotfile and why are they hidden?
- What would `rm -rf /` do, and why should you never type it?
- Where do system log files live?

---

## 6. Week 2 — Users, Permissions, and Package Management

### Concepts

- Linux is multi-user by design. Every file has an owner (user), a group, and permissions for owner/group/others.
- **Users and UIDs** — every user has a numeric ID; root is UID 0. Regular users start at UID 1000.
- Key files:
  - `/etc/passwd` — user info (readable by everyone)
  - `/etc/shadow` — password hashes (root only)
  - `/etc/group` — group definitions
- **Permissions** — read (r=4), write (w=2), execute (x=1) — for owner, group, others
  - `rwxr-xr-x` means owner has rwx, group has rx, others have rx
  - Numeric equivalent: 755
- **Symbolic notation:** `chmod u+x file` (add execute for user), `chmod go-w file` (remove write for group and others)
- **chown, chgrp** — change file ownership
- **sudo** — run commands as another user (usually root). Members of the `sudo` group can sudo. Configured in `/etc/sudoers` (edit with `visudo`, never directly).
- **SSH keys** — asymmetric key-pair authentication. More secure than passwords, and enables automation.

### Package management on Ubuntu

- `sudo apt update` — refresh package lists from repositories
- `sudo apt upgrade` — install available updates
- `sudo apt install <package>` — install
- `sudo apt remove <package>` — uninstall (keeps config files)
- `sudo apt purge <package>` — uninstall including config
- `apt search <term>` — find packages
- `apt show <package>` — package details
- `dpkg -l | grep <term>` — list installed packages matching a term
- `sudo apt autoremove` — remove orphaned dependencies

### Hands-on exercises

1. Read `/etc/passwd`. Understand each field: `username:x:UID:GID:comment:home:shell`.
2. Create a new user: `sudo adduser testuser`. Log in as that user with `su - testuser`. Log back out with `exit`.
3. Verify your primary user is in the sudo group: `groups yourusername`. If not: `sudo usermod -aG sudo yourusername`, then log out and back in.
4. Practice permissions on a test file:
   - `touch practice.txt`
   - `ls -l practice.txt` — note the permissions
   - `chmod 700 practice.txt` — check with `ls -l`
   - `chmod 644 practice.txt` — check
   - `chmod g+w practice.txt` — check
   - `chmod o-r practice.txt` — check
5. Change ownership: `sudo chown testuser:testuser practice.txt`. Try to open it as your regular user — you can't (unless permissions allow). Try with sudo — you can.
6. **Set up SSH keys from Windows to your VM (very important):**
   - On Windows Terminal (host machine): `ssh-keygen -t ed25519` — accept defaults
   - Copy the public key to the VM. Simplest way from Windows:
     ```
     type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh yourusername@vm-ip "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys"
     ```
   - SSH again — no password prompt this time. This is the standard way engineers work with servers.
7. Package management:
   - `sudo apt update && sudo apt upgrade -y`
   - Install: `sudo apt install htop tree curl net-tools -y`
   - Try each: `htop`, `tree ~`, `curl https://example.com`, `ifconfig` (from net-tools)
   - Remove: `sudo apt purge net-tools -y`

### Recall checkpoint

- What does `chmod 755` mean in words?
- What's the difference between `apt remove` and `apt purge`?
- Why is SSH key auth more secure than password auth?
- What controls who can use `sudo`?
- If a file is `-rw-r--r--`, which permission is missing from all users?
- Where does apt get packages from?

---

## 7. Week 3 — Text Processing, Editors, and Environment

### Concepts

**Everything on Linux is text.** Config files, logs, command output, system state — text. Getting good at manipulating text is core DevOps skill.

**Redirections and pipes:**
- `>` — redirect stdout to file (overwrite)
- `>>` — redirect stdout to file (append)
- `<` — redirect stdin from file
- `|` — pipe stdout of one command to stdin of next
- `2>` — redirect stderr
- `2>&1` — send stderr to same place as stdout
- `&>` — redirect both stdout and stderr

**Text tools:**
- `grep` — find lines matching a pattern. Learn basic regex.
- `sed` — stream editor, mainly for substitution
- `awk` — field-based text processing
- `sort`, `uniq`, `wc`, `cut`, `tr`
- `less` for viewing (with `/` to search, `q` to quit)

**Editors:**
- `nano` — beginner-friendly. Use it initially. Controls are shown at the bottom.
- `vim` — everywhere in DevOps land. Learn enough to survive:
  - Start in normal mode
  - `i` to enter insert mode
  - `Esc` to leave insert mode
  - `:w` to save
  - `:q` to quit
  - `:wq` to save and quit
  - `:q!` to quit without saving
  - `/searchterm` to search
  - `dd` to delete a line (in normal mode)

**Environment variables:**
- Predefined: `PATH`, `HOME`, `USER`, `PWD`, `SHELL`
- Set temporarily: `export VAR=value`
- Set permanently: add to `~/.bashrc` (or `~/.profile`)
- View: `env` (all) or `echo $VAR` (one)

**Aliases** — shortcuts for long commands, defined in `~/.bashrc`. Example: `alias ll='ls -la'`

### Hands-on exercises

1. **Redirections:**
   - `ls -la > files.txt` — save output to file
   - `cat files.txt`
   - `ls /nonexistent 2> errors.txt` — capture only errors
   - `date >> files.txt` — append current date
   - `ls /etc /nonexistent > out.txt 2>&1` — capture both to one file
2. **Pipes:**
   - `cat /etc/passwd | grep bash` — find users using bash shell
   - `ls -la /etc | wc -l` — count entries
   - `history | grep sudo | tail -20` — last 20 sudo commands
   - `ps aux | grep ssh` — find ssh processes
3. **grep:**
   - `grep root /etc/passwd`
   - `grep -i "error" /var/log/syslog` (case insensitive)
   - `grep -v "^#" /etc/ssh/sshd_config` (invert: show non-comment lines)
   - `grep -r "listen" /etc/nginx/` (recursive — install nginx first if needed)
   - `grep -c "sshd" /var/log/auth.log` (count matches)
4. **awk basics:**
   - `awk -F: '{print $1}' /etc/passwd` — print usernames
   - `awk -F: '{print $1, $7}' /etc/passwd` — usernames and shells
   - `awk -F: '$3 >= 1000 {print $1}' /etc/passwd` — regular users only
5. **sed basics:**
   - `echo "hello world" | sed 's/world/linux/'` — substitute once
   - `echo "one two one" | sed 's/one/ONE/g'` — substitute globally
   - `sed -i 's/oldtext/newtext/g' file.txt` — in-place (careful — no undo)
6. **Vim survival drill:**
   - `vim newfile.txt`
   - Press `i`, type "Hello from vim", press `Esc`
   - Type `:wq` and press Enter
   - Reopen: `vim newfile.txt`. Verify text is there. `:q` to leave.
   - Do this 10 times until it's automatic.
7. **Environment variables:**
   - `echo $PATH` — see your PATH
   - `export MYVAR="hello"`
   - `echo $MYVAR`
   - Open a new SSH session — `echo $MYVAR` — it's gone (temporary)
   - Add `export MYVAR="hello"` to end of `~/.bashrc`, then `source ~/.bashrc`
   - Add alias: at end of `~/.bashrc`, add `alias ll='ls -la'`. Reload. Use `ll`.

### Recall checkpoint

- What's the difference between `>` and `>>`?
- Write a command that finds every line in `/etc/passwd` containing "bash" and prints only the username.
- How do you exit vim without saving?
- Where do you put changes to `PATH` that should persist?
- What does `2>&1` mean?
- What does `sed -i` do that plain `sed` doesn't?

---

## 8. Week 4 — Processes, systemd, and Services

### Concepts

**Processes** — running programs. Each has a PID (process ID) and a parent PID (PPID).

**Process states:** running, sleeping, stopped, zombie.

**Key commands:**
- `ps aux` or `ps -ef` — snapshot of all processes
- `top` — live process viewer
- `htop` — nicer version of top (install with `sudo apt install htop`)
- `pgrep <name>` — get PID by name
- `pidof <name>` — same idea

**Killing processes and signals:**
- `kill PID` — sends TERM signal (polite termination, allows cleanup)
- `kill -9 PID` — sends KILL signal (immediate force kill, no cleanup — last resort)
- `kill -HUP PID` — reload config
- `killall <name>` — kill by process name
- Common signals: TERM (15), KILL (9), HUP (1), INT (2)

**Foreground and background:**
- `&` at end runs in background: `long-script.sh &`
- `Ctrl+Z` suspends current foreground process
- `bg` resumes suspended process in background
- `fg` brings background process to foreground
- `jobs` lists background jobs
- `nohup command &` — runs command that survives your logout

**systemd** — the init system on modern Ubuntu. Controls services.

Key commands (all take `sudo`):
- `systemctl start <service>` — start now
- `systemctl stop <service>` — stop now
- `systemctl restart <service>` — stop + start
- `systemctl reload <service>` — reload config without restart (not all services support this)
- `systemctl status <service>` — is it running? recent logs?
- `systemctl enable <service>` — start at boot
- `systemctl disable <service>` — don't start at boot
- `systemctl daemon-reload` — reload systemd itself after adding/modifying unit files

**journalctl** — view logs from systemd:
- `journalctl -u <service>` — logs for a service
- `journalctl -u <service> -f` — follow live
- `journalctl -u <service> --since today`
- `journalctl -xe` — recent errors with context (very useful for debugging)

**Unit files** live in `/etc/systemd/system/` (your custom ones) and `/lib/systemd/system/` (system-provided).

### Hands-on exercises

1. **Explore processes:**
   - `ps aux | head -20` — first 20 processes
   - `ps aux | grep sshd` — find sshd
   - `ps aux --sort=-%mem | head -10` — top 10 by memory
2. **htop:**
   - `sudo apt install htop -y`
   - `htop` — explore the interface
   - Press `F6` to sort by different columns
   - Press `F10` to quit
3. **Background jobs:**
   - `sleep 300 &` — sleep 5 min in background
   - `jobs` — see it
   - `kill %1` — kill job number 1
4. **Install and manage nginx:**
   - `sudo apt install nginx -y`
   - `sudo systemctl status nginx` — should be active
   - `curl localhost` — you should see the default nginx welcome page
   - `sudo systemctl stop nginx`
   - `curl localhost` — connection refused
   - `sudo systemctl start nginx`
   - `curl localhost` — works again
   - `sudo systemctl disable nginx` — won't start at boot
   - `sudo systemctl enable nginx` — will start at boot
5. **Watch logs live:**
   - Terminal 1: `sudo journalctl -u nginx -f`
   - Terminal 2: `curl localhost` a few times
   - Watch access logs appear in terminal 1
6. **Write your first systemd service (great confidence builder):**
   - Create the script: `sudo vim /usr/local/bin/hello.sh` with this content:
     ```bash
     #!/bin/bash
     while true; do
       echo "Hello, $(date)" >> /tmp/hello.log
       sleep 10
     done
     ```
   - Make it executable: `sudo chmod +x /usr/local/bin/hello.sh`
   - Create the service: `sudo vim /etc/systemd/system/hello.service`:
     ```ini
     [Unit]
     Description=Hello service that writes to a log
     After=network.target

     [Service]
     ExecStart=/usr/local/bin/hello.sh
     Restart=always
     User=root

     [Install]
     WantedBy=multi-user.target
     ```
   - `sudo systemctl daemon-reload`
   - `sudo systemctl start hello`
   - `sudo systemctl status hello` — should be active
   - `tail -f /tmp/hello.log` — watch it write every 10 seconds
   - `sudo systemctl stop hello`
   - `sudo systemctl disable hello`

### Recall checkpoint

- What's the difference between `kill` and `kill -9`?
- What signal does `kill` send by default?
- How do you make a service start automatically at boot?
- Where does journalctl get its data?
- What's the difference between `systemctl restart` and `systemctl reload`?
- If a service crashes, what's the first command you'd run?

---

## 9. Week 5 — Linux Networking Essentials

This is Linux-specific networking (the tools and configuration). The deeper conceptual networking (OSI, TCP/IP, subnetting) comes in the next phase.

### Concepts

**Network interfaces:**
- `enp0s3`, `eth0`, `wlan0` — physical/virtual interfaces
- `lo` — loopback (127.0.0.1)
- Each interface has an IP (sometimes)

**Modern `ip` command replaces older `ifconfig`:**
- `ip addr show` — IPs on interfaces
- `ip route show` — routing table
- `ip link show` — interface status

**Testing connectivity:**
- `ping <host>` — ICMP echo
- `curl <url>` — HTTP request
- `curl -I <url>` — HTTP HEAD (headers only)
- `wget <url>` — download file
- `traceroute <host>` — show network path (may need install)

**DNS lookup:**
- `dig <domain>` — full DNS info
- `dig +short <domain>` — just the answer
- `dig MX <domain>` — mail records
- `nslookup <domain>` — older, still common
- `/etc/hosts` — local hostname overrides (checked before DNS)
- `/etc/resolv.conf` — DNS server config

**Ports and listening services:**
- `ss -tulpn` — modern replacement for netstat
  - `-t` TCP, `-u` UDP, `-l` listening, `-p` process, `-n` numeric
- `sudo lsof -i :80` — what's using port 80

**Firewall — ufw (Uncomplicated Firewall):**
- `sudo ufw status`
- `sudo ufw allow 22` (or `sudo ufw allow ssh`)
- `sudo ufw allow 80`
- `sudo ufw enable`
- `sudo ufw deny <port>`
- `sudo ufw delete allow 80`

**⚠️ Golden rule: before enabling ufw, always allow SSH first — otherwise you'll lock yourself out.**

### Hands-on exercises

1. **Explore your VM's network:**
   - `ip addr show` — identify interfaces and IPs
   - `ip route show` — where's your default gateway?
   - `cat /etc/resolv.conf` — which DNS servers?
2. **Test connectivity:**
   - `ping -c 4 google.com` — 4 ping packets to google
   - `ping -c 4 8.8.8.8` — 4 ping packets to Google DNS
   - If the second works but the first doesn't, DNS is broken
   - `curl -I https://google.com`
3. **DNS:**
   - `dig google.com`
   - `dig +short github.com`
   - `dig MX gmail.com` — Gmail's mail servers
4. **Local hostname override:**
   - `sudo vim /etc/hosts`, add: `127.0.0.1  myserver.local`
   - `ping -c 2 myserver.local` — resolves to localhost
5. **Listening ports:**
   - `sudo ss -tulpn`
   - Identify sshd on port 22, nginx on port 80 (if you installed it earlier)
6. **Firewall (⚠️ careful — allow SSH first):**
   - `sudo ufw status verbose`
   - `sudo ufw allow ssh`
   - `sudo ufw allow http`
   - `sudo ufw enable` — read the warning, confirm
   - `sudo ufw status numbered`
7. **Real troubleshooting scenario:**
   - From Windows, try to open `http://your-vm-ip` in a browser
   - If it doesn't work, walk through:
     - Is nginx running? (`sudo systemctl status nginx`)
     - Is anything listening on port 80? (`sudo ss -tulpn | grep 80`)
     - Is port 80 open in ufw? (`sudo ufw status`)
     - Is the VM's IP reachable from Windows? (open Windows Terminal, `ping vm-ip`)
   - This diagnostic flow is a core DevOps skill. Practice it until it's second nature.

### Recall checkpoint

- Which does Linux check first for hostname resolution — `/etc/hosts` or DNS?
- What's the difference between `ping` failing and `curl` failing?
- How do you find out which process is listening on port 8080?
- What's the purpose of `/etc/resolv.conf`?
- If you enable ufw without allowing SSH first, what happens? Why?

---

## 10. Week 6 — Disk, Cron, Logs, and Troubleshooting

### Concepts

**Disk usage:**
- `df -h` — filesystem usage (human-readable)
- `du -sh <dir>` — total size of a directory
- `du -sh *` — size of each item in current directory
- `du -sh * | sort -h` — sorted by size

**Block devices:**
- `lsblk` — list disks and partitions
- `mount` — show mounted filesystems, or mount new ones
- `umount` — unmount
- `/etc/fstab` — persistent mount configuration

**Cron — scheduled tasks:**
- `crontab -e` — edit your cron table
- `crontab -l` — list your cron jobs
- Format: `minute hour day-of-month month day-of-week command`
  - `0 3 * * *` — daily at 3:00 AM
  - `*/15 * * * *` — every 15 minutes
  - `0 0 * * 0` — every Sunday at midnight
  - `30 2 1 * *` — 2:30 AM on the 1st of every month
- `/etc/crontab` — system-wide cron
- Cron output goes to email (or nowhere on servers without mail); redirect explicitly to log files

**systemd timers** — modern alternative to cron. Know they exist; cron is fine to start.

**Log files (all in `/var/log`):**
- `syslog` — general system log
- `auth.log` — authentication events (SSH, sudo)
- `kern.log` — kernel messages
- `nginx/access.log`, `nginx/error.log` — nginx (if installed)
- Systemd journal (via `journalctl`)

**Log rotation:** `logrotate` runs daily to rotate and compress old logs. Configured in `/etc/logrotate.d/`. Know it exists.

### Troubleshooting workflow (the DevOps mindset)

When something breaks:

1. **What are the symptoms?** Exactly. "It doesn't work" is not a symptom. "Curl returns 502" is a symptom.
2. **Check the logs.** `journalctl -xe`, `/var/log/syslog`, service-specific logs.
3. **Is the service running?** `systemctl status <service>`.
4. **Is anything listening on the expected port?** `sudo ss -tulpn`.
5. **Can you reach it locally?** `curl localhost:PORT`.
6. **Can you reach it externally?** If not, networking/firewall issue.
7. **Google specific error messages.** Read the actual error — not just the color of the output.

This flow is 80% of your DevOps job. Master it here on your VM before you have to do it in production.

### Hands-on exercises

1. **Disk inspection:**
   - `df -h`
   - `du -sh /var/log` — how big are your logs?
   - `du -sh /home/*`
   - `lsblk` — see your VM disk
2. **Fill up space to see it change:**
   - `dd if=/dev/zero of=/tmp/bigfile bs=1M count=100` — creates a 100MB file
   - `df -h` — see the change
   - `rm /tmp/bigfile`
3. **Cron:**
   - `crontab -e` — pick nano when asked (first time only)
   - Add line: `* * * * * date >> /tmp/cron-test.log`
   - Save and exit
   - Wait 2 minutes: `cat /tmp/cron-test.log` — should have entries
   - `crontab -e` again and remove the line
4. **Logs:**
   - `sudo tail -50 /var/log/syslog`
   - `sudo tail -50 /var/log/auth.log` — see your SSH login attempts
   - `sudo journalctl -u ssh --since today`
5. **Troubleshooting simulation A:**
   - Stop nginx: `sudo systemctl stop nginx`
   - From Windows, try `curl http://vm-ip` — fails
   - Walk through the diagnostic tree above. Fix it. Verify.
6. **Troubleshooting simulation B (take a snapshot first!):**
   - `sudo vim /etc/nginx/nginx.conf` — introduce a syntax error (e.g., delete a semicolon)
   - `sudo systemctl restart nginx` — will fail
   - Read the error. Check `sudo journalctl -u nginx -xe`.
   - `sudo nginx -t` — tests config, shows exact error
   - Fix the file. Restart. Verify. Congratulations — you just did real DevOps work.
7. **The confidence exercise:**
   - Restore your fresh-install snapshot
   - Set everything up from scratch: SSH keys, nginx installed and running, ufw configured, a simple systemd service, a cron job that logs the date every hour
   - Time yourself. Do it a second time. Get faster.

### Recall checkpoint

- How do you find the top 5 largest directories in your home folder?
- Where are SSH login attempts logged?
- Write a cron expression that runs every day at 2:30 AM.
- What's the first command you'd run to see why a service failed to start?
- What's the difference between `df` and `du`?

---

## 11. Daily and Weekly Time Allocation

**Weekdays:** ~1.5 hours

- 45 min — read concepts, run commands as you go
- 30 min — do exercises
- 15 min — recall write (close all docs, write everything you remember)

**Weekends:** 3-4 hours per day

- Saturday — the harder exercises, break things, fix them
- Sunday — recall + weekly summary + light preview of next week

**Total: ~13-15 hours/week for 6 weeks.**

You'll feel slow in Week 1. Normal. By Week 4 you'll notice your fingers moving without conscious thought — that's muscle memory forming. By Week 6 you'll SSH in without thinking and read logs fluently. That's the goal.

---

## 12. Resources

**Interactive practice (highly recommended):**

- **OverTheWire Bandit** — https://overthewire.org/wargames/bandit/ — gamified Linux CLI practice. Do the first 15 levels alongside this plan. It's genuinely one of the best Linux learning resources ever made.
- **KillerCoda** — https://killercoda.com/ — free interactive terminal scenarios
- **Linux Journey** — https://linuxjourney.com/ — structured beginner path

**Documentation:**

- Ubuntu Server Guide — https://ubuntu.com/server/docs
- man pages on your VM — best documentation you have
- **explainshell.com** — paste any Linux command, get a plain-English explanation of every part. Bookmark this.

**Books (if you want references):**

- "The Linux Command Line" by William Shotts — free PDF at http://linuxcommand.org/tlcl.php
- "How Linux Works" by Brian Ward — deeper understanding of what's happening under the hood

**Cheatsheets:**

- devhints.io/bash
- ss64.com/bash

---

## 13. Progress Tracking Checklist

### Week 1 — Terminal and Filesystem
- [ ] Comfortable navigating with `cd`, `pwd`, `ls` (with all flags)
- [ ] Understand the FHS (`/etc`, `/var`, `/home`, `/usr`, `/tmp`)
- [ ] Can view files with `cat`, `less`, `head`, `tail`, `tail -f`
- [ ] Use man pages and `--help` without being told
- [ ] SSH from Windows to VM without VirtualBox console

### Week 2 — Users, Permissions, Packages
- [ ] Can read `ls -l` output and explain permissions
- [ ] Comfortable with `chmod` (numeric and symbolic)
- [ ] SSH key auth set up — no more passwords
- [ ] Comfortable with `apt install / remove / search / update / upgrade`
- [ ] Understand why `sudo` exists

### Week 3 — Text Processing and Editors
- [ ] Can pipe multiple commands together fluently
- [ ] Use `grep` with regex for real searches
- [ ] Comfortable with basic `sed` and `awk`
- [ ] Can save and quit vim without panicking
- [ ] Set environment variables in `~/.bashrc`

### Week 4 — Processes and systemd
- [ ] Comfortable with `ps`, `top`, `htop`
- [ ] Can start, stop, enable services with `systemctl`
- [ ] Use `journalctl` to view service logs
- [ ] Wrote at least one custom systemd service
- [ ] Understand foreground vs background processes

### Week 5 — Networking
- [ ] Can find your VM's IP with `ip addr`
- [ ] Comfortable with `curl`, `ping`, `dig`
- [ ] Can identify which process is listening on a port
- [ ] Configured ufw correctly (with SSH allowed)
- [ ] Edited `/etc/hosts` and understood why

### Week 6 — Disk, Cron, Logs
- [ ] Check disk usage with `df` and `du`
- [ ] Wrote and removed a cron job
- [ ] Can navigate `/var/log` confidently
- [ ] Have a mental troubleshooting workflow for "service is broken"

### Overall Linux confidence check
- [ ] Can SSH into a fresh Linux server and be productive within minutes
- [ ] Can install and configure a basic web server (nginx)
- [ ] Can read logs to diagnose why something isn't working
- [ ] Not intimidated by the terminal — it feels natural

---

## 14. What Comes After Linux

**Next phase — Networking (3-4 weeks):**

Not the Linux-networking-tools stuff from Week 5, but the conceptual layer beneath it:

- OSI model (7 layers)
- TCP/IP fundamentals
- IP addressing and subnetting (CIDR deep dive — critical for VPC later)
- Routing (default gateways, static routes)
- DNS internals — how does DNS actually work end-to-end
- HTTP/HTTPS deep dive
- TLS/SSL basics
- Load balancing concepts
- Firewalls and security groups (conceptual)
- Common protocols (SSH, FTP, SMTP)

That'll be its own study plan when you're ready.

**Full remaining roadmap:**

Linux (this) → **Networking** → Git → Bash scripting → Python → Docker → Kubernetes → **AWS (SAA-C03 — where the earlier plan re-enters)** → Terraform → CI/CD → Monitoring → Azure

You'll be a different engineer by the end. Not just certified — actually skilled. That's what "unrejectable" looks like from the inside.

---

*End of Linux plan. Come back to it as often as you need. Adjust the schedule when life happens — that's normal.*

*Stuck on something specific? Confused by a command? Broke your VM and can't figure out why? Come back. That's what I'm here for.*

*— Morgan*

