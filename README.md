# Linux for Cybersecurity: A Self-Contained Textbook

---

## Table of Contents

**Part I — Foundations**
- [Chapter 0: Orientation](#chapter-0-orientation)
- [Chapter 1: What Linux Actually Is](#chapter-1-what-linux-actually-is)
- [Chapter 2: The Filesystem Hierarchy and Paths](#chapter-2-the-filesystem-hierarchy-and-paths)
- [Chapter 3: Files, Directories, and Inodes](#chapter-3-files-directories-and-inodes)
- [Chapter 4: Streams, Redirection, Pipes, and Exit Codes](#chapter-4-streams-redirection-pipes-and-exit-codes)

**Part II — Finding and Manipulating Information**
- [Chapter 5: Viewing and Editing Files](#chapter-5-viewing-and-editing-files)
- [Chapter 6: Searching — grep, find, locate](#chapter-6-searching--grep-find-locate)

**Part III — Identity and Access**
- [Chapter 7: Permissions and Ownership](#chapter-7-permissions-and-ownership)
- [Chapter 8: Users, Groups, and Privilege](#chapter-8-users-groups-and-privilege)
- [Chapter 9: sudo, visudo, and PAM](#chapter-9-sudo-visudo-and-pam)

**Part IV — The Shell**
- [Chapter 10: The Shell, Bash Configuration, and Environment](#chapter-10-the-shell-bash-configuration-and-environment)
- [Chapter 11: Shell Expansion, Quoting, Job Control, and Signals](#chapter-11-shell-expansion-quoting-job-control-and-signals)
- [Chapter 12: Bash Scripting Fundamentals](#chapter-12-bash-scripting-fundamentals)

**Part V — The Running System**
- [Chapter 13: The Boot Process and GRUB](#chapter-13-the-boot-process-and-grub)
- [Chapter 14: Processes, systemd, and Services](#chapter-14-processes-systemd-and-services)
- [Chapter 15: Package Management](#chapter-15-package-management)
- [Chapter 16: Disks, Mounts, /proc, and /sys](#chapter-16-disks-mounts-proc-and-sys)
- [Chapter 17: Compression and Archiving](#chapter-17-compression-and-archiving)

**Part VI — Networking**
- [Chapter 18: Networking Fundamentals](#chapter-18-networking-fundamentals)
- [Chapter 19: Network Investigation and Discovery](#chapter-19-network-investigation-and-discovery)
- [Chapter 20: Tor and Proxychains](#chapter-20-tor-and-proxychains)

**Part VII — Remote Access and Perimeter Defense**
- [Chapter 21: SSH and SSH Security](#chapter-21-ssh-and-ssh-security)
- [Chapter 22: Firewalls — UFW, iptables, nftables](#chapter-22-firewalls--ufw-iptables-nftables)
- [Chapter 23: Fail2Ban and Brute-Force Protection](#chapter-23-fail2ban-and-brute-force-protection)

**Part VIII — Visibility and Depth**
- [Chapter 24: Logging and Monitoring](#chapter-24-logging-and-monitoring)
- [Chapter 25: Privilege Escalation Concepts and Linux Capabilities](#chapter-25-privilege-escalation-concepts-and-linux-capabilities)
- [Chapter 26: Containers and Virtualization Security Fundamentals](#chapter-26-containers-and-virtualization-security-fundamentals)
- [Chapter 27: Mandatory Access Control — SELinux and AppArmor](#chapter-27-mandatory-access-control--selinux-and-apparmor)
- [Chapter 28: Troubleshooting Methodology](#chapter-28-troubleshooting-methodology)
- [Chapter 29: File Integrity, Timestamps, and Forensics Basics](#chapter-29-file-integrity-timestamps-and-forensics-basics)

**Part IX — Reference**
- [Chapter 30: Distro/Kernel Enumeration and System Fingerprinting](#chapter-30-distrokernel-enumeration-and-system-fingerprinting)
- [Appendix A: Command Reference](#appendix-a-command-reference)
- [Appendix B: Conceptual Map](#appendix-b-conceptual-map)
- [Appendix C: Enumeration Methodology Checklist](#appendix-c-enumeration-methodology-checklist)
- [Appendix D: Practical Labs](#appendix-d-practical-labs)
- [Appendix E: Progression Roadmap](#appendix-e-progression-roadmap)
- [Appendix F: Vim In Depth](#appendix-f-vim-in-depth)

---

## Part I — Foundations

## Chapter 0: Orientation

### Who this is for

You are a cybersecurity student. You may have used Linux casually — booted a live USB, run a couple of `apt install` commands, maybe done a CTF challenge by copy-pasting commands you didn't fully understand. This book assumes that starting point: you are intelligent and motivated, but you do not yet have a structural mental model of how Linux works. It assumes **no prior Linux expertise**, but it does assume you can type, use a text editor, and think logically.

### What you will be able to do when you finish

By the end of this book you will be able to:

- Navigate and manipulate any Linux filesystem confidently, understanding *why* commands behave the way they do, not just *that* they do.
- Read and correctly reason about permissions, ownership, and privilege boundaries — including recognizing dangerous misconfigurations.
- Understand how users, groups, authentication, and privilege escalation fit together.
- Write and read Bash scripts, and understand shell behavior deeply enough to avoid classic scripting bugs.
- Understand how processes, services, and systemd work, and how persistence and startup mechanisms can be abused or defended.
- Understand Linux networking from the interface up through sockets, ports, DNS, and routing — and use investigative tools to reason about what a system is doing on the network.
- Secure and investigate SSH, configure firewalls, and set up brute-force protection.
- Understand Linux logging architecture well enough to reconstruct an incident from logs.
- Understand privilege escalation concepts, Linux capabilities, and common misconfigurations, from a defensive/analytical standpoint.
- Approach an unfamiliar Linux box — as an administrator, a CTF participant, or an incident responder — with a repeatable enumeration methodology.

### How this book is structured, and why the order matters

Linux knowledge is **cumulative**, not a flat list of commands. You cannot deeply understand SSH hardening without first understanding processes and services. You cannot understand services without understanding permissions and users. You cannot understand permissions without understanding the filesystem. So this book is ordered by **conceptual dependency**, not by the order topics might appear in a course syllabus or a "list of Linux commands" cheat sheet.

Concretely, the path is:

1. **What Linux is** (kernel, shell, distributions) — the mental model everything else sits on top of.
2. **The filesystem** (paths, files, inodes) — because almost everything in Linux is represented as a file.
3. **Reading and finding data** (viewing files, streams, grep, find) — the tools you use constantly while learning everything else.
4. **Permissions and identity** (permissions, users, sudo) — you cannot understand *why* a command fails, or *why* a system is secure or insecure, without this.
5. **The shell itself** (Bash config, expansion, scripting) — now that you can navigate and reason about files and permissions, you can understand how the shell that ties them together actually behaves.
6. **The running system** (boot process and GRUB → processes, systemd, packages, disks, archives) — how a Linux machine comes up in the first place, then Linux as a *live* system once it's running, not just a static filesystem.
7. **Networking** (fundamentals → investigation → Tor/Proxychains) — how the system talks to the world.
8. **Remote access and perimeter defense** (SSH → firewalls → Fail2Ban) — securing the network surface you just learned about.
9. **Visibility and depth** (logging, privilege escalation, containers, mandatory access control, troubleshooting methodology, forensics) — how to *see* what a system is doing, reason about its weaknesses, and diagnose it systematically when something's wrong.
10. **Reference** — enumeration methodology, command index, labs, and a roadmap for continued learning.

```
  1.What Linux Is ──► 2.Filesystem ──► 3.Reading/Finding ──► 4.Permissions/Identity
                                                                       │
        ┌──────────────────────────────────────────────────────────┘
        ▼
  5.The Shell ──► 6.Running System ──► 7.Networking ──► 8.Remote Access/Defense
                                                                       │
        ┌──────────────────────────────────────────────────────────┘
        ▼
  9.Visibility & Depth ──► 10.Reference
  (logging, privesc, containers, MAC, troubleshooting, forensics)

  Each stage assumes every EARLIER stage's prerequisites are solid — but not that
  you've memorized every preview a stage mentioned along the way (see below).
```

Every chapter tells you, near its start, what it assumes you already know and why you're learning it now. If you ever feel lost, you can trust that the prerequisite was taught earlier — go back and find it rather than searching externally.

### How each topic is taught

For every major command or concept, the pattern is the same:

1. **The underlying concept** — what problem exists in the world that this solves.
2. **Syntax** — the actual command/config form.
3. **A realistic, worked example** — usually tied to a security scenario (a web server, an SSH box, a suspicious process, a CTF challenge).
4. **Output interpretation** — field-by-field explanation of anything the command prints.
5. **Common mistakes and dangers** — what breaks, what locks you out, what's destructive.
6. **The security angle** — how a defender, an authorized tester, or an analyst uses this specific piece of knowledge.

### A note on ethics and scope

This book teaches offensive concepts (enumeration, privilege escalation reasoning, brute-force protection bypass understanding, log analysis) strictly for **authorized environments**: your own machines, CTFs (like OverTheWire Bandit, which is explicitly designed for this), labs, and defensive/analytical work. Where a topic could be misused (e.g., clearing logs to hide activity), this book teaches it from the **detection and defense side** — how an analyst would notice it — rather than as an operational how-to for compromising real systems you don't own or have authorization to test.

### Conventions used in this book

- Commands you type are shown in fenced code blocks with a `$` prompt for a normal user, and `#` for a root prompt.
- `⚠️ DANGER` marks commands that are destructive, can lock you out, or affect system availability — read these before running anything similar.
- `🔐 SECURITY` marks a paragraph that connects the current topic directly to a security implication.
- `📝 EXERCISE` marks a hands-on activity. Do them — reading about `chmod` and *doing* `chmod` build very different levels of understanding.
- Terms are **bolded on first use** and defined at or before that point — every concept a chapter *depends on* is taught in an earlier chapter, so you should never need to leave this document to follow the explanation in front of you. That is different from a **preview**: occasionally a paragraph will mention where a concept is covered *in full* later ("fully explained in Chapter 25") to show you where a thread leads — you are never expected to understand the full mechanism from the preview alone, only to recognize the term when you reach its real treatment.
- 🧭 **VERIFY** marks a short instruction for checking, on your own system, what this book cannot promise in print: exact paths, exact output, exact defaults. Get comfortable running these — Linux systems vary more than any single book can capture, and the habit of checking rather than assuming is itself a core skill this book is trying to build.

### A note on precision, and why this book avoids "always"

Linux is not one thing — it's a kernel (Chapter 1.1) combined with, depending on the system, GNU userland tools, a specific shell, a specific init system, a specific filesystem, and a specific distribution's packaging conventions, each of which can behave differently. This book distinguishes between several layers of "how things behave," and tries to name which layer a given claim belongs to rather than presenting everything as uniform "Linux behavior":

- **Kernel/POSIX behavior** — close to universal across any Linux system, and often across other Unix-like systems too (e.g., the read/write/execute permission model, Chapter 7).
- **GNU/Linux conventions** — extremely common but not guaranteed (e.g., GNU `grep`'s long-option style `--color=auto`; a minimal/embedded system using BusyBox instead of GNU coreutils will differ in exact flag support).
- **Bash-specific behavior** — true for Bash, not necessarily for `dash`, `zsh`, or a script's `#!/bin/sh` (which on Debian-family systems is `dash`, not Bash — a common source of scripts that work interactively but fail when actually executed as `#!/bin/sh`).
- **systemd-specific behavior** — true on the large majority of current distros, but not on systems using a different init system (some minimal/embedded distros, some deliberately systemd-free distros like Devuan).
- **Distribution-specific conventions** — file paths, default configs, and log locations that differ between Debian-family, Red Hat-family, and Arch, called out explicitly wherever they matter, rather than described once and assumed universal.

Wherever this book uses words like "always," "every," "only," or "never," it means them literally for the layer of behavior under discussion — and wherever a real exception exists, it's named rather than smoothed over. When you're not sure which layer you're dealing with on your own machine, that's exactly what the 🧭 **VERIFY** callouts are for: check `man bash` vs. `man sh`, run `systemctl` and see if it exists or errors, run `cat /etc/os-release` (Chapter 30) — the goal is for you to be able to resolve the uncertainty yourself, not to memorize a list of exceptions.

You need a Linux environment to get the most from this book: a VM (VirtualBox/VMware with Debian, Ubuntu, or similar), WSL2, or a cloud VPS. Anything running a modern kernel and Bash will do. Nothing here requires special hardware.

Let's begin.

---

## Chapter 1: What Linux Actually Is

### 1.1 The kernel, and "Linux" as a word

**Linux**, strictly speaking, is not an operating system — it is a **kernel**. A kernel is the core piece of software that runs with full hardware privilege and mediates every interaction between running programs and physical hardware: CPU scheduling, memory management, device drivers, and the filesystem. When you install "Ubuntu" or "Fedora" or "Arch," you're installing the Linux kernel *plus* a huge collection of supporting software (a shell, system utilities, package manager, init system, and often a desktop environment) — this bundle is called a **distribution** (shortened to **distro**).

Why this distinction matters for you: different distros (Ubuntu, Debian, Fedora, Arch, Kali, etc.) can look and feel very different — different package managers, different default tools, different file layouts in places — but they all share the same kernel behavior underneath. Once you understand the kernel-level concepts in this book (processes, filesystems, permissions, networking), that knowledge transfers to *any* distro. Only the package manager and a few convenience tools change.

### 1.2 Kernel space vs. user space

```
   ┌─────────────────────────────────────────────────────────┐
   │                      USER SPACE                          │
   │   your shell   text editor   web server   `ls`  scripts  │
   │        │             │            │          │           │
   │        └─────────────┴─────┬──────┴──────────┘           │
   └──────────────────────────── │ ─────────────────────────── ┘
                          syscalls only
                    (open, read, write, fork,
                     connect — the ONLY door in)
   ┌──────────────────────────── ▼ ─────────────────────────── ┐
   │                     KERNEL SPACE                          │
   │      full hardware access — CPU, memory, disks, network   │
   └─────────────────────────────────────────────────────────┘

   A bug/exploit that crosses this line = privilege escalation (Ch.25)
```

Every running program falls into one of two privilege domains:

- **Kernel space**: the kernel itself, and kernel modules (like device drivers). Code here has unrestricted access to hardware and memory. A bug or malicious code here can compromise the entire machine.
- **User space**: everything else — your shell, your text editor, a web server, `ls`, a Python script. User-space programs cannot touch hardware directly; they must *ask* the kernel to do it for them.

This "asking" happens through **system calls** (often shortened to **syscalls**) — a strictly defined set of functions the kernel exposes (e.g., `open()` to open a file, `read()`/`write()` to read or write data, `connect()` to open a network connection, `fork()` to create a new process). Every single thing a program does that touches the outside world — reading a file, sending a network packet, allocating memory, starting another program — ultimately goes through a syscall into the kernel.

🔐 **SECURITY**: This boundary between user space and kernel space is one of the most fundamental security boundaries in the entire operating system. Privilege escalation exploits often specifically target bugs in how the kernel handles syscalls, because succeeding there means jumping from limited user-space privilege to full kernel-space control. You'll revisit this idea concretely in Chapter 25.

### 1.3 The shell — your interface to the kernel

You do not talk to the kernel directly. You talk to a **shell** — a program whose entire job is to read commands you type, interpret them, and ask the kernel (via syscalls, and via launching other programs) to carry them out. The shell is a normal user-space program, nothing magic about it.

The most common Linux shell is **Bash** (Bourne Again SHell). Others exist (`zsh`, `fish`, `dash`, `sh`), but Bash is the default on the overwhelming majority of Linux systems and is what this book uses throughout. When you open a "terminal," you are opening a **terminal emulator** (a window) that runs a shell (Bash) inside it.

A critical mental model: **the shell is just a program that launches other programs.** When you type `ls`, Bash doesn't have magical built-in knowledge of what "list files" means baked into its core (a few commands, called **builtins**, actually are baked in — like `cd`, discussed in Chapter 2 — but most are not). For most commands, Bash searches for a program file named `ls` somewhere on disk, and asks the kernel to run it as a new **process** (a running instance of a program — formally defined in Chapter 14). The output you see is that program writing text, which the kernel routes back to your terminal.

### 1.4 Distributions and package families

```
                    Linux KERNEL  (same underlying behavior everywhere)
                          │
        ┌─────────────────┼──────────────────┐
        ▼                  ▼                   ▼
   Debian family      Red Hat family       Arch family
   (apt / dpkg)        (dnf / rpm)          (pacman)
        │                  │
   Ubuntu, Kali,      Fedora, RHEL,
   Parrot OS          CentOS/Rocky
```

You'll encounter distros grouped into a few major "families," differing mainly in package management (Chapter 15) and some file layout conventions:

| Family | Examples | Package manager |
|---|---|---|
| Debian-based | Debian, Ubuntu, Kali, Parrot OS | `apt` / `dpkg` |
| Red Hat-based | RHEL, Fedora, CentOS/Rocky/Alma | `dnf` / `rpm` |
| Arch-based | Arch Linux, Manjaro | `pacman` |

Security-focused distros like **Kali Linux** and **Parrot OS** are Debian-based distros with a huge collection of pentesting tools preinstalled — they are not a fundamentally different kernel or OS, just Debian with a different default toolset and some default configuration changes (e.g., running as root by default in older Kali versions, since changed).

### 1.5 Kernel modules: extending the kernel without rebooting

Chapter 1.2 drew a hard line between kernel space and user space. **Kernel modules** (also called **LKMs — Loadable Kernel Modules**) are the one deliberate, controlled way to add code to the *kernel itself* — device drivers, filesystem support, network protocols — while the system is running, without recompiling or rebooting.

```
$ lsmod                        # list currently loaded modules
Module                  Size  Used by
nvidia               12345678  2
usb_storage             98304  0

$ sudo modprobe usb_storage     # LOAD a module (and its dependencies) by name
$ sudo rmmod usb_storage          # UNLOAD a module (fails if it's in use)
$ modinfo usb_storage               # show a module's description, params, and author BEFORE loading it
```
`modprobe` is preferred over the older `insmod` because it resolves and loads a module's **dependencies** automatically (the same problem `apt`/`dnf`, Chapter 15, solve for packages); `insmod` loads exactly one module file with no dependency resolution, and you'll mostly see it in low-level driver-development contexts rather than routine administration.

🔐 **SECURITY**: A kernel module runs with **full kernel-space privilege** (Chapter 1.2) — there is no capability system, no namespace, no MAC policy (Chapter 27) that can contain it, because it *is* the kernel once loaded. This makes malicious kernel modules one of the most powerful persistence and concealment mechanisms available on Linux: a **rootkit** implemented as a kernel module can hide processes, files, and network connections from every tool this book has taught you (`ps`, `ls`, `ss`) by intercepting the very syscalls those tools rely on — the tampering happens *underneath* user space entirely. This is precisely why modern kernels support **module signing**: a kernel configured to require signed modules (verifiable via `mokutil --sb-state` on a Secure-Boot-enabled system, tying back to Chapter 13.2) will refuse to load an unsigned or improperly-signed module, closing off this exact class of attack at the same trust boundary as Secure Boot itself. 🧭 **VERIFY**: `cat /proc/sys/kernel/modules_disabled` (if present) and your kernel's module-signing configuration before assuming this protection is active on a given system — many systems, especially dev/lab VMs, run with signing unenforced by default.

`lsmod`'s output is itself a real, if limited, investigative tool: an unfamiliar module name, or a module loaded with no obvious corresponding hardware, is worth investigating with `modinfo` — the same "does this belong here" instinct from Chapter 2.2's FHS discussion, applied one layer deeper.📝 **EXERCISE 1**: Open a terminal on your Linux system. Run `echo $0` — this prints the name of your current shell. Then run `cat /etc/os-release` — this prints identifying information about your distro. You'll use both of these commands again properly in Chapter 30. Then run `lsmod | head` and pick one loaded module — use `modinfo` to find out what it's for.

---

## Chapter 2: The Filesystem Hierarchy and Paths

You now know Linux is a kernel plus user-space tools, coordinated via a shell. The single most foundational structural fact about Linux you need next is: **almost everything is represented as a file** — regular documents, directories, devices (your hard disk, your keyboard), and even certain kinds of live kernel information. This chapter builds the mental map you'll use for the rest of the book.

### 2.1 The root of everything: `/`

Unlike Windows (`C:\`, `D:\`, separate drive letters), Linux has **one single tree**, starting at the **root directory**, written `/`. Every file, every directory, every disk, every USB drive — everything is somewhere underneath `/`. There is no such thing as a "drive letter" in Linux; additional storage devices are *attached* into the tree at a location called a **mount point** (fully explained in Chapter 16).

### 2.2 The Filesystem Hierarchy Standard (FHS)

Linux distros follow a shared convention called the **Filesystem Hierarchy Standard (FHS)**, which defines what each top-level directory under `/` is *for*. Knowing this map lets you predict where to find things on *any* distro, and — critically for security work — lets you recognize when something is in the *wrong* place (a classic sign of a compromised system, e.g., an executable hiding in `/tmp` or a modified binary in `/usr/bin`).

```
/
├── bin, sbin ──────► essential command binaries (often → /usr/bin, /usr/sbin)
├── etc ────────────► CONFIG ONLY, no binaries    (sshd_config, passwd, sudoers, fstab, crontab...)
├── home ───────────► regular users' personal directories
├── root ───────────► root's OWN home (not inside /home)
├── var ────────────► data that CHANGES at runtime
│   └── log ────────►    ★ system/app logs live here
├── tmp ────────────► world-writable, often wiped on reboot   ⚠ common malware staging ground
├── usr ────────────► the bulk of installed software
│   ├── bin, sbin ──►    most real programs actually live here
│   └── lib ────────►    shared libraries
├── dev ────────────► DEVICE FILES (disks, terminals, /dev/null)
├── proc ───────────► VIRTUAL — live kernel/process info, generated on the fly
├── sys ────────────► VIRTUAL — structured kernel/device info
├── boot ───────────► kernel image, initramfs, GRUB config
└── mnt, media ─────► manually / removable-media mount points
```

| Path | Purpose |
|---|---|
| `/bin` | Essential user command binaries (`ls`, `cat`, `cp`). On modern distros often a symbolic link to `/usr/bin` (see Chapter 3). |
| `/sbin` | Essential system binaries, typically for root/admin use (`fdisk`, `iptables`). Often linked to `/usr/sbin`. |
| `/etc` | System-wide **configuration files**. No binaries here — just config. Extremely important for security work: SSH config, user database, sudo rules, firewall rules, and cron jobs all live under `/etc`. |
| `/home` | Personal directories for regular users, e.g. `/home/telos`. |
| `/root` | The home directory for the `root` (superuser) account specifically — not inside `/home`. |
| `/var` | "Variable" data that changes while the system runs: logs (`/var/log`), mail queues, web server content (`/var/www` on some distros), databases. Central to Chapter 24 (logging). |
| `/tmp` | Temporary files, usually world-writable and often cleared on reboot. 🔐 A very common location for malware droppers and privilege-escalation staging because it's writable by everyone. |
| `/usr` | The bulk of installed software: `/usr/bin` (user programs), `/usr/sbin` (system programs), `/usr/lib` (libraries), `/usr/share` (shared data/docs). |
| `/lib`, `/lib64` | Essential shared libraries needed by binaries in `/bin` and `/sbin`. |
| `/opt` | Optional/third-party software, often self-contained (e.g., some proprietary applications install here). |
| `/dev` | **Device files** — special files representing hardware (disks, terminals, `/dev/null`, `/dev/random`). More in section 2.5. |
| `/proc` | A **virtual filesystem** exposing live kernel and process information — not real files on disk, generated on the fly by the kernel. Central to Chapter 16 and process investigation. |
| `/sys` | Another virtual filesystem, exposing kernel device and driver information in a more structured way than `/proc`. Also Chapter 16. |
| `/boot` | Kernel image and bootloader files (GRUB configuration, `vmlinuz`). |
| `/mnt`, `/media` | Conventional mount points for manually mounted filesystems (`/mnt`) and removable media like USB drives (`/media`). |
| `/srv` | Data for services the system hosts (e.g., served website or FTP content), by convention. |

You don't need to memorize this table right now — refer back to it. The important takeaway is the *logic*: config is separated from binaries, which is separated from user data, which is separated from variable/runtime data, which is separated from live kernel-generated information. This separation is what makes permission models (Chapter 7) and hardening meaningful: you can, for example, make `/etc` read-only to non-root users while keeping `/home` writable by its owner.

### 2.3 Absolute vs. relative paths

A **path** is a string identifying a location in the filesystem tree. There are two kinds:

- **Absolute path**: starts from the root `/` and is unambiguous no matter where you currently are. Example: `/home/telos/notes.txt`.
- **Relative path**: starts from your **current working directory** (where the shell "is" right now) and is only meaningful relative to that. Example: if you are in `/home/telos`, then `notes.txt` and `notes.txt` refer to the same file as the absolute path above; `docs/report.txt` means `/home/telos/docs/report.txt`.

Two special relative symbols you must know:

- `.` means "the current directory."
- `..` means "the parent directory" (one level up).

So from `/home/telos/docs`, the path `../notes.txt` refers to `/home/telos/notes.txt`, and `../../etc/passwd` refers to `/etc/passwd`.

🔐 **SECURITY**: Relative paths matter a lot in security contexts. **Path traversal** vulnerabilities in web applications exploit exactly this `../` mechanism — an attacker manipulates a filename parameter to walk *out* of an intended directory (e.g., a file-upload directory) and reach sensitive files elsewhere on the filesystem. Understanding `..` at the shell level is what lets you understand that vulnerability class at the web-application level later.

### 2.4 Core navigation commands

These are the commands you will use in literally every terminal session for the rest of your life. Learn them precisely.

**`pwd`** — "print working directory." Prints the absolute path of where the shell currently is.
```
$ pwd
/home/telos
```

**`cd`** — "change directory." Unlike almost every other command mentioned in this book, `cd` is a **shell builtin**, not a separate program on disk. It has to be, for a structural reason worth understanding now: every process (Chapter 14) has its own private notion of "current directory," inherited from its parent when it starts. If `cd` were an external program, it would run as a *child process*, change *its own* current directory, and then exit — and your shell's current directory would be completely unaffected, because a child process cannot alter its parent's state. Because `cd` is built directly into the shell process itself, it can change the shell's own current directory. This is the first of several places in this book where understanding *processes* (fully taught in Chapter 14) retroactively explains *shell* behavior — keep that connection in mind.

```
$ cd /var/log
$ pwd
/var/log
$ cd ..
$ pwd
/var
$ cd          # cd with no argument goes to your home directory
$ pwd
/home/telos
$ cd -        # cd - goes to the PREVIOUS directory you were in
```

**`ls`** — "list." Lists the contents of a directory.
```
$ ls -la /etc/ssh
```
Key flags, which you will use constantly:
- `-l` — "long format": one entry per line, showing permissions, owner, group, size, and modification time. This is the format broken down in full in Chapter 7.
- `-a` — "all": includes **hidden files**. On Linux, any file or directory whose name starts with a `.` is hidden from a plain `ls` (this is a pure naming convention, not a special attribute — unlike Windows' hidden-file flag). Config files are conventionally hidden this way, e.g. `~/.bashrc`, `~/.ssh/`.
- `-h` — "human-readable": shows sizes as `4.0K`, `1.2M` instead of raw byte counts (used with `-l`, as `-lh`).
- `-R` — recursive: list subdirectories too.
- `-t` — sort by modification time, newest first. 🔐 Useful in forensics for spotting recently-modified files.

**`~`** is shorthand for your home directory (`/home/telos`), and `~otheruser` means that other user's home directory.

📝 **EXERCISE 2**: Run `ls -la ~`. Identify at least three hidden configuration files or directories. Run `cd /` then `ls -l`, and using Table 2.2, identify which directory you'd expect to hold SSH server configuration, and which would hold today's system logs. Don't open them yet — we'll do that properly soon.

---
## Chapter 3: Files, Directories, and Inodes

You can now navigate the tree. Now: what *is* a file, structurally? This matters more than it sounds — permissions, links, and even some malware persistence and evasion techniques only make sense once you understand this.

### 3.1 Everything is (mostly) a file

Linux follows a design philosophy where regular documents, directories, hardware devices, and even communication channels between processes are all represented through the same **file** abstraction, and accessed via the same core syscalls (`open`, `read`, `write`, `close`). This is why `/dev/sda` (a whole disk) and `/home/telos/notes.txt` (a text file) can both be interacted with using the same fundamental operations, even though they behave very differently underneath.

There are several **file types** in Linux; `ls -l` shows the type as the very first character of its output (fully explained in Chapter 7):

| Symbol | Type |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `c` | Character device (e.g., a keyboard, `/dev/null`) |
| `b` | Block device (e.g., a disk, `/dev/sda`) |
| `s` | Socket (used for inter-process communication) |
| `p` | Named pipe (FIFO) |

### 3.2 Inodes: what a file actually is

Here is the concept most tutorials skip, and it will make links, deletion, and disk forensics make sense: a file's **name** and a file's **data** are two separate things in Linux.

Every file on a filesystem has an **inode** ("index node") — a data structure stored on disk containing all of the file's *metadata*: its type, its permissions, its owner (UID) and group (GID), its size, its timestamps (more in Chapter 29), and, crucially, **pointers to where the file's actual data blocks live on disk**. Every inode has a unique number (the **inode number**) on its filesystem.

The filename you see in `ls` is **not stored in the inode**. It's stored in the *directory* that contains the file, as an entry mapping a name → an inode number. A directory, structurally, is just a special file whose content is a list of (filename, inode number) pairs.

You can see a file's inode number with:
```
$ ls -li notes.txt
1234567 -rw-r--r-- 1 telos telos 82 Aug 20 10:03 notes.txt
```
That first number, `1234567`, is the inode number.

This separation explains several things that otherwise feel like magic:

- **Why deleting a file doesn't necessarily free disk space immediately.** `rm` doesn't erase data — it removes the (filename → inode) entry from the directory, and decrements a counter on the inode called the **link count**. Only when the link count reaches zero *and* no running process still has the file open does the kernel actually free the data blocks. 🔐 This is exactly why forensic tools can sometimes recover "deleted" files — the data blocks may still be sitting on disk, just no longer referenced by any directory entry.
- **Why a running program can keep working even after its executable file is "deleted."** If a process has the file open, the inode (and its data) stays alive until the process closes it, even with a link count of zero. This is a known technique — some malware and some legitimate log-rotation systems rely on this behavior deliberately.

### 3.3 Hard links vs. symbolic links

A **hard link** is a *second directory entry pointing to the exact same inode* as an existing file. It is not a copy, and it is not "a file pointing at another file" — after creation, there is structurally no difference between the "original" and the hard link; both names simply reference the same inode, same data, same permissions. Create one with `ln`:
```
$ ln original.txt hardlink.txt
```
Editing either name edits the same underlying data. Deleting one name just decrements the link count; the data survives as long as at least one name (or an open file handle) remains. **Limitation**: hard links cannot cross filesystem/partition boundaries (an inode number is only unique *within* a single filesystem) and cannot point to directories (to prevent loops in the tree).

A **symbolic link** (aka **symlink**, aka "soft link") is a different, more familiar concept: a small special file whose content is simply *the path to another file*. It's conceptually the same as a Windows shortcut. Create one with `ln -s`:
```
$ ln -s /var/log/syslog current_log
$ ls -l current_log
lrwxrwxrwx 1 telos telos 15 Aug 20 10:10 current_log -> /var/log/syslog
```
Notice the type character is `l` (Chapter 3.1), and `ls -l` shows the target with `->`. Symlinks *can* cross filesystems and *can* point to directories, but if the target is deleted or moved, the symlink becomes "broken" (dangling) — it still exists as a file, but points nowhere.

```
  HARD LINK — two names, ONE inode, no concept of "original":

    "original.txt" ──┐
                       ├──►  inode #1234567  ──►  [ the actual data on disk ]
    "hardlink.txt" ──┘        (owner, perms,
                                size, timestamps)

  SYMBOLIC LINK — a separate tiny file whose CONTENT is a path:

    "current_log"  ──►  inode #9999999  ──►  [ content: "/var/log/syslog" ]
                                                          │
                                                          ▼
                                              looked up FRESH each time,
                                              from scratch, as a path —
                                              breaks if that path stops
                                              resolving
```

🔐 **SECURITY**: Symlinks are a classic vector for a class of attack called a **symlink attack** (or TOCTOU — "time of check to time of use" — race condition). A privileged process might check permissions on a path, then later act on that path — if an attacker swaps a regular file for a symlink to a sensitive file (like `/etc/passwd` or `/etc/shadow`, covered in Chapter 8) *between* the check and the use, the privileged process can be tricked into writing to the sensitive target. This is why many security-sensitive tools explicitly refuse to follow symlinks in certain contexts, and why `/tmp` (world-writable, Chapter 2) is a particularly dangerous place for this class of bug.

### 3.4 Core file/directory manipulation commands

Now the practical toolbox, all building on the concepts above.

**`mkdir`** — make directory. `mkdir -p parent/child/grandchild` creates all missing intermediate directories at once (`-p` = "parents").

**`touch filename`** — creates an empty file if it doesn't exist; if it *does* exist, updates its modification timestamp to now (relevant to Chapter 29 forensics — an attacker can use `touch -r` to copy timestamps from another file to disguise when a file was actually modified, called **timestomping**).

**`cp source dest`** — copy. `cp -r sourcedir destdir` copies recursively (required for directories). `cp -p` preserves permissions/ownership/timestamps instead of resetting them to the copying user's defaults — important when preserving evidence during forensic work.

**`mv source dest`** — move/rename. Because of the inode model above, moving a file *within the same filesystem* is nearly instantaneous — it just rewrites the directory entry, no data is physically copied. Moving *across* filesystems (e.g., `/home` to a different mounted disk) requires an actual copy-then-delete under the hood, because inode numbers aren't portable across filesystems.

**`rm filename`** — remove (delete) a file. `rm -r dirname` removes a directory and its contents recursively. `rm -f` forces removal without confirmation prompts, even for files without write permission (if you own the containing directory).

⚠️ **DANGER**: `rm -rf` is the single most feared command combination in Linux for a reason: no undo, no recycle bin, no confirmation. `rm -rf /` on a real system with modern `rm` is actually blocked by a built-in safety check *unless* you explicitly override it with `--no-preserve-root` — but `rm -rf ./*` in the wrong directory, or with a wrong variable in a script (e.g., `rm -rf $DIR/` where `$DIR` is accidentally empty, becoming `rm -rf /`), has destroyed real production systems. Always double-check your target with `pwd` and `ls` before running any recursive delete, and never run destructive commands as root out of habit — this connects directly to the least-privilege principle in Chapter 9.

**`rmdir`** — removes a directory only if it is *empty*; a safer, more deliberate alternative to `rm -r` for directories.

### 3.5 Beyond rwx: `chattr`/`lsattr` and the immutable bit

Chapter 7 will cover the standard rwx permission model in full — but that model isn't the only file-level protection available at the filesystem layer. **Extended attributes**, set with `chattr` and viewed with `lsattr`, add flags that constrain what can be done to a file **regardless of ownership or permissions** — even root can't bypass some of them without first removing the flag.

```
$ lsattr myfile.txt
----i---------e------- myfile.txt

$ sudo chattr +i myfile.txt        # set the IMMUTABLE flag
$ rm myfile.txt
rm: cannot remove 'myfile.txt': Operation not permitted
$ sudo chattr -i myfile.txt          # must EXPLICITLY remove the flag before it can be deleted again
```
The **immutable (`i`)** flag is the one worth knowing well: while set, a file **cannot be modified, deleted, renamed, or linked to** — by anyone, including root acting normally through the standard `rm`/`mv`/`open`-for-write path. This is a genuinely different, stronger guarantee than any `chmod` combination (Chapter 7) can offer, because standard permissions are checked by the same DAC logic root is generally exempt from (Chapter 9.1) — `chattr +i` sits at a lower, filesystem-driver level that doesn't have that exemption built in the same way.

🔐 **SECURITY**: this cuts both ways, and both directions matter for a security student:
- **Defensively**, `chattr +i` on a critical, rarely-changed file (a hardened `/etc/passwd`, a known-good binary you want to preserve as a reference) is a lightweight, real tamper-resistance control — worth knowing as an option, though it also means *legitimate* administration (a password change, a package upgrade touching that file) will start failing with a confusing "permission denied" until someone remembers to `chattr -i` first.
- **Offensively/defensively-relevant**, an attacker who gains root can use `chattr +i` on their own backdoor or log-tampering artifact to make it **resist casual deletion** even by a responder who *also* has root — if `rm` mysteriously fails with "Operation not permitted" on a file you're certain you have permission to delete, `lsattr` on it, before anything else, is the right next move.

🧭 **VERIFY**: not every filesystem type supports extended attributes identically — `chattr`'s flag set is primarily an ext2/3/4 feature; behavior on other filesystems (Btrfs, XFS, network filesystems) varies, so confirm support on your specific filesystem (Chapter 16) rather than assuming `chattr` behaves uniformly everywhere.📝 **EXERCISE 3**: In your home directory, run `mkdir -p lab/ch3`, `cd lab/ch3`, `touch a.txt`, `ln a.txt b.txt` (hard link), and `ln -s a.txt c.txt` (symlink). Run `ls -li` and confirm `a.txt` and `b.txt` share an inode number while `c.txt` has a different one and shows `->`. Then run `rm a.txt` and `cat b.txt` — confirm the data still exists via the hard link. Finally run `cat c.txt` — what happens to the symlink, and why? (Answer: it breaks, because it referenced the *name* `a.txt`, not the inode.) Finally, `chattr +i` a test file, attempt to delete it, then `chattr -i` and confirm deletion now succeeds.

---

## Chapter 4: Streams, Redirection, Pipes, and Exit Codes

This chapter explains *how data flows* between programs — the concept underneath `grep` piping, log analysis, and virtually every automation you'll ever write.

### 4.1 The three standard streams

Every process, when it starts, is automatically given three communication channels, referred to by number (called a **file descriptor**, a small integer the kernel uses internally to track an open file or stream for a given process):

- **File descriptor 0 — stdin** ("standard input"): where the process reads input from. By default, your keyboard.
- **File descriptor 1 — stdout** ("standard output"): where the process writes its normal output. By default, your terminal screen.
- **File descriptor 2 — stderr** ("standard error"): a *separate* channel for error/diagnostic messages, so they can be handled independently from normal output. Also defaults to your terminal screen, so in casual use it looks identical to stdout — but it isn't.

Why does stderr exist as a separate stream at all, rather than just mixing errors into stdout? Because it lets you **redirect normal output somewhere (like a file) while still seeing errors on screen**, or vice versa — critical for scripting and automation, where you often want to capture results but still be alerted to failures.

### 4.2 Redirection

Redirection changes where a stream reads from or writes to, instead of the terminal default.

- `command > file` — redirect **stdout** to `file`, **overwriting** it.
- `command >> file` — redirect **stdout** to `file`, **appending** to existing content.
- `command 2> file` — redirect **stderr** only, to `file`.
- `command > file 2>&1` — redirect stdout to `file`, **and** redirect stderr to wherever stdout is now pointing (the file). Order matters here: this must come *after* `> file`, because `2>&1` means "point fd 2 at whatever fd 1 currently points to."
- `command &> file` — a Bash shorthand that does the same as above (both streams to `file`) in one step.
- `command < file` — redirect **stdin** to read from `file` instead of the keyboard.

Worked example, tied to a real workflow:
```
$ nmap -sV 192.168.1.10 > scan_results.txt 2> scan_errors.txt
```
Here, successful scan output goes to `scan_results.txt`, and any errors (e.g., "host seems down") go to `scan_errors.txt` — separately, so a script parsing `scan_results.txt` never has to filter out error noise.

### 4.3 Pipes: connecting processes together

A **pipe**, written `|`, connects the **stdout of one command directly to the stdin of the next command**, without ever touching a file on disk. This is one of the most powerful ideas in Unix-like systems: build complex behavior by chaining small, single-purpose tools.

```
$ cat /var/log/auth.log | grep "Failed password" | wc -l
```
Read left to right: `cat` writes the full log file to its stdout → piped into `grep`'s stdin, which filters for lines containing "Failed password" and writes *those* lines to its stdout → piped into `wc -l`'s stdin, which counts the lines it receives and prints a single number.

🔐 **SECURITY**: This exact pipeline — `cat`/`grep`/`wc` chained together — is a bread-and-butter log-analysis pattern you will use constantly as a security analyst: counting failed SSH login attempts, extracting unique source IPs from an attack, filtering a firewall log for a specific port. You'll build on this heavily in Chapters 6 and 24. Note that `cat file | grep pattern` can almost always be simplified to `grep pattern file` (grep can read files directly) — the piped version above is shown first specifically to make the *data flow* explicit; you'll switch to the shorter form once the concept is second nature.

### 4.4 Exit codes

Every process, when it finishes, returns a small integer to whoever started it, called its **exit code** (or **exit status**). By strict convention:

- **`0`** means success.
- **Any nonzero value (1–255)** means some kind of failure (the specific number's meaning is defined by that program — there's no single universal meaning beyond "0 = good, nonzero = bad").

Check the exit code of the last command with the special shell variable `$?`:
```
$ grep "root" /etc/passwd
root:x:0:0:root:/root:/bin/bash
$ echo $?
0
$ grep "nonexistent_user" /etc/passwd
$ echo $?
1
```
`grep` returns `0` if it found at least one match, and `1` if it found none — this is a deliberate design so scripts can use `grep` not just to print matches, but as a *true/false test* (this is used constantly in Bash scripting, Chapter 12).

Two related shell operators build directly on this:
- `command1 && command2` — run `command2` **only if** `command1` succeeded (exit code 0).
- `command1 || command2` — run `command2` **only if** `command1` failed (nonzero exit code).

```
$ mkdir new_folder && cd new_folder     # only cd in if mkdir actually succeeded
$ ping -c1 8.8.8.8 || echo "No internet connectivity"
```

📝 **EXERCISE 4**: Run `ls /nonexistent 2>error.log`; confirm your terminal shows nothing (stdout is empty and unredirected... actually stderr went to the file) — then `cat error.log` to see the error was captured. Then write a one-line pipeline that reads `/etc/passwd`, filters for lines containing `bash` (the shells of interactive users), and counts them.

### 4.5 Visualizing a pipeline

Before going further, make the mental model of Chapter 4.3 fully concrete. A pipeline is a straight line of data flowing left to right, one process's stdout wired directly into the next process's stdin:

```
┌──────────┐ stdout   stdin ┌──────────┐ stdout   stdin ┌──────────┐
│   cat    │───────┬───────►│   grep   │───────┬───────►│   wc -l  │
│ (reads   │       │        │ (filters │       │        │ (counts  │
│  file)   │       │        │  lines)  │       │        │  lines)  │
└──────────┘       │        └──────────┘       │        └──────────┘
                    ▼                           ▼
              (never touches                (never touches
               disk — it's a               disk — it's a
               kernel-buffered              kernel-buffered
               in-memory pipe)              in-memory pipe)
```

Every box above is a **separate process** (Chapter 14.1), started by the shell **simultaneously**, all three running at once — `grep` doesn't wait for `cat` to fully finish before starting; the kernel streams data through as it becomes available, buffering only a small amount at a time. This is why `tail -f access.log | grep ERROR` shows matching lines *live*, as they're written, rather than only after the log file is closed.

### 4.6 `xargs`: turning stdin into command arguments

Here's a gap you'll hit constantly: many commands (`rm`, `cp`, `chmod`, `chown`) don't read filenames from **stdin** at all — they expect filenames as **command-line arguments**. So this intuitive-looking pipeline **does not do what it looks like it does**:

```
$ find . -name "*.tmp" | rm            # ✗ WRONG — rm ignores stdin entirely, does nothing useful
```

```
        find's stdout                        rm's stdin
     (a list of filenames,              (rm never reads this —
      one per line)                      it wants ARGUMENTS,
           │                              not piped text)
           ▼                                    │
    file1.tmp                                   │
    file2.tmp          ──── piped into ────►   ✗  rm just sits there,
    file3.tmp                                     nothing gets deleted
```

**`xargs`** is the adapter that closes this gap: it reads items from stdin and **appends them as arguments** to a command you specify.

```
$ find . -name "*.tmp" | xargs rm
```
```
        find's stdout                       xargs converts each
     (a list of filenames)                  stdin LINE into an
           │                                ARGUMENT, then runs:
           ▼                                        │
    file1.tmp  ─┐                                   ▼
    file2.tmp  ─┼──► xargs ───────────►  rm file1.tmp file2.tmp file3.tmp
    file3.tmp  ─┘                        (one single rm invocation,
                                           three real arguments)
```

Key flags:
- `-I {}` — defines a placeholder so you can position each item anywhere in the command, not just at the end: `find . -name "*.log" | xargs -I{} mv {} {}.bak`
- `-n N` — pass at most `N` items per invocation of the command (instead of cramming everything into one giant argument list, which can hit OS limits on very large result sets).
- `-P N` — run up to `N` invocations **in parallel** — genuinely useful for speeding up bulk operations (e.g., hashing thousands of files).
- `-0` (paired with `find -print0`) — the critical **safety** flag, explained next.

⚠️ **DANGER — filenames with spaces or newlines**: `xargs` by default splits stdin on whitespace, which silently breaks on any filename containing a space (`my file.tmp` becomes two separate "arguments," `my` and `file.tmp`) — and in the worst case, a maliciously or accidentally named file can inject extra arguments into the command you're building. The fix is a matched pair of flags:
```
$ find . -name "*.tmp" -print0 | xargs -0 rm
```
`find -print0` separates results with a **null byte** (`\0`) instead of a newline — a byte that literally cannot appear inside a filename — and `xargs -0` tells `xargs` to split on that null byte instead of whitespace. **This pairing (`-print0` / `-0`) is the professional default any time filenames aren't 100% guaranteed to be simple.**

🔐 **SECURITY**: `xargs` combined with `find` is one of the highest-leverage patterns in this entire book for bulk enumeration and cleanup: `find / -perm -4000 -type f 2>/dev/null | xargs -I{} ls -la {}` gets you a detailed listing of every SUID binary (Chapter 7.8) in one line; `find /var/log -name "*.log" -mtime +90 | xargs -I{} sha256sum {} > /tmp/log_hashes.txt` baselines hashes (Chapter 26.2) of old logs in a single pipeline.

### 4.7 `tee`, process substitution, and command grouping

**`tee`** takes its stdin and writes it to **both** a file **and** its own stdout simultaneously — named after a plumbing T-joint, splitting one stream into two:

```
                    ┌─────────────────► your terminal screen
                    │                    (you can still watch it live)
   stdin ──────► tee
                    │
                    └─────────────────► output.log
                                         (also saved to disk)
```
```
$ some_long_scan.sh | tee scan_output.log
```
Unlike plain `>` redirection (which sends output *only* to the file, none to the screen), `tee` gives you both — extremely useful for long-running commands (a network scan, a `tar` extraction) where you want to watch progress live *and* keep a permanent record. `tee -a` appends instead of overwriting, exactly like `>>` (Chapter 4.2).

**Process substitution**, `<(command)`, is a Bash feature that lets you use a command's **output as if it were a filename** — useful when a tool expects a file argument but you only have a command whose output you want to feed it, without creating a temporary file by hand:
```
$ diff <(sort file1.txt) <(sort file2.txt)
```
Here, `<(sort file1.txt)` runs `sort file1.txt` and presents its output through a special, temporary file-like path (technically `/dev/fd/N` on Linux) — so `diff`, which expects two *file* arguments, can compare two *command outputs* directly, with no manual temp files.

**Command grouping** with `{ ... ; }` (current shell) or `( ... )` (a **subshell** — a separate child shell process, Chapter 11.3's process-tree idea applied here) lets you treat several commands as one unit, especially useful for redirecting all of their combined output at once:
```
$ { echo "=== Scan started ==="; date; nmap -sV target; echo "=== Scan finished ==="; } > report.txt
```
The `{ }` form runs in your **current shell** (any variable it sets persists afterward); the `( )` form runs in a **subshell** (a fresh child process — anything it sets, like a `cd` or a variable, disappears once the subshell exits, leaving your current shell untouched). Use `( )` specifically when you want isolation — e.g., `(cd /tmp && rm -rf staging/*)` changes directory *only inside that subshell*, guaranteeing your own shell's working directory is unaffected even if something inside goes wrong.

### 4.8 The special device files you'll use constantly: `/dev/null`, `/dev/zero`, `/dev/random`, `/dev/urandom`

Chapter 2.2's FHS table introduced `/dev` as holding device files (Chapter 3.1's device file types). A handful of **virtual** devices there aren't real hardware at all, but are used constantly enough in scripting and security work that they deserve a direct explanation now that you understand redirection (4.2).

```
$ command > /dev/null              # DISCARD stdout entirely — writes succeed, data goes nowhere
$ command 2>/dev/null                # discard only stderr (you've used this pattern since Chapter 6.2)
$ command > /dev/null 2>&1             # discard BOTH streams — total silence

$ head -c 100 /dev/zero > blank.bin      # produce exactly 100 bytes of \x00 — useful for creating
                                            # fixed-size test files or zeroing out a region

$ head -c 32 /dev/urandom | xxd            # 32 random bytes, hex-dumped
```

- **`/dev/null`** — the "bit bucket." Anything written to it simply vanishes; anything read from it immediately returns end-of-file. You've been using it implicitly since Chapter 6's `2>/dev/null` pattern — now you know exactly what it is: a real device file, not shell magic.
- **`/dev/zero`** — an infinite stream of null (`\x00`) bytes. Used for generating fixed-size blank files, wiping small regions of data, or feeding a predictable input to something that needs bytes but not *specific* bytes.
- **`/dev/random`** and **`/dev/urandom`** — both provide random bytes drawn from the kernel's entropy pool, but with an important, exam-and-practice-relevant difference: historically, `/dev/random` would **block** (pause, producing no output) if the kernel judged its entropy pool too depleted to guarantee cryptographic-quality randomness, while `/dev/urandom` never blocks, reusing its internal state via a cryptographically secure pseudo-random generator once initially seeded. 🧭 **VERIFY**: this exact blocking behavior has evolved across kernel versions — modern Linux kernels have significantly changed `/dev/random`'s blocking characteristics, and current guidance from the Linux kernel documentation itself now generally recommends `/dev/urandom` for virtually all purposes, including cryptographic key generation, once the system has passed initial boot-time seeding. Don't assume older advice you find elsewhere ("always use `/dev/random` for real crypto") still reflects your specific kernel's actual behavior — check `man 7 random` on the system in question.

🔐 **SECURITY**: `/dev/urandom` is what most cryptographic tools and libraries actually draw from under the hood (directly or via a wrapping syscall like `getrandom()`) — poor-quality randomness at the OS level undermines every cryptographic operation built on top of it (key generation, nonces, session tokens), which is exactly why this pair of device files, easy to overlook as "just more files in `/dev`," is worth understanding precisely rather than treating as interchangeable.📝 **EXERCISE 4a**: Build one pipeline that (1) finds every `.log` file under `/var/log` modified in the last 7 days, (2) safely passes them through `xargs` (using the `-print0`/`-0` pairing) to `wc -l` each one, and (3) uses `tee` so the results are both shown on screen and saved to `~/log_line_counts.txt`. Then generate a 16-byte random hex string with `head -c 16 /dev/urandom | xxd -p` — a realistic way to generate a random token or test value from the shell.

---

### 🧪 Mini-Lab: End of Part I — "Making sense of a messy directory"

**Objective**: Combine filesystem navigation, inode/link behavior, and stream redirection into one realistic task, without yet using any permissions or user concepts (those come in Part III).

**Scenario**: You've been handed a directory of oddly-organized text files from a departing colleague and need to make it usable before you can search it properly (Part II).

**Environment assumptions**: Any Linux system with a home directory you can write to — no root/sudo needed for this lab.

**Tasks**:
1. Create `~/lab1/raw/` and, inside it, three files named `session1.txt`, `session2.txt`, `session3.txt`, each containing a few lines of arbitrary text (use `echo "line" >> file` a few times per file).
2. Create a **hard link** from `session1.txt` to `~/lab1/session1_backup.txt`, and a **symbolic link** from `session2.txt` to `~/lab1/session2_link.txt`.
3. Delete the *original* `session1.txt`. Confirm the backup still has the data. Delete the *original* `session2.txt`. Confirm what happens to the symlink.
4. Using only redirection and pipes (no `grep` yet — that's Part II), combine all three original session files' surviving content into one file called `combined.txt`, then use `wc -l` to report the total line count.
5. Run `stat` on `combined.txt` and identify its inode number and its three timestamps.

**Hints**: Step 3 is the point of the lab — predict what happens to each link *before* you run the delete, then check whether you were right.

**Expected observations**: The hard-linked backup should retain its data after the original is deleted (same inode, Chapter 3.2). The symlink should become "broken" — `ls -l` will still show it, but attempting to read it will fail, because it stored a *path*, not a data reference (Chapter 3.3).

**Common mistakes**: Confusing "the symlink file is deleted" with "the symlink is broken" — the symlink *file itself* still exists; it just no longer resolves to anything.

**Concepts reinforced**: Chapter 2 (paths), Chapter 3 (inodes, hard vs. symbolic links), Chapter 4 (redirection, pipes, `wc`).
---

## Part II — Finding and Manipulating Information

## Chapter 5: Viewing and Editing Files

You now understand streams and redirection well enough to understand *why* these commands behave as they do — most of them are, at heart, simple programs that read stdin or a file and write to stdout.

### 5.1 Viewing whole files

**`cat filename`** — "concatenate." Dumps the entire file to stdout at once. Fine for short files; unusable for anything longer than a screen.

**`less filename`** — opens the file in a scrollable **pager**: you can move with arrow keys / `Page Up`/`Page Down`, search forward with `/pattern` (press `n` for next match, `N` for previous), search backward with `?pattern`, jump to the end with `G` and the start with `g`, and quit with `q`. `less` loads content as needed rather than all at once, so it comfortably handles huge files (multi-gigabyte logs) that would choke `cat`. `less` is the modern standard; you may still see the older `more` in scripts or minimal systems — `more` is a strict subset of `less`'s functionality (can't scroll backward), kept mainly for legacy compatibility.

**`head filename`** — shows the first 10 lines by default; `head -n 20 filename` shows the first 20.
**`tail filename`** — shows the last 10 lines by default; `tail -n 20 filename` the last 20.
**`tail -f filename`** — "follow": keeps the file open and prints new lines *as they're written*, live. This is one of the most-used commands in security operations — watching a log file in real time as an attack unfolds or as you test an exploit against your own lab.

```
$ tail -f /var/log/auth.log
```

### 5.2 Editing files: nano and vim

You will need a **text editor** that runs inside the terminal (a "TUI" editor), because you'll frequently be editing config files over SSH on a remote box with no graphical interface at all.

**`nano`** is the beginner-friendly option: open with `nano filename`, edit like a normal text editor, and the bottom of the screen lists the available commands using the `^` symbol for the `Ctrl` key — `^O` (Ctrl+O) to save ("Write Out"), `^X` to exit. Nano is widely available and forgiving; use it for anything you need to edit quickly and correctly under pressure.

**`vim`** (or the older `vi`) is a **modal editor** — it has distinct *modes* that determine what your keystrokes do, which is what makes it initially confusing and eventually extremely fast. The two modes you must know to survive:

- **Normal mode** (the mode you start in): keystrokes are *commands*, not text. `h`/`j`/`k`/`l` move left/down/up/right; `dd` deletes a line; `yy` copies ("yanks") a line; `p` pastes; `x` deletes a single character; `u` undoes; `/pattern` searches; `:wq` saves and quits; `:q!` quits **without** saving (discarding changes) — this is the command every beginner needs memorized, because if you're stuck in vim not knowing what to do, `Esc` then `:q!` then Enter always gets you out.
- **Insert mode**: keystrokes are typed as literal text, like a normal editor. Enter it from normal mode with `i` (insert before cursor) or `a` (append after cursor). Return to normal mode with `Esc`.

Why does `vim` matter enough to learn despite `nano` being easier? Because some form of `vi` ships by default on most Unix-like systems, including many minimal servers, recovery environments, and containers where `nano` isn't installed — as a security professional you will regularly land on boxes where a `vi`-family editor is your only option. 🧭 **VERIFY**: don't assume — run `which vim vi nano` on any new box before you need an editor under pressure; some minimal/embedded systems (e.g., BusyBox-based images) ship only a small `vi` clone with a limited command set, not full `vim`.

**One trick worth knowing now, before anything else**: you open a file, edit it, then realize you needed `sudo` to save — without losing your changes, run `:w !sudo tee % > /dev/null` from inside vim. This writes your buffer through `sudo tee` (piping to a privileged process, Chapter 4.7) instead of writing directly, using `%` (vim's shorthand for "the current file's path"). This matters beyond convenience: `visudo` (Chapter 9.3) and `crontab -e` (Chapter 14.6) both open your `$EDITOR`, which defaults to a `vi`-family editor on most systems — meaning the handful of commands above are not optional trivia, they're what you'll be handed at some of the most privileged editing moments you'll encounter.

The material above is enough to survive. For the full picture — vim's operator+motion grammar, text objects, visual-block editing, search-and-replace with `:s`/`:g`, registers, marks, and macros (genuinely useful for security work like turning a raw IOC list into firewall rules) — see **[Appendix F: Vim In Depth](#appendix-f-vim-in-depth)**, which you can read now or come back to once you're comfortable with the basics.

📝 **EXERCISE 5**: Open a test file with `vim`, press `i`, type a line of text, press `Esc`, type `:wq` and Enter to save and quit. Reopen it, press `Esc` then `:q!` to practice exiting *without* saving after making a change. *Expected observation*: after `:q!`, your edit should be gone — confirm by reopening the file a third time. *Common mistake*: pressing `:wq` while still in Insert mode types the literal characters `:wq` into the file instead of running the command — always confirm you've pressed `Esc` first (the mode indicator, if your vim shows one, will not say `-- INSERT --`).

---

## Chapter 6: Searching — grep, find, locate

You now know how to view files and connect commands with pipes. This is where those two skills combine into real investigative power — searching *inside* file content, and searching the filesystem *for* files, are the two core skills of enumeration, log analysis, and CTF work.

> 🔎 **A preview of the enumeration mindset** (not a prerequisite — you'll build the full version in Chapter 30 and Appendix C): every security investigation, from a CTF box to a real incident, starts with the same basic question repeated over and over — *"what's actually here, and is it what I expect?"* `grep` and `find`, learned properly in this chapter, are the first two tools that let you ask that question systematically instead of guessing. As you learn each new topic in the chapters ahead (permissions, processes, networking...), notice that this book keeps returning to the same small set of investigative questions applied to a new domain — that repetition **is** the enumeration mindset; there's no separate trick to learn later, just more places to point the same habit.

### 6.1 `grep` — searching inside text

**`grep`** ("global regular expression print") searches input for lines matching a **pattern** and prints the matching lines. It can read from stdin (via a pipe) or take a filename directly.

```
$ grep "root" /etc/passwd
```

Key flags:
- `-i` — case-insensitive matching.
- `-r` (or `-R`) — recursive: search every file under a given directory.
- `-n` — show line numbers alongside matches.
- `-v` — **invert** match: show lines that do *NOT* match (extremely useful for filtering noise out of logs).
- `-c` — print only a count of matching lines, not the lines themselves.
- `-l` — when searching multiple files, print only the *filenames* that contain a match, not the matching lines themselves.
- `-w` — match whole words only (so searching `cat` doesn't also match `concatenate`).
- `-E` — enable **extended regular expressions** (see below); equivalent to using `egrep`.
- `-A n` / `-B n` / `-C n` — print `n` lines of context After / Before / around (Context) each match. Very useful when a single log line isn't enough to understand what happened.

**Regular expressions (regex)**: `grep`'s real power is pattern matching beyond literal text. A few essentials:
- `.` matches any single character.
- `*` matches zero or more of the preceding character.
- `^` anchors to the start of a line; `$` anchors to the end.
- `[abc]` matches any one of `a`, `b`, or `c`; `[0-9]` matches any digit; `[^0-9]` matches any character that is *not* a digit.
- With `-E` (extended regex): `+` means one-or-more, `?` means zero-or-one, `|` means "or", and `()` groups patterns.

Worked security example:
```
$ grep -E "Failed password for (invalid user )?[a-zA-Z0-9_]+ from [0-9.]+" /var/log/auth.log
```
This pulls failed SSH login attempts and would match both `Failed password for root from 10.0.0.5` and `Failed password for invalid user admin from 10.0.0.5` — the `(invalid user )?` group makes that phrase optional.

```
$ grep -c "Failed password" /var/log/auth.log       # how many failed logins total?
$ grep "Failed password" /var/log/auth.log | grep -oE "[0-9]{1,3}(\.[0-9]{1,3}){3}" | sort | uniq -c | sort -rn
```
That second, denser pipeline extracts IPv4 addresses (`-o` prints *only* the matched text, not the whole line) from failed-login lines, then `sort | uniq -c | sort -rn` (previewed here, fully explained as a pattern you'll reuse often) counts how many times each unique IP appears and ranks the noisiest attacker first — a real brute-force triage technique.

🔐 **SECURITY**: `grep` across logs is arguably the single most common command a SOC analyst or incident responder runs. You will use it to hunt for indicators of compromise (IPs, usernames, filenames, specific error strings) across potentially millions of log lines, quickly, without needing a SIEM.

### 6.2 `find` — searching the filesystem for files

While `grep` searches *inside* file content, **`find`** searches the filesystem tree itself, filtering on file *properties*: name, type, size, permissions, owner, modification time.

Basic syntax: `find <starting-path> <tests/filters> <action>`.

```
$ find /home -name "*.txt"                       # find all .txt files under /home
$ find / -type d -name "config" 2>/dev/null       # find directories named "config", suppress permission-denied errors
$ find / -perm -4000 2>/dev/null                  # find files with the SUID bit set (Chapter 7!)
$ find / -user root -perm -o+w -type f 2>/dev/null  # root-owned files that are world-writable — dangerous misconfig
$ find / -mtime -1 2>/dev/null                    # files modified in the last 1 day
$ find /var/www -name "*.php" -newer /etc/passwd  # files newer than a reference file — useful for incident timelines
```

Key filters:
- `-name pattern` — match filename (case-sensitive; use `-iname` for case-insensitive). Supports shell wildcards (`*`, `?`) — see Chapter 11 for exactly how those work.
- `-type f|d|l` — filter by type: regular file, directory, symlink.
- `-size +10M` / `-size -1k` — filter by size (`+` larger than, `-` smaller than).
- `-user name` / `-group name` — filter by owner/group (Chapter 8).
- `-perm mode` — filter by permission bits (Chapter 7 explains octal notation this relies on).
- `-mtime n` — modified `n` days ago; `-mtime -n` means "less than `n` days ago" (i.e., more recent than); `-mtime +n` means "more than `n` days ago." There are equivalents for access time (`-atime`) and inode change time (`-ctime`) — the crucial difference between these three timestamps is fully unpacked in Chapter 29.

Actions:
- `-delete` — deletes every matched file. ⚠️ **DANGER**: test your filters with no action (or with `-print`, the default) *before* adding `-delete`. A mistyped `find` with `-delete` can wipe out far more than intended.
- `-exec command {} \;` — run `command` on each matched file, with `{}` substituted for the filename, and the whole thing terminated by an escaped semicolon. Example: `find /var/www -name "*.php" -exec grep -l "eval(" {} \;` searches every PHP file under a web root for the string `eval(` (a common — though not definitive — sign of obfuscated web-shell code), printing filenames that match.

🔐 **SECURITY**: `find` is essential for **enumeration** — both offensive (hunting for SUID binaries as a privilege-escalation vector, Chapter 25) and defensive (hunting for world-writable files, recently modified system binaries, or unexpectedly-owned files as signs of tampering).

### 6.3 `locate` — fast filename search via a prebuilt index

`find` walks the *live* filesystem every time you run it, which is thorough but can be slow across an entire disk. **`locate`** instead searches a **prebuilt database/index** of filenames, making it dramatically faster — but with two important caveats:

1. It only matches **filenames**, not other properties like size or permissions.
2. The database is not live — it's built periodically (usually nightly, via a scheduled job — Chapter 14 covers `cron`) by a command called **`updatedb`**. If a file was created *after* the last `updatedb` run, `locate` won't find it until the database refreshes.

```
$ locate passwd
$ sudo updatedb        # manually refresh the database (requires root, since it indexes the whole disk)
$ locate -i readme     # case-insensitive
```

**When to use which**: use `locate` for a fast, casual "where is this file roughly located" search on a system you administer regularly. Use `find` when you need precision (exact type, size, permission, time filters), when the file might be very new, or on a system where you can't be sure `updatedb` has ever run (many minimal server installs and containers don't have `mlocate`/`locate` installed at all, or the cron job disabled) — a security engineer should default to `find` unless speed is the priority and freshness doesn't matter.

📝 **EXERCISE 6**: Find every file under `/etc` modified in the last 7 days with `find /etc -mtime -7`. Then find every SUID-bit file on the system with `find / -perm -4000 -type f 2>/dev/null` and save the output to a file — you'll revisit this exact list meaningfully once Chapter 25 explains what SUID enables.

### 6.4 Regular expressions, visualized

Chapter 6.1 introduced `grep`'s basic metacharacters. Before going further, make the core idea fully concrete with a picture: a regex is a **pattern that walks alongside the text**, character by character, and either matches or doesn't at each position.

```
  Pattern:   ^Failed password for (invalid user )?(\w+) from ([\d.]+)

  Text:      Failed password for invalid user admin from 203.0.113.5

  ^Failed password for (invalid user )?     (\w+)    from    ([\d.]+)
  │└──────────┬───────┘└──────┬──────┘      └─┬─┘            └──┬───┘
  │      literal text    optional group      captures         captures
  │      (must match       (may or may       the username     the IP address
  │      exactly)          not be present)
  │
  anchor: must match
  at the START of the line

  Match found. Two CAPTURE GROUPS extracted:
     group 1 (\w+)     = "admin"
     group 2 ([\d.]+)  = "203.0.113.5"
```

This is the mental model for everything below: a regex engine tries to align the pattern against the text, character class by character class, and reports where (and, with groups, *what*) matched.

### 6.5 The full metacharacter toolkit

Chapter 6.1 covered `.`, `*`, `^`, `$`, and basic `[ ]` classes. Here is the complete picture, split into **Basic Regular Expressions (BRE)** — `grep`'s default — and **Extended Regular Expressions (ERE)** — enabled with `grep -E` (equivalently, the `egrep` command, though `-E` is preferred today since `egrep` is a deprecated legacy alias):

| Symbol | Meaning | BRE (default `grep`) | ERE (`grep -E`) |
|---|---|---|---|
| `.` | any single character | ✓ | ✓ |
| `*` | zero or more of the preceding atom | ✓ | ✓ |
| `^` `$` | anchor to start / end of line | ✓ | ✓ |
| `[abc]` `[^abc]` | one char from the set / NOT from the set | ✓ | ✓ |
| `[a-z]` `[0-9]` | character range | ✓ | ✓ |
| `[[:alpha:]]` `[[:digit:]]` `[[:space:]]` | POSIX named classes (locale-safe alternatives to `a-z`/`0-9`) | ✓ | ✓ |
| `+` | one or more | needs `\+` | `+` |
| `?` | zero or one (optional) | needs `\?` | `?` |
| `{n,m}` | between n and m repetitions | needs `\{n,m\}` | `{n,m}` |
| `\|` | alternation ("or") | needs `\|` | `\|` |
| `( )` | grouping (for `\|`, for repetition, for backreferences) | needs `\(` `\)` | `(` `)` |
| `\1` `\2` | backreference to a previously captured group | ✓ | ✓ |
| `\b` | word boundary | GNU grep extension, both modes | GNU grep extension, both modes |

The practical takeaway: **in plain `grep`, `+`, `?`, `{}`, `|`, and `()` all need a backslash in front of them to mean anything special** (otherwise they're literal characters) — this trips up almost everyone at first. `grep -E` removes that requirement, matching the more familiar syntax most other tools (and this book's earlier examples) use. **Default to `grep -E` unless you have a specific reason not to** — it's less error-prone and it's what you'll reach for in nearly every real investigation.

```
        BRE (default)              ERE (-E)
        grep 'a\+b'         ≡      grep -E 'a+b'
        grep 'a\|b'         ≡      grep -E 'a|b'
        grep '\(ab\)\{2\}'  ≡      grep -E '(ab){2}'
```

**Quantifiers, visualized** — the difference between `*`, `+`, `?`, and `{n,m}`:
```
  pattern:  colou?r        matches:  color, colour                (? = 0 or 1)
  pattern:  go+gle          matches:  gogle, google, gooogle...     (+ = 1 or more)
  pattern:  ca*t             matches:  ct, cat, caat, caaat...       (* = 0 or more)
  pattern:  \d{3,5}            matches:  any run of 3 TO 5 digits    ({n,m} = a RANGE of counts)
```

**Backreferences** — matching text that repeats *itself*, not a fixed pattern:
```
  pattern:  (\w+) \1

  text:  "the the cat sat"
          └┬┘ └┬┘
        group1 backreference \1 —
        must match the SAME TEXT
        group 1 just captured

  Matches "the the" (a duplicated word) — genuinely useful for catching
  copy-paste errors or, in log analysis, repeated identical tokens.
```

### 6.6 Anchors and boundaries, visualized

```
   ^pattern          matches only at the very START of a line
   pattern$           matches only at the very END of a line
   ^pattern$            matches a line that is EXACTLY "pattern" and nothing else
   \bword\b               matches "word" as a WHOLE WORD only (not inside a longer word)

        "password" vs "\bpassword\b" against the text "mypassword123":

        "password"      →  MATCHES (found inside "mypassword123")
                              my█████████123
                                └───┬───┘
                                 matched, even though
                                 embedded in a longer word

        "\bpassword\b"  →  NO MATCH (not a standalone word here —
                              no word boundary immediately before "password")
```
`grep -w` is the equivalent of wrapping your whole pattern in `\b...\b` automatically — reach for `-w` when you want to match a whole word/token, not a substring (e.g., searching for the user `bin` in a log without also matching `bind`, `binary`, `combine`).

### 6.7 `grep` power flags, and full worked pipelines

Building on Chapter 6.1's flag list, here are the ones that turn `grep` into a serious investigative tool:

| Flag | Purpose |
|---|---|
| `-P` | Perl-compatible regex (PCRE) — adds lookaheads `(?=...)`, lookbehinds `(?<=...)`, and non-greedy `*?` that BRE/ERE don't support. Not available on every `grep` build, but common on Linux. |
| `-o` | print **only the matched text**, not the whole line — essential for extraction pipelines. |
| `-m N` | stop after `N` matches per file — useful on huge files when you just need to confirm a pattern exists. |
| `-f patternfile` | read patterns from a file, one per line — for matching against a long list of known-bad IPs/hashes/domains at once. |
| `--include="*.php"` / `--exclude="*.min.js"` | when combined with `-r`, restrict recursive search to (or exclude) specific filename patterns. |
| `--exclude-dir=node_modules` | skip entire directory trees during a recursive search. |
| `-z` | treat input as NUL-separated records instead of newline-separated — pairs with `find -print0` (Chapter 4.6) the same way `xargs -0` does. |

**Extraction pipeline, fully visualized** — the "who's attacking me" pattern from Chapter 4.3, now shown as data transforming at each stage:

```
  /var/log/auth.log                                                    (raw log file)
        │
        ▼  grep "Failed password"
  Failed password for invalid user admin from 203.0.113.5 port 51000
  Failed password for root from 203.0.113.5 port 51001
  Failed password for invalid user test from 198.51.100.20 port 44210    (filtered lines)
        │
        ▼  grep -oE "[0-9]{1,3}(\.[0-9]{1,3}){3}"
  203.0.113.5
  203.0.113.5
  198.51.100.20                                                          (IPs ONLY, extracted)
        │
        ▼  sort
  198.51.100.20
  203.0.113.5
  203.0.113.5                                                            (grouped together,
        │                                                                 duplicates now adjacent)
        ▼  uniq -c
     1 198.51.100.20
     2 203.0.113.5                                                       (counted per unique IP)
        │
        ▼  sort -rn
     2 203.0.113.5                                                       (busiest attacker FIRST —
     1 198.51.100.20                                                      ready for triage/Fail2Ban)
```
As one line: `grep "Failed password" /var/log/auth.log | grep -oE "[0-9]{1,3}(\.[0-9]{1,3}){3}" | sort | uniq -c | sort -rn`. `uniq` (which only merges **adjacent** duplicate lines — this is precisely *why* `sort` must run first) and `sort -rn` (`-r` reverse, `-n` numeric — so `10` correctly sorts above `9`, unlike a plain alphabetic sort) are the two small tools that make this pipeline work; you'll see them again constantly.

**Combining `grep` with `xargs`** (Chapter 4.6), a real dual-stage investigation:
```
$ grep -rl "eval(" /var/www --include="*.php" | xargs -I{} ls -la {}
```
Stage 1 (`grep -rl`) finds *which files* contain a suspicious pattern (`-l` = filenames only, from Chapter 6.1); stage 2 (`xargs`) takes that list of filenames and runs a **second** command against each one — here, getting detailed metadata (owner, permissions, timestamp — Chapters 7 and 26) on every flagged file in one pipeline, without manually copy-pasting filenames between commands.

### 6.8 `sed` and `awk`: grep's two constant pipeline partners

You've built pipelines like `grep ... | sort | uniq -c | sort -rn` throughout this chapter. In real-world use, two more tools appear in that same pipeline position almost as often as `grep` itself — worth a working introduction now, even though full mastery of either is its own book.

**`sed`** ("stream editor") applies text transformations to every line of input, most commonly for substitution:
```
$ sed 's/old/new/' file.txt         # replace the FIRST match per line (same semantics as vim's :s, Appendix F)
$ sed 's/old/new/g' file.txt          # replace ALL matches per line ('g' = global, same idea as vim's :s///g)
$ sed -i 's/old/new/g' file.txt         # -i = edit the file IN PLACE (⚠ no undo — test without -i first)
$ sed -n '5,10p' file.txt                 # -n suppresses default output; 'p' on lines 5-10 prints ONLY those
$ sed '/DEBUG/d' access.log                 # delete every line matching a pattern (the non-interactive
                                              # equivalent of vim's :g/DEBUG/d from Appendix F)
```
The mental model: `sed` reads input **one line at a time**, applies your command to each, and prints the result — it's `grep`'s filtering idea extended to *transforming* lines, not just selecting them.

**`awk`** is a full pattern-scanning and field-processing language, but 90% of its everyday security/sysadmin use is one idiom: splitting each line into whitespace-delimited **fields** (`$1`, `$2`, ... and `$0` for the whole line) and acting on specific ones:
```
$ awk '{print $1}' access.log            # print just the FIRST field of every line (e.g., the source IP
                                            # in a standard access log format)
$ ps aux | awk '{print $2, $11}'           # print PID and COMMAND columns from `ps aux` output —
                                              # far more precise than eyeballing columns
$ awk -F: '{print $1}' /etc/passwd           # -F sets a CUSTOM field separator — here, colon,
                                                # extracting just usernames from Chapter 8.2's file
$ awk '$3 == "401" {print $1}' access.log      # CONDITIONAL: print field 1 only where field 3 equals "401"
```

```
   grep "Failed password" auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn
        │                              │
    Chapter 6.1's                 NF = "Number of Fields" — a BUILT-IN awk variable.
    filtering step,               $(NF-3) means "the field 3 positions before the
    same as before                last one" — useful when the field you want is a
                                   FIXED DISTANCE from the end of the line, even if
                                   the total field count varies slightly between lines
                                   (a common, genuinely useful awk trick for log parsing)
```

**When to reach for which tool** — a fast decision guide, now that you know all three:
- Need to know **whether** a pattern exists, or **which lines** contain it → `grep` (6.1).
- Need to **change** text (substitute, delete matching lines) across a file or stream → `sed`.
- Need to work with specific **columns/fields** of structured-ish text (logs, `ps` output, `/etc/passwd`) → `awk`.

They compose freely, and real pipelines routinely chain two or all three — `grep` to narrow down, `awk` to extract a field, `sort`/`uniq -c` to rank, exactly extending the pattern from 6.7's worked pipeline.
📝 **EXERCISE 6a**: Using only `grep -E` (extended mode), write a single pattern that matches a line containing either an IPv4 address **or** the literal word `unauthorized`, case-insensitively. Then take the SUID-binary list you saved in Exercise 6, and use `grep -v` to produce a second list showing only the binaries that are **not** `/usr/bin/passwd` or `/usr/bin/sudo` (i.e., filter out the two well-known, expected entries so only unusual ones remain) — this is precisely the kind of noise-reduction step a real SUID audit (Chapter 25.2) starts with.

---

### 🧪 Mini-Lab: End of Part II — "Triaging a noisy log file"

**Objective**: Combine editing and searching skills into a realistic log-triage task.

**Scenario**: A teammate exported a suspicious-looking web server access log and asked you to pull out the noisiest source IPs and remove obvious junk lines before sharing it further.

**Environment assumptions**: Any Linux system; no root needed. You'll build the sample log yourself since a real one isn't provided.

**Tasks**:
1. Build a fake log file `~/lab2/access.log` with ~20 lines in this rough shape (vary the IPs and status codes yourself): `203.0.113.5 - - "GET /login HTTP/1.1" 401` — include several repeated IPs and a handful of `DEBUG:` junk lines mixed in.
2. Open the file in `vim` and use `:g/DEBUG/d` (Chapter 5's Appendix F, or just `grep -v` if you haven't read Appendix F yet) to remove every junk line, then save.
3. Using `grep -oE` and the IPv4 pattern from Chapter 6, extract every IP address into its own file.
4. Using `sort | uniq -c | sort -rn`, produce a ranked list of the noisiest IPs.
5. Using `find`, locate every file under `~/lab2/` modified in the last hour.

**Hints**: If you skipped Appendix F, `grep -v "DEBUG" access.log > cleaned.log` accomplishes the same cleanup step non-interactively.

**Expected observations**: Your ranked IP list should have the IP you repeated most often at the top. `find -mtime` style filters may not have fine enough granularity for "last hour" on some systems — 🧭 **VERIFY**: check whether your `find` supports `-mmin` (minutes) for finer-grained testing if `-mtime` isn't precise enough.

**Common mistakes**: Forgetting `-o` on `grep` and getting whole matching *lines* instead of just the extracted IP addresses; forgetting `sort` before `uniq -c` (Chapter 6.7 explains why `uniq` alone won't work without it).

**Concepts reinforced**: Chapter 5 (editing), Chapter 6 (grep, regex, find, pipelines).
---

## Part III — Identity and Access

## Chapter 7: Permissions and Ownership

This is one of the most important chapters in this book. Nearly every privilege-escalation path, every "why can't I run this," every hardening checklist item, and every security misconfiguration you'll investigate as a professional traces back to the concepts here.

### 7.1 Why permissions exist

Linux is a **multi-user** system by design — even your personal laptop technically supports multiple accounts. The kernel needs a way to decide, for every single file operation, whether the process attempting it is *allowed* to. That decision is made using **permissions** (what actions are allowed) combined with **ownership** (who the rules apply to).

### 7.2 Reading `ls -l` output field by field

Recall from Chapter 2 that `ls -l` shows a detailed listing. Let's fully decode a realistic line:

```
-rwxr-xr-- 1 alice developers 8192 Aug 20 09:15 test.sh
```

Breaking this into its exact fields, left to right:

1. **`-rwxr-xr--`** — the **file type and permission string**, ten characters, explained fully in 7.3 below.
2. **`1`** — the **link count** (Chapter 3.2): how many directory entries (hard links) point at this file's inode. For a regular file this is usually 1 unless hard links exist; for a directory, it's related to the number of subdirectories it contains (every directory has at least 2: itself via `.`, and the entry in its parent).
3. **`alice`** — the **owning user**.
4. **`developers`** — the **owning group**.
5. **`8192`** — size in bytes.
6. **`Aug 20 09:15`** — last modification timestamp.
7. **`test.sh`** — the filename.

### 7.3 The permission string, character by character

`-rwxr-xr--` breaks into **four** parts:

```
-    rwx    r-x    r--
^     ^      ^      ^
type  owner  group  others
```

**Character 1 — file type**: `-` = regular file, `d` = directory, `l` = symlink, etc. (full table in Chapter 3.1).

**Characters 2–4 — owner permissions**: what the *owning user* (`alice`) can do.
**Characters 5–7 — group permissions**: what members of the *owning group* (`developers`) can do.
**Characters 8–10 — other permissions**: what *everyone else* on the system can do.

Within each triplet, the three positions always represent, in fixed order: **read (r)**, **write (w)**, **execute (x)**. A `-` in any position means that permission is absent.

So `-rwxr-xr--` means: **owner** (`alice`) has read, write, and execute; **group** (`developers`) has read and execute but not write; **others** have read only, no write, no execute.

One more thing worth making explicit, since it trips people up: the kernel checks these three triplets **in a fixed order, and stops at the first one that applies to the requesting process** — it does not somehow combine all three:

```
   process (running as some UID/GID) requests access to a file

            │
            ▼
   Is the requesting UID the file's OWNER?
            │
       yes ─┴─ no
        │       │
        ▼       ▼
   use OWNER   Is the requesting process's GID (or a supplementary
   bits ONLY    group, Chapter 8.4) the file's GROUP?
   — stop            │
   here          yes ─┴─ no
                  │       │
                  ▼       ▼
             use GROUP   use OTHER bits
             bits ONLY    ONLY — stop here
             — stop here

   This is why a root-owned file that's rwx------ (700) can still deny
   YOU even if you're in a group that would otherwise have access —
   if you're not the OWNER, owner bits are irrelevant to you entirely,
   and the check moves straight to group, never "falling back."
```

### 7.4 What r, w, x actually mean — and why directories are different

This is the part almost every learner gets subtly wrong, so read carefully.

**On a regular file:**
- **`r` (read)** — can view the file's contents (e.g., `cat`, `less`, or opening it in an editor).
- **`w` (write)** — can modify the file's contents, including truncating or overwriting it.
- **`x` (execute)** — can run the file as a program/script (only meaningful if it's actually executable code or has a valid **shebang** — see Chapter 12).

**On a directory, these three letters mean something conceptually different, not just "the same idea applied to a folder":**
- **`r` (read)** — can **list** the directory's contents (e.g., `ls` will show filenames). Without `r`, you cannot see *what's inside* — even if you know a filename exists inside, `ls` on the directory itself will fail or show nothing.
- **`w` (write)** — can **create, delete, or rename** entries *within* that directory. This is a critical, frequently-misunderstood point: **write permission on a directory controls whether you can delete files inside it — even files you don't own and can't otherwise modify** (unless the **sticky bit**, covered in 7.7, is set to prevent exactly this). Deleting a file is fundamentally an operation on the *directory entry* (removing a name→inode mapping, per Chapter 3.2), not on the file's own permissions.
- **`x` (execute)** — usually called "traversal" or "search" permission for directories, not "execute" in the program sense. It controls whether you can **pass through** the directory to access things *inside* it by name — `cd` into it, or open a specific file inside it *if you already know its exact name/path*, even without `r`. Without `x` on a directory, every operation that needs to reach *into* it (even indirectly, like accessing `dir/subdir/file.txt`) fails, regardless of what permissions the target file itself has.

Concretely, this means:
- A directory with `r` but no `x` lets you *see filenames* via `ls`, but you cannot `cd` into it or open any file inside it.
- A directory with `x` but no `r` lets you `cd` into it and access files *if you already know their names*, but `ls` on it will fail (you can't discover what's there).
- **This is exactly why a private home directory is typically `rwx------` (700) — you need all three yourself, and everyone else should have none, to prevent them from listing, entering, or manipulating your files.**

🔐 **SECURITY**: This distinction is the source of a real, common misconfiguration: an administrator sets a sensitive directory to `r-x` for others thinking "read-only access is fine," not realizing that combined with an executable script inside, or with a subdirectory they *do* have write access to somewhere along the chain, this can expose more than intended. Always reason about the *entire path* — permissions are enforced at every directory level from `/` down to the target.

### 7.5 Symbolic and octal notation for `chmod`

**`chmod`** ("change mode") modifies permissions. It accepts two notations.

**Octal (numeric) notation** is based on the fact that each triplet (rwx) can be represented as a 3-bit binary number, converted to a single digit 0–7:

| Permission | Binary | Value |
|---|---|---|
| `r` | 100 | **4** |
| `w` | 010 | **2** |
| `x` | 001 | **1** |
| none | 000 | **0** |

You sum the values you want *within each triplet* — since binary positions don't overlap, addition and OR-ing give the same result here. So:
- `rwx` = 4+2+1 = **7**
- `r-x` = 4+0+1 = **5**
- `r--` = 4+0+0 = **4**
- `rw-` = 4+2+0 = **6**

An octal `chmod` command gives three digits, one per triplet (owner, group, other):

```
$ chmod 754 test.sh
```
This sets: owner = 7 (`rwx`), group = 5 (`r-x`), other = 4 (`r--`) — reconstructing exactly the `-rwxr-xr--` string from section 7.3. This is precisely the worked example this book promised you: `chmod 754 test.sh` produces `rwx | r-x | r--`.

```
        chmod   7    5    4
                │    │    │
                │    │    └──  OTHER   = r-- = 4+0+0
                │    └───────  GROUP   = r-x = 4+0+1
                └────────────  OWNER   = rwx = 4+2+1

           r        w        x
        ┌─────┐  ┌─────┐  ┌─────┐
        │  4  │  │  2  │  │  1  │   ← add whichever of these you want,
        └─────┘  └─────┘  └─────┘     per triplet — max per triplet is 7 (rwx)
```

**Symbolic notation** uses letters and is better when you want to change *only part* of the permissions without recalculating the whole octal value:

- `u` = user (owner), `g` = group, `o` = others, `a` = all (u+g+o).
- `+` adds a permission, `-` removes a permission, `=` sets permissions exactly (overwriting whatever was there for that scope).

```
$ chmod u+rwx test.sh    # ADD read/write/execute for the owner only; group/other UNCHANGED
$ chmod u-rwx test.sh    # REMOVE read/write/execute from the owner only; group/other UNCHANGED
$ chmod u=rx test.sh     # SET owner's permissions to exactly read+execute (removes write if present, adds nothing else)
$ chmod g+x test.sh      # ADD execute for group only
$ chmod a+x test.sh      # ADD execute for owner, group, AND other simultaneously
```

The critical difference between `+`/`-` and `=`: `+` and `-` are **incremental** (change only the specified bit, leave everything else in that scope untouched), while `=` is **absolute** (replace the *entire* set of permissions for that scope with exactly what you specify — anything not listed is removed).

`chmod -R` applies recursively to a directory and everything inside it. ⚠️ **DANGER**: `chmod -R 777` (read+write+execute for everyone, on everything) is a classic anti-pattern, sometimes used out of frustration when something "isn't working," and sometimes made worse in scripts by an unquoted or wildly-scoped path. It creates a huge attack surface (any local user or any process — including a compromised web application — can now read, modify, or execute anything under that path) and should almost never appear outside of a deliberately, narrowly scoped exercise.

### 7.6 Ownership: `chown` and `chgrp`

Permissions define *what's allowed*; ownership defines *who the rules apply to*. Every file has exactly one owning **user** and one owning **group**.

**`chown`** changes the owning user (and optionally group):
```
$ sudo chown bob test.sh          # change owner to bob
$ sudo chown bob:developers test.sh   # change owner to bob AND group to developers
$ sudo chown -R www-data:www-data /var/www/mysite   # recursively re-own a web directory (common deployment task)
```

**`chgrp`** changes only the owning group:
```
$ sudo chgrp developers test.sh
```

Both typically require root privilege (`sudo`, Chapter 9) *unless* you're the file's current owner changing it to a group you belong to — regular users generally cannot give away files to arbitrary other users, to prevent abuse (e.g., dumping disk-quota-consuming files onto someone else's account).

### 7.7 `umask`: default permissions for new files

When you create a new file or directory, what permissions does it start with? That's controlled by **`umask`** ("user file-creation mask") — a value that gets *subtracted* (technically, bitwise-ANDed with the complement) from a system base default (`666` = `rw-rw-rw-` for files, `777` = `rwxrwxrwx` for directories) at creation time.

```
$ umask
0022
```
A `umask` of `022` means: remove write (`2`) from group and other. Applied to the file base default of `666`: `666 - 022 = 644` (`rw-r--r--`) for new files. Applied to the directory base default of `777`: `777 - 022 = 755` (`rwxr-xr-x`) for new directories. (Files never get the execute bit by default even though directories do — that base-default distinction is intentional, since most newly created files are data, not programs.)

You can set it for your current shell session with `umask 027` (a stricter default, commonly used on servers handling sensitive data — group gets no write, others get nothing at all), or permanently by adding a `umask` line to your shell startup file (Chapter 10).

### 7.8 SUID, SGID, and the sticky bit

Beyond the basic rwx model, three special bits change behavior in important, security-relevant ways.

**SUID (Set User ID)** — when set on an **executable file**, running that program temporarily grants the *process* the privileges of the file's **owner**, rather than the privileges of the user who launched it. Shown as an `s` in the owner's execute position (`rwsr-xr-x`), replacing the normal `x`.

The canonical legitimate example is `/usr/bin/passwd`, which needs to write to `/etc/shadow` (a file only root can normally write to — Chapter 8) so that *any* regular user can change their own password, without giving that user general root access. `passwd` is owned by root and has SUID set, so it briefly runs *as root* only for the specific, narrow task the program itself was written to perform.

```
$ ls -l /usr/bin/passwd
-rwsr-xr-x 1 root root 68208 ... /usr/bin/passwd
```

🔐 **SECURITY**: SUID is a double-edged sword and is central to real-world privilege escalation, previewed here and fully developed in Chapter 25: if an attacker finds a SUID-root binary with a bug (or a binary that shells out to another program without a fully-qualified path, vulnerable to `$PATH` manipulation — Chapter 10), running it can grant that attacker root-equivalent code execution, even though they only had a low-privilege shell moments before. This is precisely why the `find / -perm -4000` exercise in Chapter 6 is a real enumeration step, not busywork — a security professional audits SUID binaries on any system they assess, looking for unexpected or custom ones.

Set it: `chmod u+s filename` (symbolic) or as the leading digit `4` in a four-digit octal mode, e.g. `chmod 4755 filename`.

**SGID (Set Group ID)** — analogous but for the group. On an **executable**, the process runs with the privileges of the file's *group* rather than the group of the launching user. On a **directory**, SGID has a different and very useful meaning: any new file or subdirectory created inside inherits the *directory's* group automatically, rather than the creating user's primary group — commonly used on shared team directories so every file collaborators create ends up in the same group without anyone having to remember to `chgrp` manually.

Shown as `s` in the group's execute position. Set with `chmod g+s dirname` or octal digit `2`, e.g. `chmod 2775 dirname`.

**The sticky bit** — historically used for something else entirely (hinting the kernel to keep a program's code in memory — obsolete on modern systems), but its *modern and only relevant meaning* is on **directories**: when set, it restricts deletion/renaming of files inside that directory to **only the file's owner** (or root), **even if other users have write permission on the directory**. This directly patches the "write on directory = can delete others' files" behavior from section 7.4.

The canonical example is `/tmp` — world-writable (everyone needs to create temp files there) but you shouldn't be able to delete or overwrite *someone else's* temp files just because you can write to the directory:
```
$ ls -ld /tmp
drwxrwxrwt 12 root root 4096 Aug 20 09:00 /tmp
```
Notice the trailing `t` (lowercase, meaning execute is also set for others; an uppercase `T` would mean the sticky bit is set but execute is *not*). Set with `chmod +t dirname` or octal digit `1`, e.g. `chmod 1777 dirname`.

**Full four-digit octal summary**: the leading digit encodes special bits as `4` (SUID) + `2` (SGID) + `1` (sticky), summed. `chmod 4755` = SUID + rwxr-xr-x. `chmod 2775` = SGID + rwxrwxr-x. `chmod 1777` = sticky + rwxrwxrwx (exactly `/tmp`'s mode).

### 7.9 ACLs: permissions beyond one owner and one group

The classic owner/group/other model only lets you grant different access to exactly one user (the owner) and one group. Real-world needs are often more granular — "let *this specific additional user* read this file, without changing its group." **Access Control Lists (ACLs)** extend permissions to allow exactly that, per-file, for arbitrary additional users or groups.

```
$ setfacl -m u:bob:rw- report.csv     # grant user bob read+write, independent of owner/group/other
$ getfacl report.csv                   # view the full ACL
```
When a file has ACL entries beyond the basic model, `ls -l` shows a trailing `+` after the permission string (e.g., `-rw-rw-r--+`) as a hint that `getfacl` is needed to see the complete picture. 🔐 As a security professional, always check for that `+` — a file that *looks* properly locked down via the basic `rwx` string can still have broader access granted through an ACL entry that a casual glance would miss entirely.

📝 **EXERCISE 7**: Create a file, run `chmod 640` on it, and predict — before running `ls -l` — exactly what the permission string will look like and what each of owner/group/other can do. Then create a directory, set the sticky bit on it (`chmod +t`), have it be writable by "other," and reason through (you don't need two separate users to reason about this) why a second user could create a file there but not delete a *third* user's file there.

---

## Chapter 8: Users, Groups, and Privilege

Permissions (Chapter 7) only matter in relation to *who* is asking — this chapter defines that "who."

### 8.1 UID and GID

```
   The kernel doesn't see "telos" — it sees a NUMBER:

   username "telos"  ──lookup──►  UID 1000  ──this is what the
                                               kernel actually
                                               compares against
                                               every file's owner

   UID  0        → always ROOT, no matter what the account is NAMED
   UID  1–999    → system/service accounts (www-data, mysql, sshd...)
   UID  1000+    → regular human users
```

Internally, the kernel does not think in usernames — it thinks in numbers. Every user has a **UID (User ID)**, and every group has a **GID (Group ID)**. Usernames are a human-friendly label mapped to a UID; the kernel's actual permission checks (Chapter 7) compare the UID/GID of the requesting process against the UID/GID stored in a file's inode.

- **UID 0** is always **root**, the superuser, regardless of what the account is *named* — if any account has UID 0, it has full root privilege, even if renamed. This is a real technique attackers use for persistence: creating or modifying a low-profile-named account to have UID 0.
- System/service accounts (for daemons like `www-data`, `mysql`, `sshd`) conventionally occupy a low-numbered range (often below 1000), created so services can run under their own restricted identity rather than as root — a core least-privilege practice.
- Regular human user accounts conventionally start at UID 1000 (Debian/Ubuntu) or 1000/500 depending on distro, incrementing for each new user.

### 8.2 `/etc/passwd` — the user database

Despite the alarming name, `/etc/passwd` does **not** store passwords (that used to be true decades ago, and the name stuck). It stores user account metadata, and it is world-readable by design — many programs need to look up username-to-UID mappings. Each line has 7 colon-separated fields:

```
telos:x:1000:1000:Telos:/home/telos:/bin/bash
```

| Field # | Example | Meaning |
|---|---|---|
| 1 | `telos` | Username |
| 2 | `x` | Password placeholder — the literal letter `x` means "the real password hash lives in `/etc/shadow`, not here" (see 8.3) |
| 3 | `1000` | UID |
| 4 | `1000` | Primary GID |
| 5 | `Telos` | GECOS field — comment/full name, often just descriptive text |
| 6 | `/home/telos` | Home directory |
| 7 | `/bin/bash` | Login shell — the program run when this user logs in interactively |

🔐 **SECURITY**: Field 7 matters more than it looks. Service accounts that should never be logged into interactively are conventionally given a shell of `/usr/sbin/nologin` or `/bin/false` — a program that does nothing but immediately exit, refusing an interactive session even if someone obtains that account's credentials. Auditing `/etc/passwd` for service accounts with a *real* shell (`/bin/bash`) instead of `nologin` is a genuine hardening check.

### 8.3 `/etc/shadow` — where password hashes actually live

`/etc/shadow` holds the actual password data, and unlike `/etc/passwd`, it is **only readable by root** (mode `640` or `600`, owned by root, sometimes group `shadow`) — precisely because it contains sensitive hashed credentials.

```
telos:$6$abcd...:19600:0:99999:7:::
```
Key fields: username; the password **hash** (never the plaintext — Linux uses one-way cryptographic hashing, commonly SHA-512 today, indicated by the `$6$` prefix); then several fields governing password aging (last change date, minimum/maximum days between changes, warning period, and account expiration).

An account with `!` or `*` in the hash field instead of a real hash means password login is **disabled** for that account (common for service accounts that should only ever be accessed via `sudo -u`, SSH keys, or not at all).

🔐 **SECURITY**: `/etc/shadow`'s restrictive permissions are one of the highest-value targets in any privilege-escalation or credential-access assessment — if an attacker (or a misconfiguration) makes this file world-readable, or if a backup/log file accidentally contains its contents, every account's password hash becomes available for offline cracking. Always check its permissions specifically: `ls -l /etc/shadow` should show `-rw-r-----` or stricter, owned by root.

### 8.4 Groups and `/etc/group`

A **group** is a named collection of users who share some access. Every user has exactly one **primary group** (recorded in `/etc/passwd` field 4) and can additionally belong to any number of **secondary (supplementary) groups**, recorded in `/etc/group`:

```
sudo:x:27:telos,alice
docker:x:999:telos
```
Format: group name, password placeholder (rarely used), GID, comma-separated list of member usernames.

**`groups username`** shows all groups a user belongs to. **`id username`** (or just `id` for yourself) is more detailed, showing UID, primary GID, and every supplementary group with its GID:
```
$ id telos
uid=1000(telos) gid=1000(telos) groups=1000(telos),27(sudo),999(docker)
```

🔐 **SECURITY**: Group membership is a real privilege boundary, not a cosmetic label. Membership in `sudo` (or `wheel` on Red Hat-family distros) typically grants administrative access (Chapter 9). Membership in `docker` is a famous case worth understanding *now*: because the Docker daemon runs as root and members of the `docker` group can talk to it unrestricted, being in that group is *functionally equivalent to root* on the host, via mechanisms explored further in Chapter 26 — a fact often missed when admins add a "convenience" group membership without appreciating what it actually grants.

### 8.5 Managing users and groups

```
$ sudo useradd -m -s /bin/bash newuser     # create user, -m makes a home directory, -s sets login shell
$ sudo passwd newuser                       # set/change that user's password (prompts interactively)
$ sudo usermod -aG sudo newuser             # ADD newuser to the sudo group (-aG = append to supplementary Groups)
$ sudo userdel -r newuser                   # delete user AND remove (-r) their home directory
$ sudo groupadd developers                  # create a new group
$ sudo gpasswd -d newuser developers        # remove newuser from the developers group
```

⚠️ **DANGER**: `usermod -G sudo newuser` **without** `-a` **replaces** all of that user's supplementary groups with just `sudo`, silently removing them from every other group they were in. Always use `-aG`, never bare `-G`, when your intent is to *add* a group membership.

**`su`** ("switch user") starts a new shell as another user, prompting for *that user's* password: `su - alice` (the `-` gives you a full login-like environment for `alice`, including her home directory and shell config — omitting it keeps your current environment, which usually is not what you want). `su` with no username defaults to `root`.

### 8.6 Login history and account aging: `last`, `lastb`, `who`, `w`, `chage`

Chapter 8.2–8.3 covered *who an account is*. This section covers *when and how accounts have actually been used* — a direct extension of the same investigative instinct Chapter 6 introduced, now pointed at authentication history specifically.

```
$ last                    # successful logins, most recent first — reads /var/log/wtmp
$ last -a telos              # filter to one user
$ lastb                        # FAILED login attempts — reads /var/log/btmp (⚠ often requires root to read)
$ lastlog                        # last login time PER USER, including accounts that have NEVER logged in
$ who                              # who is logged in RIGHT NOW, and from where
$ w                                  # like `who`, plus what each session is currently running
```
```
$ last
telos    pts/0        203.0.113.5      Wed Aug 20 09:15   still logged in
telos    pts/0        192.168.1.50     Tue Aug 19 14:02 - 14:45  (00:43)
reboot   system boot  5.15.0-91-generic Tue Aug 19 08:00
```
Each line shows the account, terminal, **source address** (directly reusable with Chapter 18.1's private-vs-public range knowledge to spot an unexpected external login), and session duration — and `reboot` entries mark exactly when the system restarted, which is itself often forensically significant (Chapter 23.6's log-tampering discussion flagged unexpected reboots as a red flag; `last | grep reboot` is the direct tool for that check).

🔐 **SECURITY**: `lastb` (failed logins) and `last` (successful logins), read together, are one of the fastest ways to sanity-check for brute-force activity or an unexpected successful login following a burst of failures — precisely the kind of correlation Chapter 24.5's incident-timeline methodology asks you to build, now with a purpose-built tool instead of grepping `auth.log` by hand every time. `lastlog` is particularly useful for **spotting dormant or unused accounts** during an audit — an account showing `**Never logged in**` that you didn't expect to exist is worth investigating on its own.

**Account aging and locking**, closing the loop on account lifecycle from Chapter 8.5:
```
$ sudo chage -l telos           # show password aging info: last change, expiry, warning period
$ sudo chage -M 90 telos          # force a password change at most every 90 days
$ sudo passwd -l telos              # LOCK an account (prefixes the password hash, blocking password auth)
$ sudo usermod -L telos               # equivalent way to lock an account
$ sudo passwd -u telos                  # unlock it again
```
Locking an account (rather than deleting it) is the standard move when offboarding a user or suspending access pending investigation — it preserves the account's ownership records (files, cron jobs, `id` history) for review while immediately blocking new password-based logins. 🧭 **VERIFY**: locking via `passwd -l` blocks *password* authentication specifically — it does **not** by itself disable SSH key-based login (Chapter 21.2) for that account; a full account suspension needs both steps considered together.📝 **EXERCISE 8**: On a lab/VM system (never on a production box), create a test user with `useradd -m -s /bin/bash labuser`, set a password, add them to a custom group you create, and verify with `id labuser`. Inspect `/etc/passwd` and `/etc/group` before and after to see exactly what changed. Then run `last`, `lastlog`, and (with `sudo`) `lastb` on your own system, and identify at least one real entry each command shows.

---

## Chapter 9: sudo, visudo, and PAM

You now understand users, groups, and the root/UID-0 concept. This chapter covers how ordinary users are granted *controlled, limited* elevated privilege — the practical alternative to logging in as root directly.

### 9.1 Why not just use root all the time?

```
   WITHOUT sudo (bad habit):              WITH sudo (least privilege):

   you ──login as root──► everything      you ──login as YOU──► normal work,
        you do, forever, is                    unprivileged, low blast radius
        full-privilege, unlogged                     │
        per-action                                   ▼ sudo <one command>
                                              ┌───────────────────┐
                                              │ briefly elevated,  │
                                              │ LOGGED, then back  │
                                              │ to normal you      │
                                              └───────────────────┘
```

This is a **least privilege** question, one of the foundational principles of security engineering: every process and every session should run with the *minimum* privilege necessary for its task, for the shortest necessary time. Operating permanently as root means every mistake, every bug in a program you run, and every compromised piece of software you execute has *full system privilege* by default, with no barrier at all. `sudo` exists to let you stay in an unprivileged account by default and elevate deliberately, briefly, and (critically) *auditably* — every `sudo` invocation is logged (Chapter 24), whereas actions taken while directly logged in as root offer no such per-command accountability trail.

### 9.2 Using `sudo`

```
$ sudo apt update                  # run a single command with root privilege
$ sudo -i                          # start an interactive root login shell
$ sudo -u www-data whoami          # run a command AS A SPECIFIC OTHER USER (not just root)
$ sudo -l                          # list what commands YOU are permitted to run with sudo
```
By default, `sudo` caches your authentication for a short window (commonly 15 minutes) so you aren't re-prompted for a password on every single command in quick succession.

### 9.3 `/etc/sudoers` and `visudo`

Who is allowed to run what via `sudo` is defined in `/etc/sudoers` (and files under `/etc/sudoers.d/`). This file has strict syntax, and a syntax error here can be catastrophic — it can leave the *entire system* unable to grant sudo privilege to anyone, including yourself, potentially requiring recovery-mode access to fix.

This is exactly why you **never edit `/etc/sudoers` directly with a normal text editor**. Instead, use **`visudo`**:
```
$ sudo visudo
```
`visudo` opens the file in your default editor (configurable, often `vim` or `nano`) but — critically — **validates the syntax before saving**, refusing to write a broken file to disk and instead warning you and offering to re-edit or discard changes. This single safety mechanism prevents the classic "locked myself out of sudo" disaster.

A typical sudoers entry:
```
%sudo   ALL=(ALL:ALL) ALL
telos   ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx
```
Read as: `<user or %group> <hosts>=(<run as user>:<run as group>) <commands>`. The first line grants any member of the `sudo` group (`%` prefix means "group") the ability to run any command, as any user, on any host. The second line is a narrower, **least-privilege** example: user `telos` may run *only* `systemctl restart nginx`, as root, *without* being prompted for a password (`NOPASSWD`) — a common, deliberate pattern for giving a deployment or monitoring account exactly one capability, not blanket root.

🔐 **SECURITY**: Auditing `/etc/sudoers` (and `/etc/sudoers.d/*`) for overly broad grants — especially `NOPASSWD: ALL` for a low-trust account, or a command whose arguments aren't fully restricted (allowing an attacker to pass extra flags that escalate beyond the intended narrow permission) — is a standard part of any Linux hardening review.

### 9.4 PAM: Pluggable Authentication Modules

**PAM (Pluggable Authentication Modules)** is the underlying framework that Linux programs use to actually perform authentication — checking passwords, enforcing password complexity, locking accounts after failed attempts, and more — without each program (`login`, `sudo`, `sshd`, etc.) having to implement authentication logic itself. Programs call into PAM, and PAM consults a stack of configurable **modules** (defined in files under `/etc/pam.d/`) to decide whether to allow the action.

This "pluggable" design is what lets an administrator, for example, add two-factor authentication to SSH logins, enforce password complexity rules, or set up account lockout after repeated failures — all by editing PAM configuration, without modifying `sshd` or `login` themselves. You'll see `/etc/pam.d/sshd` referenced again in Chapter 21.

```
   user runs `sudo`, or SSHes in, or logs in at a console
                          │
                          ▼
              program calls into PAM, naming itself
              (checks /etc/pam.d/sudo, /etc/pam.d/sshd,
               /etc/pam.d/login — one config file per
               PAM-aware SERVICE, not one global file)
                          │
                          ▼
          PAM walks a STACK of modules for that service,
          top to bottom — each can REQUIRE, REQUISITE,
          SUFFICIENT, or merely OPTIONAL for the overall
          decision (exact keyword per line in the config):

          auth      required    pam_unix.so        (check password)
          auth      required    pam_faillock.so      (lockout logic)
          password  required    pam_pwquality.so       (complexity rules)
                          │
                          ▼
              ALLOW  or  DENY  — returned to the calling program
```

A conceptual example: `/etc/pam.d/common-password` might include a module enforcing minimum password length and complexity; `/etc/pam.d/common-auth` might include `pam_tally2` or `pam_faillock` to lock an account after N failed login attempts — a defense-in-depth complement to the network-level brute-force protection you'll build with Fail2Ban in Chapter 23 (PAM protects local/console logins and any PAM-aware service; Fail2Ban protects at the network layer by watching logs and blocking source IPs).

📝 **EXERCISE 9**: Run `sudo -l` on your lab system and read the output — understand exactly what you personally are and are not permitted to run. Open `/etc/sudoers` **using `visudo`** (never a plain editor) just to read the default structure (don't save changes unless you intend to). List the files under `/etc/pam.d/` with `ls /etc/pam.d/` and note that there's a file per PAM-aware service (`sshd`, `sudo`, `login`, etc.).

---

### 🧪 Mini-Lab: End of Part III — "The shared directory puzzle"

**Objective**: Combine permissions, ownership, users/groups, and sudo scoping into one coherent access-control scenario.

**Scenario**: Two developers, `alice` and `bob`, need a shared project directory where either can create and edit files, but outsiders on the box should have no access at all — and a monitoring account needs to restart one specific service without full root.

**Environment assumptions**: A lab VM where you have `sudo` access. Do **not** attempt this on a shared/production system.

**Tasks**:
1. Create two users, `alice` and `bob` (Chapter 8.5), and a group `devteam` containing both.
2. Create `/srv/project`, owned by `root:devteam`, and set permissions so the group can read/write/traverse it but others have no access at all — then set the **SGID bit** (Chapter 7.8) so new files created inside automatically inherit the `devteam` group.
3. As `alice` (`su - alice`), create a file inside `/srv/project`. Confirm (as yourself again) that the new file's group is `devteam` even though you didn't `chgrp` it manually.
4. Using `visudo` (never a plain editor — Chapter 9.3), add a narrow rule granting a third user `NOPASSWD` access to run *only* `systemctl restart nginx` (or any installed service) as root — nothing broader.
5. Verify with `sudo -l` as that third user that they can run exactly that one command and nothing else.

**Hints**: If step 2's permissions don't behave as expected, use `namei -l /srv/project` (previewed here, fully covered in Chapter 28) to check every directory in the path, not just the final one.

**Expected observations**: `ls -l /srv/project` should show `rwxrws---` (or similar) with the SGID `s` in the group execute position. Files `alice` creates should show group `devteam` without any manual `chgrp`.

**Common mistakes**: Setting the SGID bit but forgetting `others` still needs zero permissions for the "outsiders have no access" requirement — a permissive `o+r` left over from a default `umask` is easy to miss.

**Concepts reinforced**: Chapter 7 (permissions, SGID), Chapter 8 (users, groups), Chapter 9 (sudo, visudo, least privilege).
---

## Part IV — The Shell

## Chapter 10: The Shell, Bash Configuration, and Environment

You've been using Bash since Chapter 1 without examining it closely. Now that you understand files, permissions, and users, you can understand *why* the shell behaves the way it does and how to configure it properly.

### 10.1 Login shells vs. interactive non-login shells, and their config files

Bash reads different configuration files depending on *how* it was started, which is a constant source of confusion until you understand the categories:

- **Login shell**: started as part of logging in — e.g., SSHing into a machine, or switching user with `su -`. Reads `/etc/profile` (system-wide) and then the first of `~/.bash_profile`, `~/.bash_login`, or `~/.profile` that exists (user-specific).
- **Interactive non-login shell**: what you get opening a new terminal window/tab on a system you're already logged into. Reads `~/.bashrc`.
- **Non-interactive shell**: running a script (Chapter 12) — generally does not read startup files at all, for speed and predictability, unless the script explicitly sources one.

In practice, most distros configure `~/.bash_profile` (or `.profile`) to simply *source* (load) `~/.bashrc` too, so login shells end up picking up your `.bashrc` settings as well — but knowing the *distinction* matters because you'll eventually hit a situation (commonly: an environment variable that works in a normal terminal but "disappears" over a cron job or SSH `command=` invocation) that's only explainable once you know which files get read when.

**`~/.bashrc`** is where you customize your personal interactive shell: aliases, prompt appearance, environment variables, shell options. **`/etc/bash.bashrc`** and **`/etc/profile`** are the system-wide equivalents, affecting every user unless overridden.

### 10.2 Environment variables and `$PATH`

```
   you type:  ls

   Bash searches $PATH LEFT TO RIGHT, stops at first match:

   /usr/local/sbin : /usr/local/bin : /usr/sbin : /usr/bin : /sbin : /bin
        │                 │              │            │
        no match          no match       no match      ls FOUND HERE ──► runs /usr/bin/ls
                                                          (search stops)

   ⚠ if a WRITABLE directory sat earlier in this list, an attacker's
     fake "ls" would run INSTEAD — see Chapter 25.2
```

An **environment variable** is a named value available to a process and everything it launches (its **child processes** inherit a copy of the parent's environment — a concept that will click fully once you reach Chapter 14). Set one for your current shell with:
```
$ export MY_VAR="hello"
$ echo $MY_VAR
hello
```
`export` is what makes it available to child processes; a plain `MY_VAR="hello"` (no `export`) sets it only for the current shell, invisible to anything it launches.

**`$PATH`** is the single most operationally important environment variable in this entire book. It's a colon-separated list of directories the shell searches, **in order**, when you type a bare command name (not a path), to find the actual executable file to run:
```
$ echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```
When you type `ls`, Bash walks this list left to right, checking each directory for a file named `ls`, and runs the **first match it finds**. This is **command resolution**.

🔐 **SECURITY**: `$PATH` order is a real attack surface, often called a **PATH hijacking** or **binary planting** attack. If a directory that is *writable by a low-privileged user* appears **earlier** in `$PATH` than the legitimate system directories (or if a script/SUID binary calls another program by bare name — e.g., `system("ls")` — rather than by full path, and its effective `$PATH` can be influenced by the caller), an attacker can place a malicious file named e.g. `ls` in that earlier, writable directory. The next time a victim (potentially root, via a SUID binary or a root-run script) runs what they believe is the real `ls`, they actually execute the attacker's file instead — with the victim's privileges. This directly connects back to the SUID discussion in Chapter 7.8 and is developed further in Chapter 25. The defensive lesson: never include `.` (current directory) or any user-writable directory in root's `$PATH`, and well-written privileged scripts call binaries by their full, absolute path (`/bin/ls`, not `ls`) specifically to sidestep this entire class of bug.

Add a directory permanently by editing `~/.bashrc`:
```
export PATH="$HOME/bin:$PATH"
```
Placing `$HOME/bin` *before* `$PATH` means your personal binaries are found first — useful for legitimate custom tools, but also illustrates exactly the mechanism the attack above abuses.

### 10.3 Aliases

An **alias** is a shorthand you define for a longer command:
```
$ alias ll='ls -la'
$ alias grep='grep --color=auto'
```
Defined in `~/.bashrc` to persist across sessions. Aliases are simple text substitution done by the shell itself before execution — they don't work inside non-interactive scripts by default and don't take arguments the way a function or script would (for anything more complex than a straight substitution, write a shell function or a script instead, Chapter 12).

### 10.4 Shell history: `.bash_history`, and why it's forensically significant in both directions

Every interactive command you run in Bash is, by default, recorded — first in memory for the duration of your session, then written out to `~/.bash_history` when the shell exits cleanly (or periodically, depending on configuration). This is convenient (press `↑` to recall a previous command, or search with `Ctrl+R`) and, for a security student, worth understanding precisely rather than taking for granted.

```
$ history                    # show your CURRENT session's recorded commands, numbered
$ history | grep ssh           # search your own command history — a real, everyday use of Chapter 6.1
$ !423                           # re-run history entry number 423 (use with care — confirm it first)
$ echo $HISTSIZE                   # how many commands are kept IN MEMORY for this session
$ echo $HISTFILESIZE                 # how many commands are kept in the ON-DISK history FILE
$ echo $HISTCONTROL                    # e.g. "ignoredups" (skip immediate duplicates) or
                                          # "ignorespace" (skip commands starting with a space —
                                          # a deliberate way to keep ONE sensitive command out of history)
```

🔐 **SECURITY — this cuts both ways, and you should recognize both directions**:
- **As an investigator**: `~/.bash_history` (and the equivalent for other shells, e.g. `~/.zsh_history`) is a genuinely valuable artifact during incident response — commands an attacker ran interactively (after gaining a shell, before automating anything) often land here in plaintext, including reconnaissance commands, download attempts, and sometimes even credentials typed directly on the command line (a bad but common practice). Checking it is a standard, fast step, alongside the log sources from Chapter 24.5.
- **As the thing being investigated**: exactly because of the above, a `~/.bash_history` that's unexpectedly *short*, missing entirely, or has a suspicious gap in its timestamps (if `HISTTIMEFORMAT` is set to record them) is itself a red flag — Chapter 24.6 already named this specifically as a track-clearing indicator; you now know the exact mechanism (`unset HISTFILE`, `history -c`, or simply not letting the shell exit cleanly) an attacker would use to suppress it, which is what makes its *absence* meaningful rather than just "normal cleanliness."

**A common, deliberate technique worth knowing**: prefixing a sensitive command with a leading space (` some_command --password=x`) causes it to be skipped from history entirely if `HISTCONTROL` includes `ignorespace` — genuinely useful for keeping a one-off secret out of a persistent file, but also exactly the mechanism to look for evidence of if you suspect deliberate history evasion rather than accidental gaps.
📝 **EXERCISE 10**: Add an alias to your `~/.bashrc` for `grep --color=auto -n`, reload your shell config with `source ~/.bashrc` (this re-reads the file into your *current* shell without needing to open a new terminal), and confirm it works. Then run `echo $PATH`, and identify, directory by directory, whether any of them would be writable by a non-root user on a default system (they generally should not be).

---

## Chapter 11: Shell Expansion, Quoting, Job Control, and Signals

This chapter explains behavior that looks like "the shell being weird" until you understand the mechanism — and these mechanisms are essential before writing correct Bash scripts in Chapter 12.

### 11.1 Shell expansion: what happens before a command actually runs

Before Bash executes anything you type, it performs several passes of **expansion** — rewriting parts of your command line according to specific rules. Understanding these, in order, resolves most "why didn't that work the way I expected" confusion:

**Wildcard / glob expansion**: `*` matches any sequence of characters, `?` matches exactly one character, `[abc]` matches one character from a set (same bracket syntax as grep's basic regex, but this is a *different* mechanism — shell globbing, not regex — evaluated by the shell against actual filenames before the command ever runs).
```
$ ls *.txt        # the SHELL expands *.txt into every matching filename BEFORE ls ever sees the command
$ rm log_2024*     # deletes every file starting with log_2024
```
`ls` never sees the literal string `*.txt` — by the time `ls` runs, Bash has already replaced it with the real matching filenames. This matters because if *no* file matches, by default Bash passes the literal unmatched pattern through unchanged, which can cause confusing "No such file" errors from the *command*, not the shell.

**Variable expansion**: `$VAR` or `${VAR}` is replaced with the variable's value. The brace form `${VAR}` is needed when you must disambiguate the variable name from surrounding text, e.g. `${VAR}_backup` (without braces, `$VAR_backup` would be parsed as one variable named `VAR_backup`, almost certainly not what you meant).

**Command substitution**: `$(command)` (preferred modern syntax) or `` `command` `` (older backtick syntax) is replaced with that command's stdout output.
```
$ echo "Today is $(date)"
$ CURRENT_USER=$(whoami)
```

**Brace expansion**: `{a,b,c}` expands to multiple literal strings — useful for batch operations:
```
$ mkdir project_{docs,src,tests}    # creates three directories in one command
$ cp file.txt{,.bak}                # expands to: cp file.txt file.txt.bak
```

### 11.2 Quoting: controlling expansion

Because expansion is powerful, you need precise control over when it happens — that's what quoting is for.

- **Double quotes `"..."`** suppress *word splitting* and *glob expansion*, but **still allow** variable expansion (`$VAR`) and command substitution (`$(...)`). Use double quotes as your default whenever a value might contain spaces or special characters, especially filenames or variables in scripts.
- **Single quotes `'...'`** suppress **everything** — no variable expansion, no command substitution, no globbing. The string is entirely literal.
- **No quotes at all** exposes the full string to word splitting (breaking on whitespace into separate arguments) and glob expansion — this is why an unquoted variable containing a filename with a space, like `My Documents`, silently becomes *two* separate arguments to whatever command you're running, a very common source of subtle script bugs.

```
$ NAME="Telos"
$ echo "Hello, $NAME"     # → Hello, Telos     (double quotes: variable expands)
$ echo 'Hello, $NAME'     # → Hello, $NAME     (single quotes: fully literal)
$ echo Hello, $NAME       # → Hello, Telos     (unquoted: works here, but fragile if $NAME has spaces/special chars)
```

🔐 **SECURITY**: Unquoted variables in scripts, especially ones built from user input or filenames, are a real and common source of both bugs and actual vulnerabilities (a filename or input crafted to contain shell metacharacters can, in an unquoted context, be interpreted by the shell rather than treated as inert data — a form of command/argument injection). The professional default is: **always double-quote variable expansions** (`"$VAR"`, `"$1"`, `"$(command)"`) unless you have a specific, understood reason not to.

### 11.3 Job control

Bash lets you manage multiple running commands within one terminal session:
- `command &` — start a command in the **background**, immediately returning control of the terminal to you.
- `Ctrl+Z` — **suspend** (pause) the currently running foreground command.
- `jobs` — list background/suspended jobs in the current shell session.
- `fg %1` — bring job number 1 back to the **foreground**.
- `bg %1` — resume a suspended job in the **background**.
- `nohup command &` — start a command in the background that will **keep running even after you close the terminal / log out** ("no hangup") — without this, background jobs tied to a terminal session are normally terminated when that session ends.
- `disown` — detach a background job from the current shell so closing the shell doesn't affect it (an alternative to `nohup` for a job already started).

### 11.4 Signals

```
   kill PID           →  SIGTERM (15)  →  "please shut down cleanly"  (default, polite)
   kill -9 PID          →  SIGKILL (9)   →  "you're gone, NOW"  (cannot be caught/ignored)
   Ctrl+C                 →  SIGINT (2)    →  "please stop" (foreground process)
   Ctrl+Z                   →  SIGSTOP (19)  →  "pause" (cannot be caught/ignored)

           ALWAYS TRY SIGTERM FIRST  ──(no response)──►  THEN SIGKILL
```

A **signal** is a limited, standardized way for the kernel (or another process, or you) to notify a running process of an event — most commonly, a request to terminate, pause, or reload configuration. This directly connects to job control above and to `kill`/process management in Chapter 14.

The signals you must know:

| Signal | Number | Meaning |
|---|---|---|
| `SIGHUP` | 1 | Originally "hangup" (terminal closed); conventionally reused by many daemons today to mean "reload your configuration file without fully restarting" |
| `SIGINT` | 2 | "Interrupt" — sent when you press `Ctrl+C` in a foreground process; requests graceful termination |
| `SIGKILL` | 9 | Immediate, unconditional termination. **Cannot be caught, blocked, or ignored** by the target process — the kernel simply removes it. Use only as a last resort. |
| `SIGTERM` | 16 | The **default** and *polite* termination request — asks the process to shut down cleanly, giving it a chance to save state, close files, or clean up before exiting. This is what plain `kill` sends by default. |
| `SIGSTOP` | 20 | Pause the process (like `Ctrl+Z`'s underlying mechanism); also cannot be caught or ignored |

The crucial distinction to internalize: **`SIGTERM` asks; `SIGKILL` forces.** Always try `SIGTERM` first (`kill PID`) and reach for `SIGKILL` (`kill -9 PID`) only if the process doesn't respond — an unresponsive process killed with `SIGKILL` gets no chance to clean up, which can corrupt data it was mid-write on, or leave lock files behind.

### 11.5 Heredocs and herestrings: feeding multi-line input inline

Chapter 4.2 covered `<` for redirecting stdin from a file. A **heredoc** does something related but different: it lets you write **multiple lines of literal text directly in your command or script**, which the shell then feeds to the command's stdin as if it had come from a file — without ever creating one.

```bash
$ cat <<DELIM
This is line one.
This is line two, and $HOME still expands normally.
DELIM
```
```
   cat <<DELIM
        │
        └── "read stdin from the following lines, until you see
             a line containing EXACTLY the token DELIM"

   This is line one.        ┐
   This is line two...       ├── all of this becomes cat's STDIN
   DELIM ◄── terminator,     ┘    (the word is a CONVENTION you choose —
           not itself sent            EOF is common, but 'END', 'DONE',
           to cat                     anything works, as long as
                                       start and end match)
```
The terminator word is arbitrary — `EOF` is the overwhelmingly common convention, but any consistent token works. Two variants worth knowing:
- `<<'DELIM'` (terminator **quoted**) — disables variable/command expansion inside the block entirely, treating it as fully literal text (the heredoc equivalent of Chapter 11.2's single-quote behavior).
- `<<-DELIM` — allows the closing terminator line to be indented with **tabs** (not spaces), useful for keeping a heredoc visually indented to match surrounding script code without breaking the terminator match.

A **herestring** (`<<<`) is the same idea compressed to a single line, for when you just need to feed one string to a command's stdin without the ceremony of a full heredoc block:
```
$ wc -w <<< "how many words is this"
5
$ grep "root" <<< "$(cat /etc/passwd)"     # feed a variable's content directly as stdin
```

🔐 **SECURITY / PRACTICAL USE**: heredocs are the standard way to embed a multi-line config file, SQL query, or remote script **inline** in an automation script without a separate template file — e.g., running a whole block of commands on a remote machine in a single SSH session (Chapter 21.6) by piping a quoted heredoc into `ssh user@host`, or generating a config file with `cat <<DELIM > /etc/app/config.conf` as a readable alternative to a long chain of `echo >>` lines. As with any templated text, be careful with an **unquoted** heredoc terminator that interpolates a variable containing untrusted input — the same injection-style caution from Chapter 11.2 and Chapter 12.10 applies here too.
📝 **EXERCISE 11**: Run `sleep 300 &` to start a harmless background job. Use `jobs` to see it listed, `kill %1` to send it `SIGTERM` and confirm (via `jobs`) it stopped. Then start another `sleep 300 &`, note its PID with `jobs -l` or `ps`, and practice `kill -9 <PID>` versus plain `kill <PID>` — both will work on `sleep` since it doesn't specifically handle termination signals, but understand *why* professionals still default to trying the polite signal first on real services.

---

## Chapter 12: Bash Scripting Fundamentals

Everything from Chapters 4, 6, 10, and 11 (streams, exit codes, `grep`/`find`, `$PATH`, expansion, quoting) comes together here. Scripting is how you turn manual investigation into repeatable tooling — exactly what security automation, enumeration scripts, and monitoring tooling are built from.

### 12.1 The shebang

```
   myscript.sh:
   ┌────────────────────────┐
   │ #!/bin/bash             │ ◄── kernel reads THIS line when you `execute` the file
   │ echo "Hello, $NAME"     │      and hands the REST of the file to /bin/bash to run
   └────────────────────────┘

   $ chmod +x myscript.sh   ──►  $ ./myscript.sh
                                     │
                                     kernel sees the shebang,
                                     launches /bin/bash, gives it this file
```

Every script should begin with a **shebang** line — `#!` followed by the absolute path to the interpreter that should run the script:
```bash
#!/bin/bash
```
This isn't a comment for humans (even though `#` normally starts a comment in Bash) — it's read by the kernel itself. When you `execute` a file (Chapter 7.4's `x` permission on files) that starts with `#!`, the kernel reads that first line and hands the rest of the file to the named interpreter (here, `/bin/bash`) to actually run, rather than trying to execute it as raw machine code. This is exactly how a plain text file can be "executable" — the *interpreter* does the real execution; the file just needs the `x` permission bit and a valid shebang.

Make a script runnable, and run it:
```
$ chmod +x myscript.sh
$ ./myscript.sh
```
Note the `./` — this is *not* decorative. Recall Chapter 10's `$PATH`: bare command names are only resolved by searching `$PATH`, and your current directory is (correctly, for the security reasons discussed in 10.2) **not** normally in `$PATH`. `./myscript.sh` is an explicit relative path (Chapter 2.3), telling the shell exactly where to find the file rather than searching `$PATH` for it.

### 12.1a The full shebang catalog: every variant you'll actually encounter

The mechanic above (kernel reads the first line, hands the rest to that interpreter) is the same for every shebang — what changes is *which interpreter*, *how it's located*, and *how arguments after it are handled*. Getting this wrong is one of the most common sources of "works on my machine" script failures, so it's worth knowing the full landscape, not just `#!/bin/bash`.

**Hardcoded interpreter paths** — the most common form, and the most fragile:
```bash
#!/bin/bash          # Bash, at its conventional path
#!/bin/sh              # THE most misleading shebang in daily use — see below
#!/bin/zsh               # Zsh
#!/bin/dash                # Dash — a minimal, POSIX-focused shell, NOT Bash
#!/bin/ksh                   # Korn shell
#!/usr/bin/perl                # Perl
#!/usr/bin/python3               # Python 3, at ITS conventional path
#!/usr/bin/ruby                    # Ruby
#!/usr/bin/awk -f                    # AWK — note the REQUIRED -f flag (12.1b)
```

🔐 **SECURITY / CORRECTNESS**: `#!/bin/sh` is not a shell in its own right — it's typically a **symlink** (Chapter 3.3) to whatever the distro considers its default POSIX-ish shell. On Debian/Ubuntu, `/bin/sh` → `dash`, **not** Bash. This means a script written and tested with Bash-specific syntax (arrays, `[[ ]]`, `local`, string manipulation like `${var//search/replace}`) but shebanged `#!/bin/sh` will run under `dash` when actually executed — and either fail outright or, worse, silently behave differently — even though it may have "worked" when you tested it by typing `bash script.sh` directly (which forces Bash regardless of the shebang). 🧭 **VERIFY**: run `ls -l /bin/sh` on your own system before assuming what it points to — the target varies by distro, and some systems (older Debian, some embedded builds) have used other minimal shells there historically.

**The `env` trick — the portable form, and why it exists:**
```bash
#!/usr/bin/env bash
#!/usr/bin/env python3
#!/usr/bin/env node
```
A hardcoded path like `#!/usr/bin/python3` assumes Python 3 lives at exactly that path — true on most Linux distros, but not guaranteed (some systems, some manually-built interpreters, and virtual-environment setups put it elsewhere entirely). `#!/usr/bin/env python3` instead runs the small, near-universally-present `env` program, which does exactly what Chapter 10.2 taught you `$PATH` resolution does: searches `$PATH` for `python3` and execs whatever it finds first. This is more portable across systems — and, notably, it's *also* how a Python **virtual environment** gets picked up automatically: activating a venv prepends its own `bin/` directory to `$PATH`, so `#!/usr/bin/env python3` in an activated shell finds the venv's Python, not the system one, without the script needing to know anything about virtual environments at all.

🔐 **SECURITY**: this same portability is a double-edged sword you already have the vocabulary for — recall the `$PATH`-hijacking warning from Chapter 10.2. A script shebanged `#!/usr/bin/env python3` is exactly as vulnerable to a malicious, earlier-in-`$PATH` file named `python3` as any bare command invocation is; a hardcoded absolute path (`#!/usr/bin/python3`) sidesteps that specific risk at the cost of portability. For a privileged script (run by root, via cron or a unit file), prefer the hardcoded, fully-qualified path for exactly the reason Chapter 10.2 gave for calling binaries by full path inside privileged scripts generally.

### 12.1b Arguments on the shebang line, and the one-argument gotcha

You can pass a flag to the interpreter directly on the shebang line:
```bash
#!/bin/bash -e
#!/usr/bin/perl -w
#!/usr/bin/awk -f
```
Here's the gotcha, and it's a real, historically well-known portability trap: on Linux, the kernel parses everything after the interpreter path on the shebang line as **at most one single argument** — it does **not** word-split multiple flags the way a shell would. `#!/usr/bin/env python3 -u` does **not** run `python3 -u script.py` the way you'd expect; it tries to find and execute a program whose name is literally `python3 -u` (as one string) — which fails, since no such file exists. 🧭 **VERIFY**: this specific one-argument behavior is a Linux-kernel characteristic, not a universal shebang standard — other Unix-like kernels have historically handled multi-argument shebang lines differently, so don't assume portability here even across Unix-like systems.

The fix, on systems with a modern-enough `coreutils`, is `env`'s `-S` ("split") flag, which tells `env` itself to word-split the rest of the line into separate arguments before execing:
```bash
#!/usr/bin/env -S python3 -u
```

### 12.1c What happens with no shebang, or an invalid one

If a file has no `#!` line at all and you try to execute it directly (`./script`), the `execve()` syscall (Chapter 1.2) fails, because the kernel has no idea how to run a plain-text file as a program. What happens next depends on **what launched it**: many shells, including Bash, specifically catch that failure and — as a long-standing compatibility fallback — retry running the file through `/bin/sh` themselves, which is why a shebang-less script sometimes appears to "just work" when run as `./script` from an interactive Bash session. 🧭 **VERIFY**: don't rely on this fallback — it's shell-dependent behavior, not a kernel guarantee, and running the exact same file via `sudo ./script`, from cron, or from a different shell entirely can behave differently or fail outright. Always write an explicit shebang; never depend on a fallback you haven't verified.

An **invalid** shebang — a path that doesn't exist, isn't executable, or (12.1d) has been corrupted — produces a clear, specific error: `bash: ./script.sh: /bin/bahs: bad interpreter: No such file or directory` (note: this error names the *interpreter* path, not your script — that's your first clue it's a shebang problem, not a bug in the script's own logic).

### 12.1d Two real-world shebang bugs worth recognizing on sight

**CRLF line endings** — if a script was ever edited or saved on Windows (or by a tool defaulting to Windows line endings), its lines end in `\r\n` instead of Linux's plain `\n`. The shebang line then literally reads `#!/bin/bash\r` — the kernel tries to find an interpreter named `/bin/bash\r` (with a trailing carriage-return character baked into the path), fails, and you get exactly the "bad interpreter" error above, for a script that looks completely normal when you `cat` it. Diagnose with `file script.sh` (which will report `CRLF line terminators`) or `cat -A script.sh` (trailing `^M` before each newline is the giveaway); fix with `dos2unix script.sh` or `sed -i 's/\r$//' script.sh`.

**A leading blank line or byte-order mark (BOM)** — the shebang **must** be the literal first two bytes of the file. Some editors (particularly on Windows) can prepend a UTF-8 BOM (three invisible bytes, `EF BB BF`) before the visible text — to you, the file still looks like it starts with `#!/bin/bash`, but the kernel sees three extra bytes first and doesn't recognize the `#!` magic number at all, silently falling back to whatever mechanism 12.1c describes instead of using your intended interpreter.

```
   WHAT YOU SEE                      WHAT THE KERNEL ACTUALLY READS

   #!/bin/bash                        (BOM bytes, invisible)#!/bin/bash
   echo "hi"                          echo "hi"
   ─────────────                      ─────────────
   looks completely normal            first two bytes are NOT "#!" —
                                       shebang detection silently fails
```

### 12.1e Why SUID doesn't work on a shebang script (and shouldn't)

This connects directly back to two things you already know: SUID from Chapter 7.8, and the symlink-race/TOCTOU warning from Chapter 3.3. If you `chmod u+s` a compiled binary, running it grants the process the file owner's privileges, exactly as Chapter 7.8 described. Try the same thing on a **shebang script**, and on Linux it generally has **no effect** — the kernel silently ignores the SUID bit for scripts.

```
   COMPILED SUID BINARY:                 SUID ON A SHEBANG SCRIPT:

   kernel execs the binary               kernel opens script, reads shebang,
   DIRECTLY — one atomic step,           THEN separately execs the INTERPRETER
   owner's privilege applies             with the script's path as an argument
   cleanly                                        │
                                          TWO STEPS, with a gap between them —
                                          an attacker can swap the script file
                                          in that gap (the same TOCTOU pattern
                                          from Chapter 3.3), tricking the
                                          PRIVILEGED interpreter into running
                                          different code than was checked
```
This is a **deliberate kernel security decision**, not a bug or oversight — the race condition it prevents is real and was historically exploited before kernels started ignoring SUID on interpreted scripts. 🧭 **VERIFY** on any system you administer: don't assume — `chmod u+s` a harmless test script, own it as another user, and confirm for yourself whether your specific kernel honors or ignores it, rather than trusting this description alone (behavior has, historically, differed across Unix-like systems and kernel configurations, even though modern Linux consistently ignores it). The practical, portable takeaway either way: **never rely on SUID for privilege elevation on a script** — Chapter 9's `sudo` with a narrowly-scoped rule is the correct tool for "let this script run with elevated privilege," precisely because it doesn't depend on this fragile mechanism at all.

### 12.1f One more limit worth knowing: shebang line length

The kernel only reads a limited number of bytes of the shebang line — historically 127 bytes on Linux (defined by a kernel constant, `BINPRM_BUF_SIZE`) — and silently truncates anything beyond that. This is rarely hit in practice (shebang lines are almost always short), but it's a real, if obscure, explanation for a shebang that mysteriously "stops working" after being edited to include a long list of interpreter flags or an unusually long path. 🧭 **VERIFY**: this exact limit is a kernel-version/build detail, not a fixed universal constant — if you ever suspect you've hit it, the fix is the same either way: shorten the shebang line, typically by moving extra flags into the script body itself (e.g., `set -e` as the script's first real line instead of `#!/bin/bash -e`) rather than relying on the shebang to carry them.
### 12.2 Variables and arguments

```bash
#!/bin/bash
NAME="Telos"
echo "Hello, $NAME"

echo "Script name: $0"
echo "First argument: $1"
echo "Second argument: $2"
echo "All arguments: $@"
echo "Number of arguments: $#"
```
`$0` is the script's own name/path; `$1`, `$2`, ... are positional arguments passed on the command line; `$@` expands to all arguments (correctly, as separate quoted words, when written as `"$@"`); `$#` is the argument count. Always quote `"$@"` and individual positional parameters (`"$1"`) per the quoting discipline from Chapter 11.2.

### 12.3 Conditionals

```bash
#!/bin/bash
if [ -f "$1" ]; then
    echo "$1 is a regular file."
elif [ -d "$1" ]; then
    echo "$1 is a directory."
else
    echo "$1 does not exist or is neither a file nor directory."
fi
```
`[ ... ]` (or the more modern, more forgiving `[[ ... ]]`) is a **test** — remember from Chapter 4.4 that every command has an exit code, and `[ ]` is itself a command (historically, literally the program `/usr/bin/test`, invoked via the `[` alias) whose exit code (0 = true, nonzero = false) drives the `if`. Common test operators:

| Test | Meaning |
|---|---|
| `-f file` | file exists and is a regular file |
| `-d file` | exists and is a directory |
| `-x file` | exists and is executable |
| `-e file` | exists (any type) |
| `-z string` | string is empty |
| `-n string` | string is non-empty |
| `str1 = str2` | strings equal |
| `n1 -eq n2` | numbers equal (also `-ne`, `-lt`, `-gt`, `-le`, `-ge`) |

⚠️ Common beginner mistake: `[` needs whitespace around it and around every operator — `[$1 = "x"]` (no spaces) breaks silently or errors; `[ "$1" = "x" ]` is correct. Always quote variables inside `[ ]` too, for the same word-splitting reasons as Chapter 11.2 — an unquoted, empty `$1` can literally break the test's argument count.

### 12.4 Loops

```bash
#!/bin/bash
# Loop over a list of IPs and ping each once
for ip in 192.168.1.1 192.168.1.2 192.168.1.3; do
    if ping -c 1 -W 1 "$ip" > /dev/null 2>&1; then
        echo "$ip is UP"
    else
        echo "$ip is DOWN"
    fi
done
```
This is a real, minimal host-discovery script, built entirely from concepts already taught: `for` iterates the list; `ping -c 1` sends one probe (Chapter 19); `-W 1` caps the wait time; `> /dev/null 2>&1` (Chapter 4.2) discards both stdout and stderr since we only care about the exit code; the `if` (12.3) branches on that exit code (Chapter 4.4).

```bash
while read -r line; do
    echo "Processing: $line"
done < input.txt
```
`while read -r line; do ... done < file` is the idiomatic way to process a file **line by line** in Bash. `-r` prevents backslashes in the input from being interpreted as escape sequences (a subtle but important correctness detail); `< input.txt` (Chapter 4.2) feeds the file as stdin to the whole `while` construct.

### 12.5 Functions

```bash
log_message() {
    local level="$1"
    local message="$2"
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [$level] $message"
}

log_message "INFO" "Script started"
log_message "ERROR" "Something went wrong"
```
`local` restricts a variable's scope to inside the function, preventing it from accidentally clashing with or leaking into the rest of the script's variables — good practice in anything beyond a trivial script.

### 12.6 A realistic combined example: a simple enumeration script

```bash
#!/bin/bash
# basic_enum.sh — quick local enumeration for authorized lab/CTF use only
echo "=== Hostname and Kernel ==="
uname -a

echo "=== Current User and Groups ==="
id

echo "=== Sudo Permissions ==="
sudo -l 2>/dev/null

echo "=== SUID Binaries ==="
find / -perm -4000 -type f 2>/dev/null

echo "=== Listening Network Ports ==="
ss -tulnp 2>/dev/null

echo "=== Writable Directories in PATH ==="
echo "$PATH" | tr ':' '\n' | while read -r dir; do
    if [ -w "$dir" ]; then
        echo "WRITABLE: $dir"
    fi
done
```
Every single line of this script uses a concept already taught in this book: `uname` (Chapter 30), `id` (Chapter 8), `sudo -l` (Chapter 9), `find -perm -4000` (Chapters 6 and 7), `ss` (Chapter 19), and a `$PATH`-splitting loop that directly demonstrates the PATH-hijacking risk from Chapter 10.2 by actually checking for it. This script is deliberately close to what real enumeration scripts (like LinPEAS, in spirit if not in scale) check for — you now understand *why* each check matters, not just that it exists.

📝 **EXERCISE 12**: Type out `basic_enum.sh` yourself (don't copy-paste — typing builds muscle memory for syntax), `chmod +x` it, and run it on your lab VM. For each section of output, write one sentence explaining what a security analyst would look for and why, using what you learned in the referenced chapters.

### 12.7 `set -e`, `set -u`, `set -o pipefail` — and their real limitations

You'll frequently see scripts open with `set -e` (exit immediately if any command fails) and advice to "always add `set -e` to your scripts." This is a reasonable **default habit**, but it is not the safety net it's often presented as — understanding exactly where it does and doesn't apply will save you from scripts that either fail silently or fail in confusing places.

```
set -e            # exit immediately if a command returns non-zero...
set -u             # ...treat unset variables as an ERROR instead of empty string
set -o pipefail      # ...and make a PIPELINE fail if ANY stage fails, not just the last one
```

**Why all three together, and why `pipefail` matters specifically**: without `pipefail`, a pipeline's exit code (Chapter 4.4) is only the **last** command's — so `grep "pattern" missing_file.txt | wc -l` reports success (exit `0`, because `wc -l` succeeded and printed `0`) even though `grep` failed to find the file, silently hiding the real problem. `set -o pipefail` makes the whole pipeline fail if *any* stage does.

**Where `set -e` does NOT save you** — every one of these is a real, common surprise:
- A command inside an `if`, `while`, or `&&`/`||` condition is **exempt** — `if grep "x" file; then` will not trigger `-e` even if `grep` fails, because its exit status is being deliberately *tested*, not treated as an unconditional error.
- A command that's part of a pipeline **before the last stage** is exempt *unless* `pipefail` is also set (above).
- Functions called within conditions are exempt the same way commands are.
- `set -e` does not catch a command that "succeeds" but produces wrong output — it only reacts to a non-zero exit code, which is a much narrower guarantee than "this line did what I meant."

The practical takeaway: `set -euo pipefail` at the top of a script is a reasonable **starting default**, not a substitute for **explicit error handling** at the points that actually matter (checking a command's output, not just its exit code; validating input before using it, 12.10 below).

### 12.8 Traps and cleanup: leaving things the way you found them

A script that creates a temporary file, locks a resource, or changes system state should **clean up after itself even if it fails partway through** — including if the person running it hits `Ctrl+C` (Chapter 11.4's `SIGINT`). The **`trap`** builtin registers a command to run when a signal is received, or when the script exits for any reason:

```bash
#!/bin/bash
set -euo pipefail

TMPFILE=$(mktemp)
cleanup() {
    rm -f "$TMPFILE"
}
trap cleanup EXIT          # runs on ANY exit: normal completion, error, or signal

echo "Working with $TMPFILE..."
some_command > "$TMPFILE"
# ... more work ...
# no matter how this script ends, cleanup() removes the temp file
```
`trap cleanup EXIT` is the single most valuable line in this whole section — registering cleanup against `EXIT` (a pseudo-signal Bash fires on any script termination, not a real kernel signal) guarantees your cleanup logic runs whether the script finishes normally, hits an error under `set -e`, or is killed with `Ctrl+C`. You can also trap specific signals directly (`trap cleanup SIGINT SIGTERM`) if you need different handling for an interrupt versus normal completion.

### 12.9 Temporary files: `mktemp`, not a guessed filename

Never hand-roll a "temporary" filename like `/tmp/myscript_temp.txt` — on a multi-user system (Chapter 8.1), a predictable temp filename in a world-writable directory (`/tmp`, Chapter 2.2) is both a **race condition** and a **symlink attack** risk (Chapter 3.3's TOCTOU warning applies directly): another user or process can pre-create that exact path, and depending on what your script does with it, that can mean data corruption, a privilege issue, or an attacker reading/redirecting data your script writes.

```
$ TMPFILE=$(mktemp)              # creates a uniquely-named, securely-permissioned temp FILE, prints its path
$ TMPDIR_PATH=$(mktemp -d)         # same, but a temp DIRECTORY
```
`mktemp` creates the file **atomically** with a random, unpredictable name and restrictive permissions (owner-only by default), closing exactly the race-condition/symlink-attack gap a guessed filename opens. Combine with `trap` (12.8) so it's always cleaned up:
```bash
TMPFILE=$(mktemp)
trap 'rm -f "$TMPFILE"' EXIT
```

### 12.10 Input validation and dependency checks

A script that assumes its arguments, environment, and required tools are all present and correct will fail confusingly, or — worse — do the wrong thing silently. Two habits fix most of this:

**Check required commands exist before using them:**
```bash
require_cmd() {
    if ! command -v "$1" >/dev/null 2>&1; then
        echo "Error: required command '$1' not found. Install it and re-run." >&2
        exit 1
    fi
}
require_cmd jq
require_cmd curl
```
`command -v` (Chapter 10.2's `$PATH` resolution, used here as a check rather than an execution) reports whether a command would resolve, without running it — the standard, portable way to verify a dependency is available before your script depends on it mid-run.

**Validate arguments and input before acting on them:**
```bash
if [ "$#" -ne 2 ]; then
    echo "Usage: $0 <target_ip> <port>" >&2
    exit 1
fi

TARGET="$1"
PORT="$2"

if ! [[ "$PORT" =~ ^[0-9]+$ ]] || [ "$PORT" -lt 1 ] || [ "$PORT" -gt 65535 ]; then
    echo "Error: port must be a number between 1 and 65535" >&2
    exit 1
fi
```
This matters more than it looks in a security-tooling context specifically: a script that builds a shell command from an **unvalidated argument** (a hostname, a filename, a search pattern someone else supplies) can be manipulated into running something other than what you intended — the scripting-level version of the injection risks covered conceptually in Chapter 11.2. Validating the *shape* of input (is it a number? does it match an expected pattern?) before using it is cheap insurance.

### 12.11 Arrays: handling lists of things properly

Chapter 12.2 covered simple variables holding a single value. Bash also supports **arrays** — genuinely necessary once a script needs to hold a *list* of items (filenames, hosts, arguments) rather than one value, and far safer than the common anti-pattern of jamming a list into one space-separated string:

```bash
hosts=("192.168.1.10" "192.168.1.20" "192.168.1.30")

echo "${hosts[0]}"              # first element: 192.168.1.10
echo "${hosts[@]}"                # ALL elements, each as a SEPARATE word (safe with spaces in values)
echo "${#hosts[@]}"                 # number of elements: 3

for host in "${hosts[@]}"; do
    echo "Checking $host..."
done

hosts+=("192.168.1.40")               # append an element
```
**Why `"${hosts[@]}"` (quoted, with `@`) specifically**: this is the array equivalent of Chapter 11.2's "always double-quote `\"$@\"`" advice — `"${hosts[@]}"` expands each array element as its own properly-quoted word, correctly preserving any spaces *within* a single element. The unquoted or `*`-based forms reintroduce exactly the word-splitting bugs Chapter 11.2 warned about, just at the array level instead of the single-variable level.

### 12.12 ShellCheck: a static analyzer for the mistakes above

Every pitfall in this chapter and Chapter 11 — unquoted variables, unvalidated input, misunderstood `set -e` behavior, `[` vs `[[` mistakes — is exactly the class of bug **ShellCheck** is built to catch automatically, before you ever run the script:
```
$ shellcheck myscript.sh
```
It reports specific, numbered issues (e.g., `SC2086: Double quote to prevent globbing and word splitting`) with a plain-language explanation of each one and a link to further detail. It's available as a package on most distros (`apt install shellcheck` / equivalent, Chapter 15) and as an online tool, and many editors (including vim, via a plugin) can run it live as you type.

🔐 **SECURITY**: Running ShellCheck against any script you're about to run with elevated privilege (a `sudo`-invoked script, a root cron job, anything touching `/etc`) is a fast, genuinely high-value habit — most of the classic shell-scripting bugs that turn into real incidents (an unquoted variable expanding into multiple unintended arguments to `rm`, an unvalidated input reaching a command) are exactly what it flags. Treat a clean ShellCheck pass as a minimum bar for any script that runs unattended or with privilege, not a replacement for the reasoning in this chapter.

📝 **EXERCISE 12a**: Take the `basic_enum.sh` script from Exercise 12 and run `shellcheck` against it — note what it flags, if anything. Then deliberately introduce one of the bugs this section warned about (remove quotes around a variable that could contain a space, or use a guessed `/tmp/` filename instead of `mktemp`), re-run ShellCheck, and confirm it catches the exact problem you just introduced. *Expected observation*: ShellCheck should flag the unquoted variable with an `SC2086`-class warning. *Common mistake*: assuming a script "works" because it ran without visible errors on your test data — the bugs in this section (unquoted expansion, missing validation) often only manifest with specific inputs (filenames with spaces, unexpected argument counts) you may not have tested.

---

### 🧪 Mini-Lab: End of Part IV — "Building a defensible enumeration script"

**Objective**: Apply shell configuration, expansion/quoting discipline, and robust scripting practices to build one small, genuinely safe tool.

**Scenario**: You want a reusable script that reports basic host information for any lab box you sit down at, without breaking on edge cases or leaving temp files behind.

**Environment assumptions**: Any Linux system with Bash; ShellCheck installed if possible (`apt install shellcheck` or equivalent, Chapter 15).

**Tasks**:
1. Write `hostcheck.sh` with a correct shebang (Chapter 12.1), using `set -euo pipefail` (Chapter 12.7) at the top.
2. Use `require_cmd`-style checks (Chapter 12.10) to confirm `ss` and `id` are available before using them.
3. Use an **array** (Chapter 12.11) to hold a list of "interesting" paths to check (e.g., `/etc/passwd`, `/etc/shadow`, `/etc/sudoers`), and loop over it printing each path's permissions with `ls -l`.
4. Create a temp file with `mktemp` (Chapter 12.9) to hold your output, and register a `trap` (Chapter 12.8) to remove it on exit — but also `cat` it to the screen before exiting normally, via `tee` (Chapter 4.7).
5. Run `shellcheck hostcheck.sh` and resolve every warning it reports.

**Hints**: If `set -e` causes the script to exit somewhere confusing, re-read Chapter 12.7's list of exemptions (conditions, non-final pipeline stages) before assuming the tool is broken.

**Expected observations**: A clean ShellCheck run with zero warnings. The temp file should not exist after the script exits, whether it finished normally or you interrupted it with `Ctrl+C` partway through (test both).

**Common mistakes**: Forgetting to quote array expansions (`"${paths[@]}"`, not `${paths[@]}`) — ShellCheck will catch this, but predict it yourself first.

**Concepts reinforced**: Chapter 10 (shell environment), Chapter 11 (quoting, signals), Chapter 12 (robust scripting practices).
---

## Part V — The Running System

## Chapter 13: The Boot Process and GRUB

You now understand the kernel/user-space boundary (Chapter 1), the filesystem (Chapters 2–3), and users/permissions (Chapters 7–9) — enough to understand precisely how a Linux machine gets from "powered off" to "a login prompt, ready for a shell." This chapter is placed here, immediately before Chapter 14's treatment of processes and systemd, for a direct reason: **systemd, PID 1, and every process after it only exist because the boot process specifically arranges for the kernel to start systemd as its very first action** — this chapter explains everything that happens *before* that point, and Chapter 14 picks up exactly where this one ends.

### 13.1 Why boot is a distinct, structured problem

When a machine powers on, there is, initially, no operating system loaded anywhere in memory — only firmware (below) running directly from a chip on the motherboard. Getting from that bare state to a fully running Linux system with users able to log in requires a strict, ordered sequence of handoffs, each stage loading and transferring control to the next, more capable stage. Understanding this sequence matters for two very practical reasons: **troubleshooting** (a huge fraction of "the system won't start" problems are traceable to one specific stage failing, and knowing the sequence tells you where to look), and **security** (boot-time is a uniquely privileged moment — before the kernel, before permissions, before any of Chapter 7–9's access controls are even active — making it a high-value target for both physical-access attacks and deep persistence mechanisms).

```
  POWER ON
     │
     ▼
  ┌─────────────┐   loads & runs   ┌─────────────┐   loads kernel   ┌─────────────┐
  │  FIRMWARE   │ ───────────────► │  BOOTLOADER │ ───────────────► │   KERNEL    │
  │ BIOS / UEFI │                  │    (GRUB)   │   + initramfs    │  + initramfs│
  └─────────────┘                  └─────────────┘                  └─────────────┘
   (13.2)                           (13.3)                             │
   no OS loaded yet                 shows boot menu,                   ▼ mounts REAL
                                     reads /boot/grub/                    root filesystem
                                     grub.cfg                          │  (13.4)
                                                                        ▼
                                                                ┌─────────────┐
                                                                │  starts PID │
                                                                │ 1 = systemd │
                                                                └─────────────┘
                                                                 (13.5) → Chapter 14
                                                                 takes over from here
```

### 13.2 Stage 1: Firmware — BIOS and UEFI

The very first code that runs is **firmware** stored on a chip on the motherboard itself, independent of any disk. Two firmware standards exist:

- **BIOS** (Basic Input/Output System) — the older standard. It runs in a legacy 16-bit mode, initializes basic hardware, and then looks for a bootable disk by reading the **MBR (Master Boot Record)** — the first 512 bytes of a disk — which contains a small amount of bootloader code (not enough to do much beyond loading the *next* stage).
- **UEFI** (Unified Extensible Firmware Interface) — the modern standard, now default on essentially all current hardware. It's a far more capable pre-boot environment (it can read filesystems, run its own small programs, and support features BIOS never could) and uses the **GPT (GUID Partition Table)** disk-layout scheme rather than MBR's older, more limited one. UEFI systems boot by locating and executing an **EFI application** — a specially formatted program file — from a dedicated **EFI System Partition (ESP)**, a small FAT-formatted partition (recall Chapter 16.2's mounting concepts — the ESP is mounted, conventionally, at `/boot/efi` on a running Linux system) containing the actual bootloader executable.

🔐 **SECURITY**: UEFI introduced **Secure Boot**, a mechanism where the firmware cryptographically verifies (using the same signature-verification concept from Chapter 21.1's SSH key discussion — a chain of trust rooted in keys the firmware trusts) that each stage of the boot chain (bootloader, then kernel) is signed by a trusted authority before executing it, specifically to prevent a category of **persistent, low-level malware (bootkits/rootkits)** that infects the bootloader or firmware itself — code that would otherwise run *before* any OS-level security control (antivirus, permissions, even the kernel's own protections) has a chance to load at all. This is precisely why Secure Boot matters more than it might first appear: it closes the gap between "power on" and "the kernel is in control," which is otherwise entirely unprotected by anything you've learned so far in this book.

### 13.3 Stage 2: The bootloader — GRUB

The **bootloader**'s job is narrow but critical: locate a kernel image on disk, load it into memory, optionally load an **initramfs** (13.4 below), and transfer execution to the kernel with the right parameters. On the vast majority of Linux distributions, this bootloader is **GRUB** (GRand Unified Bootloader, specifically GRUB 2 in current use).

GRUB is what produces the **boot menu** you may have seen — a list of selectable kernel versions and boot options (including special ones, like "recovery mode," discussed in 13.6). GRUB's runtime configuration is generated into `/boot/grub/grub.cfg` — but this file is **auto-generated** and should not be hand-edited directly (any manual edit is lost the next time the config is regenerated, e.g., after a kernel update). Instead, administrators edit:

- **`/etc/default/grub`** — the primary file for common settings (default boot entry, timeout, kernel command-line parameters).
- **Scripts under `/etc/grub.d/`** — for more advanced or custom menu entries.

After editing either, regenerate the actual config GRUB reads at boot with:
```
$ sudo update-grub                      # Debian/Ubuntu-family wrapper
$ sudo grub2-mkconfig -o /boot/grub2/grub.cfg   # Red Hat-family equivalent, explicit output path
```
A typical `/etc/default/grub` entry:
```
GRUB_TIMEOUT=5
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
GRUB_DEFAULT=0
```
`GRUB_TIMEOUT` is how many seconds the boot menu waits for user input before auto-booting the default entry; `GRUB_CMDLINE_LINUX_DEFAULT` supplies **kernel command-line parameters** — options passed directly to the kernel at boot (things like which device holds the root filesystem, or boot-time debugging flags) — conceptually similar to arguments passed to any program (Chapter 12.2's `$1`, `$2` positional-argument idea, just at the kernel level rather than a shell script's).

⚠️ **DANGER**: A badly malformed `/etc/default/grub` or a failed `update-grub` run can leave a system unable to boot into any kernel at all. As with `/etc/fstab` (Chapter 16.2) and `/etc/sudoers` (Chapter 9.3), this is a file where a small syntax mistake has an outsized, sometimes system-wide-outage consequence — always run `update-grub`/`grub2-mkconfig` immediately after any manual edit and confirm it completes without errors, rather than waiting until the next reboot to discover a problem.

### 13.4 Stage 3: The kernel and the initramfs

Once GRUB hands off execution, the **Linux kernel** itself (Chapter 1.1) loads into memory and begins initializing hardware, memory management, and its own internal subsystems. Almost immediately, it needs to mount the **root filesystem** (`/`, Chapter 2.1) — but doing so often requires driver support (for the specific disk controller, for an encrypted volume, for software RAID, or for network storage) that isn't yet available, because those drivers are themselves normally stored *on* the root filesystem the kernel hasn't mounted yet. This chicken-and-egg problem is solved by the **initramfs** ("initial RAM filesystem") — a small, temporary filesystem image, loaded into memory alongside the kernel by GRUB, containing just enough drivers and tools to locate, unlock (if encrypted), and mount the *real* root filesystem. Once that's done, the kernel switches from the temporary initramfs to the real root filesystem (a step traditionally called `pivot_root`) and proceeds to the final stage.

You'll find the initramfs image itself, alongside the kernel image, under `/boot` — recall from Chapter 2.2's filesystem-hierarchy table that `/boot` is exactly where kernel and bootloader-related files live, a fact that now has its full explanation: everything GRUB needs to hand off to (the kernel image and the initramfs) has to be reachable *before* the real root filesystem is even mounted, which is precisely why it's kept in its own clearly identified location rather than buried somewhere deeper in the tree.

### 13.5 Stage 4: PID 1 and the handoff to Chapter 14

With the real root filesystem mounted, the kernel's very last act in the boot sequence is to start **exactly one** user-space process — conventionally, on modern distributions, **`/sbin/init`**, which is itself a symlink (Chapter 3.3) pointing at **`systemd`**. This is PID 1 (Chapter 13.1's process-tree concept, now traced back to its literal origin), and it is the ancestor of every other process that will ever run on the system for the remainder of its uptime. From this exact moment, everything Chapter 14 teaches — service management, unit files, targets, `systemctl` — takes over, and the boot process as described in this chapter is complete.

### 13.6 Single-user mode, rescue/emergency targets, and recovery

Sometimes you need to boot into a minimal, stripped-down state — to reset a forgotten root password, repair a broken configuration file (exactly the kind of GRUB/fstab/sudoers mistakes flagged with ⚠️ **DANGER** throughout this book), or fix a boot-blocking error. Two related mechanisms provide this, both selected either from GRUB's boot menu (13.3) or by appending a kernel parameter:

- **Single-user mode / rescue mode**: boots with most services skipped, typically dropping directly to a root shell with minimal system state active — enough to mount filesystems and edit files, not enough to expose most services or require normal authentication.
- **systemd's `rescue.target`/`emergency.target`**: the systemd-native equivalents (previewing Chapter 14's concept of systemd **targets** — named states the system can be brought to, roughly analogous to the older concept of numbered "runlevels" you may see referenced in older documentation) — `emergency.target` is the more minimal of the two, mounting only the root filesystem read-only and starting almost nothing else.

🔐 **SECURITY**: This is the single most important security fact in this entire chapter, and the reason boot-time deserves your attention as a security student specifically: **anyone with physical access to a machine's boot menu can, on a default configuration, boot into single-user/rescue mode and gain a root shell — bypassing every password, every permission (Chapter 7), every sudo rule (Chapter 9) you've learned about — without knowing any credentials at all**, because none of those access controls (which are enforced by the *fully booted* system) are active yet at this early stage. This is precisely *why* physical security ("if an attacker has physical access, assume compromise") is a foundational axiom in security engineering, and it's also exactly what a **GRUB password** (`GRUB_PASSWORD`, configurable via `grub-mkpasswd-pbkdf2` and settings in `/etc/grub.d/40_custom`) defends against — requiring authentication before GRUB will boot into an alternate/recovery entry at all, closing this specific, otherwise-wide-open gap between "power on" and "the OS's normal access controls are active." A genuinely hardened system (and this is a standard item on real hardening checklists, sitting logically alongside Appendix C's checklist in this book) sets a GRUB password specifically to protect against this exact class of physical-access attack — full-disk encryption (mentioned again below) is the complementary control that protects the *data* even if the disk itself is removed and read on another machine entirely, bypassing GRUB altogether.

📝 **EXERCISE 13a**: On a lab VM (never a production or shared system — this exercise involves booting into a root shell without a password, and you should fully control the physical/virtual hardware involved), reboot and interrupt the GRUB menu, edit a boot entry to add `single` (or select a rescue/emergency target if using a systemd-based menu entry), and confirm you land at a root prompt with no password requested. Then, back in a normal boot, set a GRUB password following your distro's documentation, reboot, and confirm that same recovery path now requires authentication before proceeding — directly observing the exact gap this section described, and the exact control that closes it.

---

## Chapter 14: Processes, systemd, and Services

You've referenced "processes" repeatedly since Chapter 1. Now the formal treatment — essential for understanding services, persistence, and incident response.

### 14.1 What a process is

A **process** is a running instance of a program: its own private memory space, its own set of open file descriptors (Chapter 4.1), its own current working directory, its own environment variables (Chapter 10.2), and a unique identifying number, the **PID (Process ID)**, assigned by the kernel.

Processes exist in a **tree**: every process (except the very first) has a **parent process**, identified by its **PPID (Parent Process ID)** — the process that created it. When your shell runs a command, the shell (Bash) is the parent, and the new command runs as its **child**. The very first process started at boot, conventionally PID 1 (historically `init`, on modern distros almost always `systemd` — see 14.3), is the ancestor of every other process on the system, directly or indirectly.

Processes are created via the `fork()` syscall (Chapter 1.2) — a process duplicates itself, and the duplicate ("child") typically then calls `exec()` to replace its own memory with a different program's code. This fork-then-exec pattern is *how* your shell launches every command you type.

```
   You type "grep pattern file.txt" and press Enter:

   ┌─────────────┐  fork()   ┌─────────────┐  exec("grep",...) ┌─────────────┐
   │    bash     │ ────────► │  bash CLONE  │ ─────────────────►│    grep     │
   │  (PID 1000) │           │ (new PID,    │   memory replaced   │ (SAME PID  │
   │             │           │  identical    │   with grep's code   │  as the    │
   │  keeps      │           │  copy of      │                       │  clone —   │
   │  running,   │           │  bash)        │                       │  exec does │
   │  waits for  │           └─────────────┘                       │  NOT create │
   │  grep to    │                                                  │  a new PID) │
   │  finish     │◄─────────────────── grep exits, bash resumes ────┴─────────────┘
   └─────────────┘

   fork()  = "clone myself into a new process"      (Chapter 1.2 syscall)
   exec()  = "replace THIS process's code in-place"   (same PID, new program)
   Together: the ONLY way a normal process creates another running program.
```

```
                          PID 1: systemd
                          (started directly by the kernel, Chapter 13.5)
                                   │
              ┌────────────────────┼────────────────────┐
              ▼                    ▼                     ▼
        sshd (daemon)         nginx (daemon)        login shell (bash)
              │                                            │
              ▼                                       ┌────┴────┐
        sshd: telos@pts/0                              ▼         ▼
        (a session, forked                          vim file   grep -r "x" .
         per connection)                        (child of      (child of
                                                  your shell)    your shell)

   Every process except PID 1 has exactly one PARENT (PPID) — trace any
   process up this tree far enough and you always reach systemd.
```

### 14.2 Inspecting processes: `ps`, `htop`, and process states

**`ps`** — snapshot of currently running processes.
```
$ ps aux
```
`aux` is a common flag combination (no dash, by long convention): `a` = show processes for all users, not just yours; `u` = display in a user-oriented format with useful columns; `x` = include processes not attached to a terminal (like background daemons).

Key columns in `ps aux` output:
| Column | Meaning |
|---|---|
| `USER` | Owning user (Chapter 8) — the identity the process runs as |
| `PID` | Process ID |
| `%CPU`, `%MEM` | Current resource usage |
| `STAT` | Process **state** (below) |
| `START` | When the process began |
| `COMMAND` | The command line, including arguments |

**Process states** (the `STAT` column), the most important ones:
- **`R`** — Running (actively executing on a CPU, or ready to).
- **`S`** — Sleeping (waiting for an event, e.g., waiting for input — the vast majority of processes at any given instant are here).
- **`D`** — Uninterruptible sleep, usually waiting on I/O (disk); a process stuck here for a long time can indicate a hardware/driver problem.
- **`Z`** — **Zombie**: the process has *finished* executing, but its parent hasn't yet collected ("reaped") its exit status via a `wait()` syscall, so the kernel keeps a minimal record (just the PID and exit code) around. A zombie uses essentially no resources and will be cleaned up once the parent reaps it (or the parent itself exits, at which point PID 1 — systemd on most modern distros, otherwise whatever init system is running — adopts and reaps it) — a large accumulation of zombies usually indicates a bug in the parent process's cleanup logic, not a security issue by itself.
- **`T`** — Stopped/suspended (e.g., via `SIGSTOP` or `Ctrl+Z`, Chapter 11.4).

**`htop`** is an interactive, full-screen, real-time alternative to `ps` — sortable columns (press `F6`), a live CPU/memory graph at the top, and the ability to send signals to a selected process directly from the interface (`F9`). It's not installed by default on every distro (`sudo apt install htop` / equivalent) but is one of the first tools worth installing on any box you'll be working on for a while, precisely because it turns "what is this system doing right now" from a series of `ps` snapshots into a live, navigable view.

🔐 **SECURITY**: `ps`/`htop` are core incident-response tools — an unusual process name, an unexpectedly high resource consumer, a process running as an unexpected user (e.g., a web server user spawning a shell), or a process whose `COMMAND` column shows a suspicious path (like something running from `/tmp`, per Chapter 2.2) are all red flags a responder looks for first.

### 14.3 systemd: the modern init system

**`systemd`** is the **init system** used by most modern major distros (Debian, Ubuntu, Fedora, RHEL, Arch) — the very first user-space process (PID 1), started directly by the kernel at boot, and the ultimate ancestor of every other process. Its job goes well beyond just "start once at boot": it manages **services** (background programs, called **daemons**, that run persistently — web servers, SSH servers, databases, etc.) throughout the system's entire uptime: starting them, restarting them if they crash, managing dependencies between them (e.g., "don't start the web server until networking is up"), and more.

A **daemon** is simply a process designed to run in the background, typically with no controlling terminal, usually started at boot and running continuously (the SSH server, `sshd`, and web servers like `nginx` or `apache2` are daemons).

```
   systemd organizes startup around UNITS (services, targets, timers, mounts...)
   linked by DEPENDENCIES — a service can require another to be up first:

        network.target  ──required by──►  sshd.service
              ▲                                 ▲
              │                                 │  (this book's earlier examples,
        NetworkManager.service                   Chapter 13.5's "systemd takes
        (or equivalent)                           over from here" now made concrete)

        multi-user.target  ◄──"WantedBy" (Chapter 14.5)── myapp.service

   A TARGET (like multi-user.target or graphical.target) is systemd's rough
   equivalent of the old "runlevel" concept — a named collection of units
   that should be active for the system to be considered "up" at that stage.
   `systemctl list-dependencies <unit>` shows this graph for any real unit
   on your system — 🧭 VERIFY by running it against sshd.service or similar.
```

### 14.4 `systemctl`: controlling services

```
$ sudo systemctl start sshd        # start a service now
$ sudo systemctl stop sshd         # stop a service now
$ sudo systemctl restart sshd      # stop then start
$ sudo systemctl reload sshd       # ask the service to reload its config WITHOUT a full restart (if it supports it — often tied to SIGHUP, Chapter 11.4)
$ sudo systemctl enable sshd       # configure the service to START AUTOMATICALLY at boot (does NOT start it now)
$ sudo systemctl disable sshd      # remove it from starting automatically at boot (does NOT stop it now)
$ systemctl status sshd            # show current state, recent log lines, and the process tree for a service
$ systemctl list-units --type=service --state=running    # list all currently running services
```

A subtlety worth internalizing precisely: `enable`/`disable` control boot-time *auto-start behavior*; `start`/`stop` control the *current running state*. They are independent — a service can be enabled but currently stopped, or running now but not enabled (so it won't come back after a reboot). Always check both when auditing what's actually exposed on a system.

`systemctl status` output includes a line like `Active: active (running) since ...` and shows the **unit file** location and recent log excerpts — a fast, single-command way to check a service's health and recent behavior.

### 14.5 Unit files

A **unit file** is a plain-text configuration file describing a service (or other manageable unit — timers, mount points, sockets) to systemd. Service unit files typically live in `/etc/systemd/system/` (local admin-created or overridden units) or `/usr/lib/systemd/system/` (package-provided defaults) and end in `.service`.
```ini
[Unit]
Description=My Custom Web Application
After=network.target

[Service]
ExecStart=/usr/bin/python3 /opt/myapp/app.py
Restart=on-failure
User=appuser
WorkingDirectory=/opt/myapp

[Install]
WantedBy=multi-user.target
```
Key fields: `After=` declares an ordering dependency (start after networking is available); `ExecStart=` is the actual command run; `Restart=on-failure` tells systemd to automatically restart the process if it exits with a nonzero code (Chapter 4.4); `User=` — critically — sets which user account the service runs as, directly applying the least-privilege principle from Chapter 9.1: a well-configured service runs as a dedicated unprivileged user (like `appuser` here, or `www-data`), never as root, unless it genuinely requires root for a specific, understood reason.

After editing or adding a unit file, you must run `sudo systemctl daemon-reload` so systemd re-reads unit definitions from disk before your changes take effect.

🔐 **SECURITY**: Unit files are a real **persistence** mechanism — both legitimate (ensuring your web app survives reboots) and, if abused by an attacker with sufficient privilege, malicious (a rogue unit file set to `enable`d will silently relaunch attacker code on every boot). Reviewing `/etc/systemd/system/` for unfamiliar unit files, and checking each service's `User=` field for unnecessary root privilege, are both standard hardening/IR steps.

### 14.6 `cron` and systemd timers: scheduled execution

**`cron`** is the traditional Linux job scheduler, running as its own daemon (`cron`/`crond`) that wakes up every minute and checks whether any scheduled job is due. Each user can have their own **crontab** (cron table), edited with:
```
$ crontab -e
```
Format (five time fields, then the command):
```
# minute  hour  day-of-month  month  day-of-week  command
30        2     *             *      *            /home/telos/backup.sh
0         *     *             *      *             /usr/bin/curl -s https://internal.example.com/heartbeat
```
`*` means "every value." The first example runs at 2:30 AM every day; the second runs at the top of every hour. System-wide cron jobs also live in `/etc/crontab` and `/etc/cron.d/`, and the conventional `/etc/cron.daily/`, `/etc/cron.hourly/`, etc. directories run everything placed inside them on that schedule.

**systemd timers** are the modern, systemd-native alternative — a `.timer` unit paired with a `.service` unit it triggers, offering more precise scheduling options and integration with systemd's logging and dependency system. You'll encounter both in the wild; cron remains extremely common due to its simplicity and universality across Unix-like systems.

🔐 **SECURITY**: Scheduled tasks (cron and systemd timers alike) are one of the **most common real-world persistence mechanisms** — an attacker with write access to any crontab, or to `/etc/cron.d/`, can plant a job that periodically re-establishes their access even if their original foothold (e.g., a web shell) is cleaned up. Reviewing all crontabs (`crontab -l` for each user, plus `/etc/crontab`, `/etc/cron.d/*`, and the `cron.{hourly,daily,weekly,monthly}` directories) and all enabled systemd timers (`systemctl list-timers`) is a standard IR and hardening checklist item.

### 14.7 Sandboxing a service directly in its unit file

Chapter 14.5 showed a basic unit file with `User=` for least-privilege (Chapter 9.1). systemd goes considerably further: a modern unit file can apply **kernel-enforced sandboxing directives** to a service — restricting its filesystem view, privilege, and kernel surface — without needing a separate container runtime (Chapter 26) at all.

```ini
[Service]
ExecStart=/usr/bin/python3 /opt/myapp/app.py
User=appuser

NoNewPrivileges=true        # this process (and anything it execs) can NEVER gain
                             # more privilege than it starts with — directly closes
                             # off SUID-based escalation paths (Chapter 7.8, 25.2)
                             # for this service specifically
ProtectSystem=strict          # mount /usr, /boot, and /etc READ-ONLY for this service
ProtectHome=true                # deny access to /home, /root, /run/user entirely
PrivateTmp=true                   # give the service its OWN /tmp, invisible to other
                                    # processes — directly mitigates the /tmp
                                    # symlink-race class of attack from Chapter 3.3
ReadWritePaths=/opt/myapp/data       # explicitly ALLOWLIST the one path it actually
                                       # needs to write to, despite ProtectSystem above
```
```
   WITHOUT sandboxing directives:        WITH the directives above:

   compromised service process           compromised service process
   can read/write anywhere ITS            can ONLY write to
   UID/permissions (Ch.7) allow           /opt/myapp/data — everything
                                            else is read-only or invisible,
                                            ENFORCED BY THE KERNEL, not just
                                            by convention or DAC permissions
```
🔐 **SECURITY**: this is genuinely important to recognize as a **distinct, additional layer** from everything else in this book's access-control story — it isn't DAC (Chapter 7), it isn't `sudo` (Chapter 9), and it isn't MAC (Chapter 27), though it's philosophically closest to MAC's "confine even a fully-authenticated process" spirit. `systemd-analyze security <unit>` scores a running service's unit file against exactly this checklist and flags directives you haven't set — a genuinely fast, practical hardening review for any service you manage, and worth running against every custom unit file you write from now on. 🧭 **VERIFY**: the full set of these directives (there are dozens beyond the four shown here — `ProtectKernelModules=`, `RestrictAddressFamilies=`, `CapabilityBoundingSet=` tying directly back to Chapter 25.3's capabilities) and their exact defaults have expanded across systemd versions — check `man systemd.exec` on your specific system rather than assuming every directive here is available on an older systemd release.📝 **EXERCISE 14**: Run `systemctl list-units --type=service --state=running` and pick three services you don't recognize; use `systemctl status <name>` and `man <name>` (if available) to figure out what each does. Create a harmless cron job (`crontab -e`, add a line that appends the date to a file in your home directory every minute) and verify with `tail -f` (Chapter 5.1) that it's actually firing. If you have a custom unit file (or create a small test one), run `systemd-analyze security <unit>` against it and read its recommendations.

---

## Chapter 15: Package Management

You now understand services and daemons — this chapter covers how the software providing them gets onto the system in the first place, and how to keep it patched (a core security responsibility).

### 15.1 Why package managers exist

Installing software by hand — downloading source, compiling, manually placing files, tracking dependencies — doesn't scale and is error-prone. A **package manager** automates fetching, installing, upgrading, and removing software, tracking **dependencies** (other packages a given package needs to function) and providing a single source of truth for what's installed and at what version.

Software comes from **repositories** — servers (maintained by the distro, or third parties you explicitly add) hosting collections of packages, cryptographically signed so your system can verify a package genuinely came from a trusted source and wasn't tampered with in transit.

### 15.2 Debian-family: `apt` and `dpkg`

```
   remote REPOSITORY  ──apt update──►  LOCAL package index (metadata only,
   (signed, trusted)                    nothing installed yet)
                                              │
                                              ▼ apt install / apt upgrade
                                        actual .deb packages downloaded
                                        and installed via dpkg
```

```
$ sudo apt update                  # refresh the LOCAL LIST of available packages/versions from repositories (does NOT install/upgrade anything itself)
$ sudo apt upgrade                 # actually upgrade all installed packages to their latest available version
$ sudo apt install nmap            # install a package (and its dependencies)
$ sudo apt remove nmap             # remove a package, keep its config files
$ sudo apt purge nmap              # remove a package AND its config files
$ sudo apt autoremove               # remove packages that were installed as dependencies but are no longer needed by anything
$ apt search wireshark              # search available packages by name/description
$ apt show nmap                     # show detailed info about a package
```
🔐 **SECURITY**: `apt update` vs `apt upgrade` is a genuinely important distinction for patch management — `update` alone changes nothing on disk except the local package *index*; you must run `upgrade` (or `install` on a specific package) to actually apply new versions, including security patches. A system that only ever runs `apt update` and never `upgrade` is not actually receiving security fixes despite "updating" regularly.

`dpkg` is the lower-level tool `apt` is built on, operating on individual `.deb` package files directly (`sudo dpkg -i package.deb`) — useful when installing a package you've downloaded manually rather than from a repository, though `apt install ./package.deb` (note the `./`, per Chapter 12.1's path-resolution logic) is now generally preferred since it also resolves dependencies, which raw `dpkg -i` does not.

### 15.3 Red Hat-family: `dnf` (and legacy `yum`)

```
$ sudo dnf check-update
$ sudo dnf update
$ sudo dnf install nmap
$ sudo dnf remove nmap
$ dnf search wireshark
$ dnf info nmap
```
`dnf` is the modern package manager for Fedora, RHEL, CentOS Stream, and derivatives; `yum` is its predecessor, still referenced in older documentation and sometimes present as an alias for `dnf` for compatibility.

### 15.4 Arch: `pacman`

```
$ sudo pacman -Syu       # sync repo index (S), then upgrade (u) everything — Arch convention is to run these together, not separately
$ sudo pacman -S nmap    # install a package
$ sudo pacman -R nmap    # remove a package
$ pacman -Ss wireshark   # search
```

### 15.5 A security-relevant caution: adding third-party repositories

Adding an external repository, or piping a downloaded script straight into a shell (`curl https://example.com/install.sh | bash` — you now fully understand every mechanism in that command: `curl` fetching, the pipe from Chapter 4.3, `bash` executing whatever text arrives, with **no** opportunity to inspect it first), means trusting whoever controls that URL/repository with the same privilege you're granting the install itself — often root, via `sudo`. Preferring official repositories, verifying package signatures, and reviewing install scripts before running them (rather than curl-pipe-bash blindly) are basic supply-chain hygiene practices increasingly relevant given real-world incidents of compromised packages and repositories.

📝 **EXERCISE 15**: Determine your distro's package family (Chapter 1.4/27), run the "refresh index" command for it, then search for and read the description of the `nmap`, `tcpdump`, and `wireshark` packages (don't necessarily install all of them) — you'll use `tcpdump` in Chapter 19.

### 15.6 Repository trust and GPG signing: why `apt update` doesn't just trust the network

Chapter 15.5 flagged the risk of adding untrusted repositories in general terms. Here's the mechanism that makes *official* repositories trustworthy in the first place, and what actually breaks if you bypass it.

```
   package repository publishes:  package.deb  +  a SIGNATURE over its metadata,
                                                    made with the repo's PRIVATE
                                                    signing key (Chapter 21.1's
                                                    key-pair concept, applied here)
                                        │
                                        ▼
   your system already has the repo's PUBLIC key, in its trusted keyring
                                        │
        apt update / dnf check-update  ▼
   package index downloaded  ──►  SIGNATURE VERIFIED against the public key
                                        │
                              valid?  ──┴──  invalid or missing?
                                │                    │
                                ▼                    ▼
                        proceed normally      apt/dnf REFUSES by default —
                                               "this repository is not signed"
```
This is precisely why apt/dnf refuse to install from an unsigned or improperly-signed repository by default: it's not bureaucracy, it's the same tamper-detection/authenticity property behind SSH host keys (Chapter 21.1) and TLS certificates, applied to software distribution — without it, anyone able to intercept or spoof the download (a compromised mirror, a hostile network) could substitute malicious packages with no way for `apt`/`dnf` to notice.

**Managing trusted keys (Debian/Ubuntu-family)**: modern versions store trusted repository keys as individual files under `/etc/apt/trusted.gpg.d/` or `/etc/apt/keyrings/` (the older, now-deprecated approach used a single shared `apt-key` keyring — you may still see `apt-key` referenced in older tutorials; 🧭 **VERIFY** which approach your distro's current documentation recommends, since this has changed across recent releases). Adding a third-party repository properly means importing *that repo's specific* public key into one of these locations — never disabling signature verification wholesale as a shortcut.

⚠️ **DANGER**: Flags like `apt install --allow-unauthenticated` or `dnf install --nogpgcheck` **disable exactly the tamper-detection described above** for that operation. They exist for specific, narrow situations (an internal/offline repository you've verified through another channel) — using them routinely to "make an error go away" defeats the entire trust model this section describes, and is a real, common way that supply-chain compromises succeed.

### 15.7 Verifying installed package integrity

Trust at install time (15.6) doesn't guarantee a file hasn't been modified **since** installation — that's a separate, ongoing question, closely related to the file-integrity concepts in Chapter 29.2.

```
$ dpkg -V openssh-server        # Debian/Ubuntu-family: verify installed files against the package database
$ rpm -V openssh-server          # Red Hat-family equivalent
```
Output lists any file whose current state (checksum, permissions, ownership) **doesn't match** what the package originally installed — an empty result means everything matches. A changed configuration file is often expected (you edited it deliberately, Chapter 20.4); a changed **binary** under `/usr/bin` or `/usr/sbin` with no legitimate explanation is a serious finding, directly connecting to the "why is a binary in the wrong state" instinct from Chapter 2.2 and the FIM concept in Chapter 29.2 — package-database verification is effectively a **built-in, free baseline** for exactly that kind of check, requiring no separate tool (AIDE/Tripwire) if you just need to check packaged files specifically.

🔐 **SECURITY**: `dpkg -V $(dpkg -l | grep ^ii | awk '{print $2}')` (or the `rpm -Va` equivalent, which checks *every* installed package at once) is a genuinely useful quick system-integrity sweep during an investigation — it won't catch anything outside the package database (a dropped file in `/tmp`, a modified script that was never part of a package), but it's a fast first pass across everything that *is* packaged.

### 15.8 Supply-chain awareness beyond the repository

Signature verification (15.6) protects the **channel** from your trusted repository to your machine — it says nothing about whether the *package itself*, as published, is trustworthy. A few realities worth holding onto as a security student, not just a checklist:

- **A properly signed package can still be malicious** if the *publisher's* account, build pipeline, or signing key was itself compromised upstream — real incidents have involved exactly this (a legitimate, signed package updated with malicious code after an attacker gained access to the maintainer's credentials or build infrastructure).
- **Third-party repositories and PPAs** extend trust to whoever controls that repository, not just to the software itself — the same caution from Chapter 15.5 applies to *every* additional repository you add, cumulatively; more trusted repositories means more parties who could, individually, push a malicious update to your system with normal-looking `apt upgrade` behavior.
- **Language-specific package managers** (`pip`, `npm`, `cargo` — outside this book's Linux-package-manager scope, but worth naming) generally have **weaker** default signing/verification guarantees than a mature Linux distro's repository system, and are an increasingly common real-world supply-chain attack surface precisely because of that gap.

🧭 **VERIFY**: before adding any third-party repository, check that it's signed at all (15.6), consider how actively and by whom it's maintained, and prefer official distro repositories or well-established, widely-audited sources whenever the software you need is available there — the convenience of one extra repository is a permanent, ongoing trust decision, not a one-time install choice.
---

## Chapter 16: Disks, Mounts, /proc, and /sys

Now that you understand processes and services generating and consuming data, this chapter covers *where that data physically lives* and how the kernel exposes live system state as virtual files.

### 16.1 Disk usage: `df` and `du`

**`df`** ("disk free") reports space usage **per mounted filesystem** (whole partitions/volumes):
```
$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        50G   32G   16G  67% /
/dev/sda2       200G  180G   10G  95% /home
```
`-h` = human-readable sizes (Chapter 2.4's `-h` convention, same idea). The `Mounted on` column is the **mount point** — introduced conceptually in Chapter 2.1, now made concrete: each row is a distinct filesystem, physically separate, attached into the single tree at that path. A `Use%` approaching 100% is an operational risk (a full disk can crash services, block logging, and in the worst case cause a total system hang) worth monitoring — and worth checking specifically on `/var` (Chapter 2.2), since runaway logs are a common cause of exactly this problem.

**`du`** ("disk usage") reports space used **by specific files/directories**, useful for finding *what* is consuming space that `df` merely tells you is consumed *somewhere*:
```
$ du -sh /var/log/*        # -s = summarize each argument to one total line, -h = human readable
$ du -sh /var/log/* | sort -rh | head    # find the biggest offenders under /var/log, largest first
```

### 16.2 Mounting and `/etc/fstab`

```
   BEFORE mount:                     AFTER  mount /dev/sdb1 /mnt:

   /                                 /
   ├── home                         ├── home
   ├── var                          ├── var
   └── mnt  (empty)                 └── mnt  ──► [ contents of /dev/sdb1
                                                     now appear HERE,
                                                     as ordinary paths ]
```

**Mounting** is the act of attaching a filesystem (a partition, a USB drive, a network share) into the directory tree at a chosen mount point, making its contents accessible as ordinary paths.
```
$ lsblk                          # list block devices (disks/partitions) and their mount points, if any
$ sudo mount /dev/sdb1 /mnt       # manually mount a device at /mnt
$ sudo umount /mnt                # unmount it (note: "umount", no 'n' after the 'u' — a very common typo)
```
**`/etc/fstab`** ("filesystem table") defines filesystems that should be mounted **automatically at boot**, so you don't have to `mount` them manually every time:
```
UUID=1234-5678  /home  ext4  defaults  0  2
```
Fields: what to mount (by device path or, more robustly, by `UUID` — a unique identifier stable across reboots even if device naming like `/dev/sda1` shifts), where to mount it, the filesystem type, mount options, dump flag, and filesystem-check order.

⚠️ **DANGER**: A syntax error in `/etc/fstab` can prevent the system from booting normally (it may drop into an emergency/recovery shell demanding a root password to fix it) — always double-check syntax, and know that `mount -a` (mounting everything currently listed in fstab) is a safe way to *test* your fstab entries without rebooting, since it will report errors immediately rather than only surfacing them at the next boot.

### 16.3 `/proc`: live kernel and process information as a virtual filesystem

Recall from Chapter 2.2 that `/proc` is a **virtual filesystem** — its contents are not stored on disk; the kernel generates them on demand, in real time, when you read them. It's the mechanism through which many of the commands you've already learned (`ps`, `htop`) actually get their information.

Every running process gets a subdirectory `/proc/<PID>/` containing files describing it:
```
$ cat /proc/1234/status       # detailed state: name, PID, PPID, UID/GID, memory usage
$ cat /proc/1234/cmdline       # the exact command line used to start it (null-byte separated)
$ ls -l /proc/1234/exe          # a symlink (Chapter 3.3) to the actual executable file on disk
$ ls -l /proc/1234/cwd          # a symlink to the process's current working directory
$ ls -l /proc/1234/fd/          # every open file descriptor (Chapter 4.1) this process currently holds
```
System-wide (not per-process) files under `/proc` include `/proc/cpuinfo`, `/proc/meminfo`, `/proc/version`, and `/proc/net/tcp` (a raw, low-level view of TCP connections — the data `ss`, covered in Chapter 19, parses and presents more readably).

🔐 **SECURITY**: `/proc/<PID>/exe` and `/proc/<PID>/cmdline` are genuinely powerful incident-response tools: `/proc/<PID>/exe` points to the *actual on-disk binary* a running process is executing, which lets you catch a process whose displayed name looks legitimate but is actually running from a suspicious path (e.g., a process named `bash` but `/proc/<PID>/exe` resolving to something under `/tmp`) — a classic evasion technique is renaming a malicious binary to look like a legitimate system process, which this check defeats. Similarly, `/proc/<PID>/fd/` reveals every file and network socket a process currently has open, useful for understanding exactly what a suspicious process is touching right now.

### 16.4 `/sys`: structured kernel/device information

**`/sys`** is a second virtual filesystem, introduced more recently than `/proc`, exposing kernel information about devices, drivers, and kernel subsystems in a more consistently structured way (organized by device/subsystem hierarchy rather than `/proc`'s more historically ad-hoc layout). You'll interact with it less directly day-to-day than `/proc`, but it's the modern, canonical place the kernel exposes hardware/driver state — e.g., `/sys/class/net/` lists network interfaces (relevant again in Chapter 18).

### 16.5 Disk encryption: LUKS and dm-crypt, briefly

Chapter 13.6 mentioned "full-disk encryption" in passing as the control that protects data even if a disk is physically removed — here's what that actually is, at the level you need to recognize and reason about it (not to become an expert in it).

**dm-crypt** is the kernel subsystem that does the actual block-level encryption/decryption, transparently, beneath the filesystem layer — the filesystem (ext4, etc., Chapter 16.2) has no idea it's sitting on encrypted storage at all. **LUKS** (Linux Unified Key Setup) is the standard on-disk *format* and key-management scheme built on top of dm-crypt — it's what actually stores the (encrypted) master key, salts, and metadata needed to unlock a volume with a passphrase, and it's what you'll see referenced in almost every real-world Linux disk-encryption setup.

```
   plaintext filesystem              you, or an app, read/write files
   (ext4, etc.)                      NORMALLY — no awareness of encryption
        │
        ▼
   dm-crypt (kernel)                 transparently encrypts/decrypts EVERY
                                      block on the way to/from disk
        │
        ▼
   LUKS header + encrypted           what's ACTUALLY on the physical disk —
   data on the physical               unreadable without the passphrase/key,
   disk/partition                      even with full physical possession of it
```

```
$ sudo cryptsetup luksDump /dev/sdb1        # inspect a LUKS volume's header/metadata (no passphrase needed for this)
$ sudo cryptsetup luksOpen /dev/sdb1 mydata   # unlock it — prompts for the passphrase, creates /dev/mapper/mydata
$ sudo mount /dev/mapper/mydata /mnt            # now MOUNT the unlocked device, exactly as Chapter 16.2 taught
$ sudo cryptsetup luksClose mydata                # lock it back up when done
```

🔐 **SECURITY**: full-disk/volume encryption via LUKS protects data specifically **at rest** — if the machine is powered off and the disk is removed or stolen, the data is unreadable without the passphrase or key. It does **not** protect data on a *running, unlocked* system — once you've `luksOpen`'d a volume and mounted it, every access control you've learned throughout this book (Chapter 7's permissions, Chapter 27's MAC) is exactly what's protecting it from that point on, same as any unencrypted disk. This distinction matters for reasoning correctly about threat models: LUKS defends against "someone has my powered-off laptop or a decommissioned drive," not against "someone has an interactive session on my already-running, already-unlocked system." 🧭 **VERIFY**: whether a given system uses LUKS at all, and how (full-disk vs. a single encrypted partition/volume), varies enormously by distro defaults and installer choices — check with `lsblk -f` (encrypted volumes typically show as `crypto_LUKS` in the filesystem-type column) rather than assuming.
📝 **EXERCISE 16**: Run `df -h` and identify your root filesystem's usage percentage. Run `du -sh /var/log/* 2>/dev/null | sort -rh | head -5` to find your five largest log sources. Find your own shell's PID with `echo $$` (a special variable holding the current shell's own PID), then explore `/proc/$$/status` and `/proc/$$/cwd` to see your own shell process reflected back through the virtual filesystem.

---

## Chapter 17: Compression and Archiving

A practical but essential skill — for transferring evidence, backups, deployment artifacts, and exfiltration/log-collection during IR work (from the defender's side).

### 17.1 Archiving vs. compression: two different problems

**Archiving** bundles multiple files/directories into a single file, preserving structure (paths, permissions, ownership) — it does **not** by itself make anything smaller. **Compression** reduces the size of data using an encoding algorithm, and can be applied to a single file or to an archive. These are separate, composable operations, though `tar` (below) is commonly used to do both in one command.

### 17.2 `tar`

```
   folder/                    tar -cvf              tar -czvf
   ├── a.txt                  (ARCHIVE only,         (archive AND
   ├── b.txt      ──────►      same total size)       gzip-compress)
   └── c.txt                        │                       │
                                     ▼                       ▼
                              archive.tar             archive.tar.gz
                              (bundled, NOT           (bundled AND
                               smaller)                 smaller)
```

**`tar`** ("tape archive," a name surviving from the era of magnetic tape backups) is the standard Linux archiving tool.
```
$ tar -cvf archive.tar folder/          # Create an archive
$ tar -xvf archive.tar                  # eXtract an archive
$ tar -tvf archive.tar                  # list (Table of) contents WITHOUT extracting — always safe to inspect first
$ tar -czvf archive.tar.gz folder/      # Create, with gzip Compression
$ tar -xzvf archive.tar.gz              # eXtract a gzip-compressed archive
$ tar -cjvf archive.tar.bz2 folder/     # Create with bzip2 compression (higher ratio, slower)
$ tar -cJvf archive.tar.xz folder/      # Create with xz compression (even higher ratio, slower still)
```
Flag meanings: `-c` create, `-x` extract, `-t` list/test, `-v` verbose (print each file as it's processed), `-f` **file** — must be followed immediately by the archive filename (this is why `-f` is conventionally placed last among the flags, right before the filename argument). `-z`/`-j`/`-J` select the compression algorithm (gzip/bzip2/xz respectively) and are what produce the familiar `.tar.gz`/`.tgz`, `.tar.bz2`, and `.tar.xz` extensions.

⚠️ **DANGER**: extracting an archive from an untrusted source can overwrite existing files at whatever paths the archive specifies, and historically, maliciously crafted archives have used `../` path traversal (Chapter 2.3) *inside* archive entry names to write files **outside** the intended extraction directory. Always inspect with `tar -tvf` first, and prefer extracting untrusted archives into an empty, dedicated directory.

### 17.3 gzip, zip, and friends

`gzip filename` compresses a *single file* in place (replacing it with `filename.gz`); `gunzip filename.gz` reverses it. `zip archive.zip file1 file2` and `unzip archive.zip` handle the more cross-platform-friendly ZIP format (common when exchanging files with Windows users) and, unlike plain `tar`+`gzip`, bundle archiving and compression into one native format rather than as two separate composed steps.

📝 **EXERCISE 17**: Create a small directory with a few files, archive and compress it with `tar -czvf`, then use `tar -tvf` to inspect the contents *without* extracting, and finally extract it into a fresh, empty directory to confirm structure and permissions were preserved.

---

### 🧪 Mini-Lab: End of Part V — "The service that won't start"

**Objective**: Combine boot/service knowledge, package management, and disk awareness into a realistic "why isn't this working" scenario — a lightweight preview of Chapter 28's full troubleshooting methodology.

**Scenario**: A service you rely on (pick something installable and harmless, e.g. `nginx` or `apache2`) has been deliberately broken, and you need to bring it back using only what Part V has taught so far.

**Environment assumptions**: A lab VM with `sudo` access where you're comfortable installing and removing a small package.

**Tasks**:
1. Install a simple service (e.g., `sudo apt install nginx`), confirm it's running with `systemctl status`, and browse to it locally with `curl localhost` to confirm it works.
2. Deliberately break it in ONE way of your choosing, without telling yourself which: fill its data directory's disk quota artificially (or simulate with `df`/`du` reasoning instead of actually filling a disk), corrupt its unit file, or `systemctl stop` and `disable` it.
3. Using only `systemctl status`, `journalctl -u <service>`, `df -h`, and `du -sh`, diagnose what's wrong — write down your reasoning *before* fixing it.
4. Fix the issue and confirm with `systemctl status` and `curl localhost` again.
5. Archive the service's log directory with `tar -czvf` (Chapter 17) before you finish, as if preserving evidence.

**Hints**: `journalctl -u <service> --since "10 min ago"` narrows the log noise to exactly the window you care about.

**Expected observations**: `systemctl status` should transition from a `failed`/`inactive` state back to `active (running)`, and `curl localhost` should succeed only after the real fix — not before.

**Common mistakes**: Fixing the *symptom* (e.g., just running `systemctl start` repeatedly) without identifying the *underlying cause*, only to have it fail again a few minutes later on some systems (e.g., a disk-space issue that keeps recurring).

**Concepts reinforced**: Chapter 13 (boot/services foundation), Chapter 14 (systemd), Chapter 15 (packages), Chapter 16 (disk usage), Chapter 17 (archiving).
---

## Part VI — Networking

## Chapter 18: Networking Fundamentals

Everything so far has been about a single machine. Now: how Linux machines talk to each other — the conceptual foundation every later networking/security chapter builds on.

### 18.1 Interfaces and addresses

A **network interface** is the kernel's abstraction for a network connection point — a physical Ethernet or Wi-Fi adapter, or a virtual one (like `lo`, the **loopback** interface, always present, representing "this machine talking to itself" at address `127.0.0.1`).

An **IP address** (this book focuses on IPv4, the still-dominant addressing scheme you'll encounter constantly, with brief IPv6 notes) identifies a device on a network — a 32-bit number conventionally written as four decimal numbers 0–255 separated by dots (**dotted-decimal notation**), e.g. `192.168.1.10`.

A **subnet mask** (often written in **CIDR notation**, e.g. `/24` appended to an address like `192.168.1.10/24`) divides an IP address into a **network portion** and a **host portion**, defining which other addresses are considered "local" (directly reachable without a router) versus "remote." `/24` means the first 24 bits (the first three of the four dotted numbers) identify the network, leaving the last 8 bits (0–255) for individual hosts — so `192.168.1.0/24` describes the network containing addresses `192.168.1.0` through `192.168.1.255`, a common home/small-office range.

Three IP ranges are reserved as **private** (non-routable on the public internet, used within local networks, per RFC 1918): `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`. Recognizing these ranges instantly tells you "this is an internal address," relevant constantly during network investigation and pentesting scoping.

### 18.2 MAC addresses

A **MAC address** (Media Access Control address) is a hardware-level identifier burned into (or, on virtual interfaces, assigned to) a network adapter, used for addressing on the local physical/link segment — distinct from an IP address, which operates at a higher conceptual layer and can change (e.g., via DHCP) without the MAC changing. Written as six colon-separated hex pairs, e.g. `00:1A:2B:3C:4D:5E`.

### 18.3 `ifconfig` vs `ip` — legacy and modern

**`ifconfig`** is the traditional tool for viewing/configuring network interfaces, part of the older `net-tools` package. It is **deprecated** on modern Linux distros — many minimal installs don't include it at all by default — in favor of:

**`ip`** (from the `iproute2` package), the modern standard:
```
$ ip addr show          # (or: ip a) — show all interfaces and their assigned IP addresses
$ ip link show           # (or: ip l) — show interfaces at the link/hardware layer (MAC addresses, up/down state)
$ ip route show           # (or: ip r) — show the routing table (18.5 below)
$ sudo ip addr add 192.168.1.50/24 dev eth0    # manually assign an IP to an interface
$ sudo ip link set eth0 up                      # bring an interface up (or 'down' to disable it)
```
Why the change from `ifconfig` to `ip`? The `ip` command has a more consistent, extensible syntax (a single tool covering addresses, links, routes, and more, via subcommands, versus `ifconfig`'s narrower, harder-to-extend design) and better support for modern networking features (multiple addresses per interface, network namespaces used heavily by containers — Chapter 26). You should learn `ip` as your default, but recognize `ifconfig` immediately when you see it in older tutorials, scripts, or legacy systems — the *concepts* it exposes (interface names, assigned addresses, up/down state) are identical; only the command syntax differs.

Example `ip addr show` output, annotated:
```
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ...
    link/ether 00:1a:2b:3c:4d:5e brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.10/24 brd 192.168.1.255 scope global eth0
```
`eth0` is the interface name; `UP` in the flags means it's administratively enabled; `link/ether` shows the MAC address; `inet 192.168.1.10/24` shows the assigned IPv4 address and its CIDR prefix (18.1).

### 18.4 Ports, sockets, TCP, and UDP

```
   ONE MACHINE, ONE IP ADDRESS (192.168.1.10) — MANY SERVICES, MANY PORTS:

   192.168.1.10
        │
        ├── :22  ──► sshd     (SSH server)
        ├── :80  ──► nginx    (HTTP web server)
        ├── :443 ──► nginx    (HTTPS web server)
        └── :3306──► mysqld   (database — often bound to 127.0.0.1 ONLY, Ch.19.4)

   A SOCKET = one specific conversation, identified by FOUR things at once:
   (source IP, source port, destination IP, destination port) + protocol

   TCP THREE-WAY HANDSHAKE (connection-oriented, reliable):

       client                          server
         │──────────── SYN ───────────►│     "I'd like to connect"
         │◄────────── SYN-ACK ─────────│     "OK, and I'd like to too"
         │──────────── ACK ────────────►│     "Confirmed — connection open"
         │                              │
         │◄══════ data flows, each packet acknowledged ══════►│

   UDP (connectionless, no handshake — just fires and hopes):

       client                          server
         │──────────── DATA ───────────►│     (no reply required, no retry
         │                              │      if lost — the application,
         │                              │      not UDP, handles that)
```

An IP address identifies a *machine*; a **port** (a number 0–65535) identifies a specific *application/service* running on that machine — this is what allows one machine to run a web server, an SSH server, and a mail server simultaneously, each reachable at the same IP but a different port. Certain low-numbered ports are conventionally reserved for well-known services (**well-known ports**, 0–1023): 22 = SSH, 80 = HTTP, 443 = HTTPS, 53 = DNS, 25 = SMTP.

A **socket** is the actual endpoint of a network communication — conceptually, the combination of an IP address, a port, and a protocol, representing one specific communication channel (e.g., "TCP, my address, port 51000, talking to their address, port 443" is one distinct socket for one specific web browsing connection). Recall from Chapter 3.1 that sockets are one of the file types Linux represents through the unified file abstraction.

Two transport protocols matter most:

- **TCP (Transmission Control Protocol)**: **connection-oriented** and **reliable** — before any data flows, both sides perform a **three-way handshake** (`SYN` → `SYN-ACK` → `ACK`) to establish a connection; every packet is acknowledged, and lost packets are automatically retransmitted; ordering is guaranteed. Used when correctness matters more than raw speed: web browsing (HTTP/HTTPS), SSH, email.
- **UDP (User Datagram Protocol)**: **connectionless** and **unreliable** — packets ("datagrams") are simply sent, with no handshake, no acknowledgment, and no guaranteed ordering or delivery. Used when speed and low overhead matter more than guaranteed delivery, or where the application handles reliability itself: DNS queries (mostly), video/voice streaming, some VPN protocols.

🔐 **SECURITY**: The TCP three-way handshake is the basis of a classic reconnaissance technique, the **SYN scan** (used by tools like `nmap`) — sending a `SYN` and observing whether a `SYN-ACK` comes back (port open), a `RST` comes back (port closed), or nothing comes back (likely filtered by a firewall) — without ever completing the handshake, making it faster and historically stealthier than a full connection attempt. Understanding the handshake is what makes port-scan results (and firewall log entries showing half-open connections) interpretable rather than mysterious.

### 18.5 Routing

**Routing** is how a packet gets from your machine to a destination that isn't on your local network segment — via a **router** (also called a **gateway**), a device that forwards packets between networks. Your machine's **routing table** defines, for any destination, which gateway to send packets through (or whether the destination is local and needs no gateway at all).
```
$ ip route show
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.10
```
The `default` route (also called the **default gateway**) is where packets go when no more specific route matches — for a typical home/office machine, this is the router providing internet access. The second line says: for the local subnet, no gateway is needed at all — the kernel sends directly since those addresses are on the same physical/link segment (recall CIDR from 18.1: this is precisely what the subnet mask is *for*, letting the kernel determine "local vs. needs a gateway" without a lookup).

### 18.6 DNS

**DNS (Domain Name System)** translates human-readable domain names (`example.com`) into IP addresses, since that's what's actually needed for routing (18.5). It works as a distributed, hierarchical lookup: your machine is configured (typically via `/etc/resolv.conf`, though modern distros often manage this dynamically via `systemd-resolved` or NetworkManager) with one or more **DNS resolvers/servers** to query.

🔐 **SECURITY**: DNS is a common target and tool in both attack and defense: **DNS exfiltration** hides stolen data inside seemingly-normal DNS queries to evade network monitoring that watches other protocols more closely; **DNS spoofing/cache poisoning** attacks try to make a resolver return a malicious IP for a legitimate domain; and defenders commonly monitor DNS query logs for connections to known-malicious domains as an early indicator of compromise, since malware frequently uses DNS for command-and-control lookups even when other traffic is encrypted.

📝 **EXERCISE 18**: Run `ip addr show` and identify your machine's own IP address, its CIDR prefix, and which range from 18.1 it falls into (private or not). Run `ip route show` and identify your default gateway. If you have two machines on the same local network, try pinging one from the other by IP (formally covered next chapter) — you should already understand *why* it works based on this chapter alone.

### 18.7 ARP and the neighbor table: how a local delivery actually happens

Chapter 18.1–18.2 separated IP addresses (logical, routable) from MAC addresses (hardware, link-local). But when your machine actually sends a packet to another host on the **same local network segment**, it has to wrap that packet in an Ethernet frame addressed to a specific **MAC address** — and it usually only knows the destination's *IP* address. **ARP (Address Resolution Protocol)** is what bridges this gap on IPv4 networks:

```
  Your machine wants to reach 192.168.1.50 (same subnet, no gateway needed):

  1. "Who has 192.168.1.50? Tell 192.168.1.10"   ──► broadcast to EVERYONE
                                                       on the local segment

  2. "192.168.1.50 is at aa:bb:cc:dd:ee:ff"       ◄── only 192.168.1.50 replies

  3. Kernel CACHES this IP→MAC mapping in the NEIGHBOR TABLE
     (the modern name; you'll also see it called the "ARP table" or "ARP cache" —
      same thing, `arp` is the legacy tool name, `ip neigh` is the current one)
```
```
$ ip neigh show
192.168.1.1 dev eth0 lladdr aa:bb:cc:00:00:01 REACHABLE
192.168.1.50 dev eth0 lladdr aa:bb:cc:dd:ee:ff STALE
```
🧭 **VERIFY**: entries age out and re-resolve automatically; a `STALE` or missing entry for a host you expect to be up is not necessarily a problem — try `ping` (Chapter 19.1) first, which will trigger fresh ARP resolution as a side effect, then re-check `ip neigh show`.

🔐 **SECURITY**: ARP has no authentication built in — anything on the local segment can claim to own any IP address. **ARP spoofing** (a host sending unsolicited "I am 192.168.1.1" replies) is a classic local-network attack used for man-in-the-middle positioning; on the defensive side, an admin investigating a suspected local MITM checks `ip neigh show` for **duplicate or unexpectedly-changing MAC addresses** claiming the same IP (e.g., the gateway's MAC suddenly changing with no corresponding hardware change) as a concrete indicator.

### 18.8 The DNS resolution chain, in depth

Chapter 18.6 introduced DNS as "translates names to IPs." In practice, a single name lookup on a Linux machine passes through **several configurable layers in a defined order**, and knowing that order is what lets you actually troubleshoot a "wrong IP" or "can't resolve" problem instead of guessing.

```
   application asks: "what is example.com?"
            │
            ▼
   /etc/nsswitch.conf   ──► defines the ORDER of sources to check
   (line: "hosts: files dns")     (this exact line varies by distro/config —
            │                      🧭 VERIFY: cat /etc/nsswitch.conf on your system)
            ▼
   1. /etc/hosts   ──► static, manual IP↔name entries, checked FIRST by default
      (a line here for example.com SHORT-CIRCUITS everything below it —
       classic troubleshooting trap: "why is DNS not working" when the
       real answer is a stale /etc/hosts entry)
            │  (no match)
            ▼
   2. DNS resolver  ──► either queries a server DIRECTLY per /etc/resolv.conf,
                          OR hands off to a local resolver DAEMON — which one
                          depends on your system (below)
```

**`/etc/hosts`** — a plain-text file mapping hostnames directly to IP addresses, checked before any network DNS query on most default configurations:
```
127.0.0.1       localhost
192.168.1.20    internal-server.lab
```
Adding a line here is a legitimate way to override DNS for testing (e.g., pointing a hostname at a lab server before real DNS records exist) — and, on the defensive side, a **modified `/etc/hosts` file is a known, simple persistence/redirection technique**: malware or an attacker with write access can silently redirect a legitimate hostname (a banking domain, an update server, a security vendor's domain) to a malicious IP, entirely bypassing DNS. Checking `/etc/hosts` for unexpected entries is a standard, fast IR step (Chapter 24.5).

**`/etc/resolv.conf`** — traditionally, the file listing which DNS server(s) to actually query and in what order:
```
nameserver 8.8.8.8
nameserver 1.1.1.1
search lab.internal
```
🧭 **VERIFY — this file is frequently NOT hand-edited on modern systems**, and its content can be misleading if you don't know what's managing it:
- On many current distros, `/etc/resolv.conf` is a **symlink** (Chapter 3.3) managed by **`systemd-resolved`**, pointing at `127.0.0.53` or `127.0.0.1` — a **local stub resolver** running on the machine itself, which then does the real upstream querying, caching, and (optionally) DNSSEC validation. Check with `resolvectl status` (or the older `systemd-resolve --status`) to see the *actual* upstream servers in use, since `/etc/resolv.conf` alone may just show the local stub.
- On systems using **NetworkManager**, resolver configuration is often generated dynamically per active connection and written into `/etc/resolv.conf` (or handed to `systemd-resolved`) automatically — hand-editing it may be **overwritten** the next time the network connection changes.
- On simpler/server/minimal systems, `/etc/resolv.conf` may genuinely be the direct, static configuration — no intermediate daemon at all.

```
   THREE POSSIBLE ARCHITECTURES YOU MAY FIND — check before assuming:

   A) direct:       app ──► /etc/resolv.conf's servers ──► internet
   B) systemd-resolved:  app ──► 127.0.0.53 (stub) ──► systemd-resolved
                                                          ──► real upstream servers
                                                          (resolvectl status to see them)
   C) NetworkManager-managed: NM writes/regenerates resolv.conf (or feeds
      systemd-resolved) per active connection — hand-edits may not persist
```

🧭 **VERIFY workflow for "DNS isn't working"**:
```
$ cat /etc/nsswitch.conf | grep hosts        # confirm the lookup order
$ cat /etc/hosts                              # rule out a static override
$ resolvectl status 2>/dev/null || cat /etc/resolv.conf   # find the REAL upstream server(s)
$ dig example.com                              # does a direct query work at all? (Chapter 19.3)
$ dig @8.8.8.8 example.com                       # bypass your configured resolver entirely — isolates whether the PROBLEM is your resolver config or the network path
```

### 18.9 A brief note on IPv6

Every address discussed so far has been **IPv4** (32-bit, dotted-decimal). **IPv6** is the newer addressing scheme, using 128-bit addresses written in hexadecimal groups separated by colons, e.g. `2001:0db8:0000:0000:0000:ff00:0042:8329` — commonly abbreviated by dropping leading zeros and collapsing one run of consecutive all-zero groups with `::` (e.g., `2001:db8::ff00:42:8329`). Most current Linux systems run **dual-stack** — both IPv4 and IPv6 simultaneously — and the tools in this book generally support both directly: `ip -6 addr show` (IPv6-only view), `ping6` or `ping -6`, `ss -6`.

A few IPv6-specific things worth recognizing on sight:
- `::1` is IPv6's loopback address — the equivalent of IPv4's `127.0.0.1`.
- `fe80::/10` addresses are **link-local** — automatically assigned, valid only on the local segment, never routed — roughly analogous in *scope* (not mechanism) to the private-range idea from Chapter 18.1.
- IPv6 has no broadcast; ARP's role (18.7) is filled by **NDP (Neighbor Discovery Protocol)** instead — conceptually the same job (resolving an IP to a link-layer address), different protocol.

🧭 **VERIFY**: don't assume IPv6 is absent just because you haven't configured it — run `ip -6 addr show` and `ss -6 -tulnp` on any system you're assessing; a service unintentionally listening on an IPv6 wildcard address (18.10) while you've only firewalled IPv4 is a real, easy-to-miss exposure.

### 18.10 Wildcard binding and verifying what's actually exposed

Chapter 19.4 will show `ss -tulnp` output like `0.0.0.0:22` and explain that as "every interface." Made precise: `0.0.0.0` is IPv4's **wildcard address** — telling the kernel "accept connections arriving on *any* of this machine's IPv4 addresses/interfaces," not a real, individually-addressable host. Its IPv6 equivalent is `:::` (or written as `[::]`) — the IPv6 wildcard, which on many systems' default configuration **also accepts incoming IPv4 connections** unless the service or the kernel is explicitly configured otherwise (a dual-stack socket behavior, controlled by the `IPV6_V6ONLY` socket option — most services leave this at the system default, and that default itself is distro/kernel-configurable via `net.ipv6.bindv6only`). The practical consequence: a service you believe is "only listening on IPv6" may still be reachable over IPv4 — **verify, don't assume**.

```
     0.0.0.0:22        =  every IPv4 interface/address on this machine
     127.0.0.1:3306    =  loopback ONLY — this machine, IPv4, nothing else
     [::]:22             =  every IPv6 interface — and possibly IPv4 too,
                            depending on bindv6only (verify per-service)
     [::1]:3306           =  loopback ONLY — this machine, IPv6, nothing else
```

🧭 **VERIFY — after any change that's supposed to restrict or expose a service** (editing a config's `listen` / `bind` directive, changing a firewall rule, Chapter 22), don't trust the config file alone — **re-run `ss -tulnp` and firewall status and confirm the actual runtime state matches what you intended**. A service can silently ignore a bind-address change until restarted; a firewall rule can be added to the wrong chain or table. Verification after the fact — not just making the change — is the habit that catches both.

---

## Chapter 19: Network Investigation and Discovery

You now understand networking concepts abstractly. This chapter is the toolkit for *observing* what's actually happening — arguably the highest-value practical chapter in this book for day-to-day security work.

### 19.1 `ping`: basic reachability

**`ping`** sends **ICMP** (Internet Control Message Protocol — a protocol specifically for diagnostic/control messages, separate from TCP/UDP) "echo request" packets to a target and waits for "echo reply" responses, reporting round-trip time.
```
$ ping -c 4 8.8.8.8       # -c 4 = send exactly 4 packets, then stop (omitting -c pings forever until Ctrl+C)
```
Interpreting output: `64 bytes from 8.8.8.8: icmp_seq=1 ttl=115 time=12.3 ms` — `icmp_seq` is a sequence number (gaps indicate packet loss); `ttl` (**Time To Live**) is a hop-count field decremented by every router a packet passes through, giving a rough (not precise) hint at network distance; `time` is round-trip latency. No response at all can mean the host is down, **or** that the host/a firewall in between is deliberately configured to not respond to ICMP (a common hardening practice) — `ping` failing does **not** reliably prove a host is offline, an important nuance for both troubleshooting and reconnaissance.

### 19.2 `traceroute`: mapping the path

**`traceroute`** reveals the sequence of routers (**hops**) a packet passes through to reach a destination, by cleverly exploiting the TTL field from 19.1: it sends packets with TTL=1, then TTL=2, then TTL=3, etc.; each router that receives a packet whose TTL just expired sends back an ICMP "time exceeded" message *identifying itself*, letting `traceroute` reconstruct the path one hop at a time.
```
$ traceroute example.com
```
🔐 **SECURITY**: Useful for diagnosing routing problems, understanding network topology during authorized assessments, and — defensively — sometimes reveals internal network structure if not properly filtered at network boundaries, which is one reason many organizations block or rate-limit the ICMP/UDP traffic traceroute depends on at their perimeter.

### 19.3 `dig` and `nslookup`: querying DNS directly

**`dig`** is the modern, detailed DNS query tool:
```
$ dig example.com                  # standard A record (IPv4 address) lookup
$ dig example.com MX                # mail server records
$ dig -x 8.8.8.8                    # REVERSE lookup: IP → hostname
$ dig @1.1.1.1 example.com          # query a SPECIFIC DNS server directly, bypassing your configured default
```
`dig`'s default output includes a detailed `ANSWER SECTION` and timing/server info — genuinely useful for troubleshooting DNS issues and for reconnaissance (mapping an organization's mail servers, subdomains via records, etc., within authorized scope).

**`nslookup`** is an older, simpler, more interactive alternative — still present on many systems (including Windows, making it useful cross-platform knowledge) but generally considered legacy in favor of `dig` on Linux for anything beyond a quick lookup.

### 19.4 `netstat` vs `ss`: connections and listening ports

```
   $ ss -tulnp

   tcp  LISTEN  0.0.0.0:22     sshd    ◄── bound to EVERY interface — reachable
                                            from the network
   tcp  LISTEN  127.0.0.1:3306 mysqld  ◄── bound to LOOPBACK only — reachable
                                            ONLY from this same machine

        0.0.0.0  = "everywhere"          127.0.0.1 = "only me"
```

**`netstat`** is the traditional tool for viewing network connections and listening ports — like `ifconfig`, it's part of the older `net-tools` package and is **deprecated**/often absent by default on modern distros.

**`ss`** ("socket statistics") is the modern replacement, faster (it reads directly from kernel data structures rather than parsing `/proc/net/tcp` line by line the way `netstat` historically did) and is what you should default to:
```
$ ss -tulnp
```
Flags: `-t` = TCP, `-u` = UDP, `-l` = listening sockets only (i.e., services *waiting for* connections, not active ones), `-n` = show numeric ports/addresses instead of resolving service names (faster, and avoids DNS lookups that can hang), `-p` = show the **process** owning each socket (requires root/sudo for processes you don't own).

Annotated example output:
```
Netid  State   Local Address:Port   Peer Address:Port  Process
tcp    LISTEN  0.0.0.0:22           0.0.0.0:*           users:(("sshd",pid=812,fd=3))
tcp    LISTEN  127.0.0.1:3306       0.0.0.0:*           users:(("mysqld",pid=1050,fd=21))
```
This is exactly the output a security analyst reads to answer the questions this book promised you'd learn to ask. Line by line:

- **Line 1**: SSH (port 22) listening on `0.0.0.0` — meaning **every** network interface, so it's reachable from anywhere that can route to this machine, not just localhost. Owned by process `sshd`, PID 812.
- **Line 2**: MySQL (port 3306) listening on `127.0.0.1` **only** — the loopback interface from Chapter 18.1 — meaning it's reachable **only from this same machine**, not from the network at all, regardless of firewall rules. This is a deliberate and common hardening pattern for services (like a database) that should only ever be accessed by other software on the same box.

The analyst's mental checklist, exactly as promised in Chapter 0: *what service owns this port* (the `Process` column tells you directly); *should it be exposed* (does a database really need to be reachable from `0.0.0.0`, or should it be `127.0.0.1`-only like line 2?); *which interface is it bound to* (`0.0.0.0` = everywhere, a specific IP = one interface only, `127.0.0.1` = local-only); *is this expected* (cross-reference against `systemctl list-units` from Chapter 14.4 — do you know why each listening service exists?); *how does this fit the bigger picture* (an unexpected listener on an unusual high port is a classic backdoor/reverse-shell indicator).

### 19.5 `curl`: making HTTP(S) requests from the command line

**`curl`** ("Client URL") sends requests to (usually) web servers and prints or saves the response — used constantly for testing web services, downloading files, interacting with APIs, and probing HTTP behavior during security testing.
```
$ curl https://example.com                      # GET request, print response body to stdout
$ curl -I https://example.com                     # HEAD request: headers only, no body — fast way to check status/server info
$ curl -o output.html https://example.com          # save response body to a file instead of printing
$ curl -X POST -d "user=admin&pass=test" https://example.com/login   # send a POST request with form data
$ curl -H "Authorization: Bearer TOKEN123" https://api.example.com/data   # send a custom header
$ curl -v https://example.com                     # verbose: show the full request AND response, including headers and the TLS handshake
```
`-I` output looks like:
```
HTTP/1.1 200 OK
Server: nginx/1.18.0
Content-Type: text/html
```
The `Server` header here is itself a small piece of reconnaissance — it identifies the web server software and sometimes its version, information a security assessor collects as part of enumeration (and something hardening guides commonly recommend suppressing or genericizing, precisely to deny attackers this easy fingerprinting).

### 19.6 `tcpdump`: packet capture

**`tcpdump`** captures and displays network traffic at the packet level, in real time — the lowest-level, most granular network visibility tool covered in this book.
```
$ sudo tcpdump -i eth0                                # capture on a specific interface
$ sudo tcpdump -i eth0 port 80                          # filter: only traffic on port 80
$ sudo tcpdump -i eth0 host 192.168.1.50                # filter: only traffic to/from a specific host
$ sudo tcpdump -i eth0 -w capture.pcap                   # write raw capture to a file for later analysis (e.g., in Wireshark)
$ sudo tcpdump -i eth0 -nn -c 20                          # -nn: don't resolve hostnames/ports (faster, avoids DNS noise); -c 20: capture exactly 20 packets then stop
```
Requires root (or the `CAP_NET_RAW` capability — Chapter 25.3) because reading raw network traffic off an interface is inherently privileged — any user able to do so could eavesdrop on other users' network traffic on a shared segment.

🔐 **SECURITY**: `tcpdump` is foundational for network-level incident response and troubleshooting — confirming whether traffic you expect is actually leaving/arriving at an interface, capturing evidence of an active attack for later analysis, or verifying that an application is (or isn't) using encryption as expected. The `.pcap` files it produces are a standard format most other network analysis tools (Wireshark being the best-known GUI counterpart) can open directly.

### 19.7 `lsof`: listing open files (including network sockets)

**`lsof`** ("list open files") shows every open file — and recall from Chapter 3.1 that sockets *are* a file type — held by every process. It's a more general tool than `ss`, letting you go in either direction: from a file to the process holding it open, or filtered specifically to network activity:
```
$ lsof -i :22                     # what process has port 22 open?
$ lsof -i TCP -sTCP:ESTABLISHED    # list all currently established TCP connections
$ sudo lsof -u www-data            # every file (including sockets, regular files, libraries) open by a specific user's processes
$ lsof /var/log/auth.log            # which process(es) currently have this specific file open?
```
🔐 **SECURITY**: `lsof /path/to/file` is a genuinely useful IR technique when you find a suspicious file and want to know if anything is actively using it right now; `lsof -i` overlaps with `ss`'s use case but is often preferred when you want to pivot from "this user" or "this process" to "what network/file activity are they involved in," rather than starting from the port.

### 19.8 `nc` (netcat): the TCP/IP "Swiss Army knife"

Every tool so far in this chapter does one specific investigative job. **`nc`** (netcat) is different — it's a general-purpose tool for reading and writing raw data over TCP or UDP connections, useful for quick connectivity tests, simple file transfers, and banner grabbing, in situations where a purpose-built tool would be overkill.

```
$ nc -zv 192.168.1.10 22          # -z = "zero-I/O" scan mode (just test if the port is open,
                                     don't send data), -v = verbose — a lightweight single-port
                                     alternative to a full nmap scan (Appendix E) when you just
                                     need to answer one yes/no reachability question
$ nc 192.168.1.10 80                # connect interactively — type an HTTP request BY HAND and
                                       watch the raw response, useful for understanding exactly
                                       what curl (19.5) is doing underneath its convenience layer
$ nc -l -p 4444                       # LISTEN on a port — turns your machine into a simple
                                         TCP endpoint other tools/hosts can connect to
```
```
   BANNER GRABBING — connecting to a service and reading whatever
   it announces about itself, unprompted, on connection:

   $ nc -v mailserver.example.com 25
   Connection to mailserver.example.com 25 port [tcp/smtp] succeeded!
   220 mail.example.com ESMTP Postfix                ◄── the SERVER volunteered
                                                          this — software name/version,
                                                          often more than intended
```
🔐 **SECURITY**: banner grabbing (above) is a real, basic reconnaissance technique — many services announce their software and version on connection, unprompted, which is exactly the kind of information Chapter 19.5 flagged for HTTP's `Server` header; `nc` lets you see the same idea across *any* TCP service, not just web servers. On the defensive side, `nc -l` is worth recognizing because it's genuinely dual-use: the same "listen on a port and pipe data" capability that makes it a handy quick-testing tool is also a common building block in unauthorized reverse-shell setups — its presence and use on a system you're investigating (check `ss -tulnp`, Chapter 19.4, for an unexpected `nc` process bound to a listening port) is worth treating as a real finding, not background noise.
📝 **EXERCISE 19**: Run `ss -tulnp` (with `sudo` for full process visibility) on your own lab machine and, for **every** listening line, answer the analyst's checklist from 19.4 in writing. Then run `curl -I` against a website of your choice and identify the `Server` header if present. If you have `tcpdump` installed, capture 10 packets on your primary interface (`sudo tcpdump -i <iface> -c 10 -nn`) and identify at least one TCP and one UDP packet in the output.

---

## Chapter 20: Tor and Proxychains

You now understand IP addressing, routing, and how to observe network activity — which is exactly the context needed to understand what anonymization tools are actually doing underneath.

### 20.1 The problem: your IP address identifies you

Every connection you make normally reveals your public IP address to the destination (and to everything routing between you), which can be tied back to your ISP account, approximate geographic location, and — combined with logs — your identity. **Tor** and **proxy chaining** are two related approaches to breaking that direct link, each with very different mechanisms and guarantees.

### 20.2 Tor

```
   YOU ──►[ GUARD relay ]──►[ MIDDLE relay ]──►[ EXIT relay ]──► destination
           sees YOUR IP,      sees NEITHER       sees the         sees the
           not destination    IP nor dest        destination,     EXIT's IP,
                                                   not YOUR IP      not yours

   Each relay peels off exactly ONE layer of encryption — "onion routing."
   No single relay ever knows BOTH who you are AND where you're going.
```

**Tor** ("The Onion Router") routes your traffic through (by default) **three** volunteer-run relays before it reaches its destination, using **layered encryption** ("onion routing"): your traffic is wrapped in multiple encryption layers, one per relay, and each relay can only decrypt (peel off) exactly one layer — learning only the *previous* and *next* hop, never the full path, and never both "who you are" and "what you're accessing" simultaneously. The three-relay structure specifically is: an **entry/guard relay** (which sees your real IP, but not your destination or traffic content), a **middle relay** (sees neither your IP nor your destination — purely relays between the other two), and an **exit relay** (which sees your destination and, for unencrypted traffic, its content, but not your real IP).

Using Tor:
```
$ sudo apt install tor
$ sudo systemctl start tor         # starts a local SOCKS proxy, by default on 127.0.0.1:9050 (Chapter 18.1/18.4 concepts directly apply here — a LOCAL, loopback-bound service)
```
The **Tor Browser** is the recommended way to actually browse via Tor for most purposes — it bundles Tor with a hardened, specifically-configured browser to avoid common deanonymization mistakes (like browser fingerprinting or accidentally leaking DNS requests outside the Tor circuit) that using vanilla Tor routing alone doesn't protect against.

🔐 **SECURITY**: Tor provides genuine, strong anonymity properties for the specific threat model it's designed for, but it is not magic: the **exit relay** sees unencrypted traffic in plaintext (always use HTTPS on top of Tor for anything sensitive — the same TLS you'd want anyway), traffic **timing/correlation attacks** by a sufficiently resourced adversary observing both ends remain a theoretical and sometimes practical concern, and application-level mistakes (logging into a personal account, leaking identifying info in application content) defeat network-level anonymity entirely regardless of how well Tor itself works.

### 20.3 Proxychains

**Proxychains** is different in purpose: rather than providing Tor's specific anonymity network, it's a tool that forces the network traffic of *arbitrary command-line programs that don't natively support proxies* through one or more configured **proxy servers** (SOCKS4, SOCKS5, or HTTP proxies) — including, commonly, routing a tool through Tor's local SOCKS proxy from 20.2.

Configuration lives in `/etc/proxychains.conf` (or `/etc/proxychains4.conf`), listing the proxy chain:
```
[ProxyList]
socks5  127.0.0.1  9050
```
Usage: prefix any command with `proxychains`:
```
$ proxychains curl https://example.com
$ proxychains nmap -sT -p 80,443 example.com
```
This forces that specific command's connections through the configured proxy chain (here, Tor's local SOCKS proxy) — useful in authorized penetration-testing contexts for routing tool traffic through Tor or through a chain of pivot proxies, and for tools (many older or specialized security tools) that have no built-in `--proxy` option of their own.

🔐 **SECURITY**: The `dynamic_chain` vs. `strict_chain` config option matters operationally — `strict_chain` requires every listed proxy in the chain to be reachable and working, failing closed if any hop is down (safer — you know for certain your traffic went through the full intended chain, or didn't go at all); `dynamic_chain` skips dead proxies and continues with whatever's still up, which can silently reduce your intended anonymity/pivot chain without obvious warning. For any use case where the chain's integrity actually matters, `strict_chain` is the safer, more predictable default.

📝 **EXERCISE 20**: On a lab system, install Tor, start the service, and confirm the local SOCKS proxy is listening with a tool you already know: `ss -tulnp | grep 9050` (Chapters 6.1 and 20.4 combined). If comfortable, install `proxychains`, configure it to point at that local Tor SOCKS proxy, and run `proxychains curl https://check.torproject.org` — a page specifically designed to tell you whether your connection is arriving via the Tor network.

---

### 🧪 Mini-Lab: End of Part VI — "Fingerprint your own network stack"

**Objective**: Combine networking fundamentals with the investigation toolkit to build a complete, verified picture of exactly how your lab machine reaches the network — including where DNS answers are actually coming from.

**Scenario**: You're handed an unfamiliar lab VM and asked to document its network configuration before doing anything else to it — a realistic first step on any new box.

**Environment assumptions**: Any lab VM with normal (non-air-gapped) network access; `sudo` needed for `tcpdump`.

**Tasks**:
1. Record the machine's IP address(es), CIDR prefix, and default gateway using `ip addr show` and `ip route show`.
2. Determine whether the machine is dual-stack (has a working IPv6 address) using `ip -6 addr show`.
3. Determine which DNS resolution architecture (18.8) the machine uses — direct `/etc/resolv.conf`, `systemd-resolved`, or NetworkManager-managed — and identify the *actual* upstream DNS server(s) in use, not just what `/etc/resolv.conf` shows at a glance.
4. Check `/etc/hosts` for any static entries that would override DNS for a hostname you're about to test.
5. Run `dig` for a real hostname, then `dig @8.8.8.8` for the same hostname, and confirm both return a consistent answer (Chapter 18.8's isolation technique).
6. Capture 10 packets with `tcpdump` while running `curl` against a website, and identify the TCP handshake in the output.

**Hints**: If `resolvectl status` errors with "command not found," that's itself informative — it tells you `systemd-resolved` likely isn't the architecture in use on this box; fall back to reading `/etc/resolv.conf` directly.

**Expected observations**: The two `dig` queries in step 5 should agree — if they don't, you've found a real, worth-investigating discrepancy between your configured resolver and a known-good public one.

**Common mistakes**: Assuming `/etc/resolv.conf`'s contents are the whole story without checking whether it's a symlink to a stub resolver (Chapter 18.8) — a very common, easy-to-miss detail.

**Concepts reinforced**: Chapter 18 (networking fundamentals, ARP, DNS chain, IPv6), Chapter 19 (investigation tools).
---

## Part VII — Remote Access and Perimeter Defense

## Chapter 21: SSH and SSH Security

You now understand networking, ports, and process/service management deeply enough to properly understand SSH — not just how to run it, but why its security model works the way it does.

### 21.1 What SSH is and how the security model works

```
   PRIVATE key (never leaves your machine)      PUBLIC key (shared freely)
            │                                              │
            │  produces a SIGNATURE proving you            │  server checks the
            │  hold the private key, WITHOUT                  signature against
            └──────────────sending it──────────────────────► THIS, already on file
                                                               in authorized_keys
```

**SSH (Secure Shell)** provides an encrypted channel between two machines, primarily used for remote login (a shell on a remote machine, as if you were sitting at it) but also for file transfer (`scp`, `sftp`) and tunneling other traffic. It runs as a service — `sshd`, the daemon — conventionally listening on port 22 (Chapter 18.4), started/managed exactly like any other service via `systemctl` (Chapter 14.4).

SSH's security rests on **asymmetric (public-key) cryptography**: a **key pair** consists of a **private key** (kept secret, never shared, ideally never leaving the machine it was generated on) and a **public key** (freely shareable, mathematically related to the private key but computationally infeasible to derive the private key from). Data encrypted with the public key can only be decrypted with the matching private key, and — critically for authentication — the private key can produce a **digital signature** that anyone holding the public key can verify came from the holder of the private key, *without* the private key ever being transmitted or exposed.

Every SSH server has its own **host key pair**, used to prove the server's identity to connecting clients (protecting against impersonation and interception, discussed further in 21.4). Separately, users can authenticate to a server using **password authentication** (typed password, checked via PAM — Chapter 9.4) or **public-key authentication** (below) — the two are configured independently, and, as you'll see, one is considered dramatically more secure than the other.

### 21.2 Key-based authentication in practice

```
$ ssh-keygen -t ed25519 -C "telos@laptop"
```
`-t ed25519` selects the key algorithm — Ed25519 is a modern, fast, and strong elliptic-curve algorithm, generally recommended today over the older `rsa` (still common and fine at sufficient key length, e.g. `-t rsa -b 4096`) for new keys. This generates two files in `~/.ssh/` by default: `id_ed25519` (the **private** key — permissions matter enormously here, see 21.5) and `id_ed25519.pub` (the **public** key, safe to share/copy anywhere).

To allow key-based login to a remote server, your **public** key must be added to that server, in the target user's `~/.ssh/authorized_keys` file:
```
$ ssh-copy-id user@remote-host          # automates copying your public key into their authorized_keys
```
or manually: append the contents of your `.pub` file to `~/.ssh/authorized_keys` on the remote machine (one public key per line).

Then connect:
```
$ ssh -i ~/.ssh/id_ed25519 user@remote-host    # -i specifies which private key to use (often unnecessary if using the default filename/location)
```

**Why key-based authentication is considered stronger than passwords**: a password is a relatively low-entropy secret that must be *transmitted* (even if encrypted in transit by SSH itself) and is vulnerable to being guessed, brute-forced (Chapter 23), phished, or reused across services if a human chose and remembers it. A private key is high-entropy, never transmitted over the network at all (only a *signature* proving possession of it is sent — the mathematical property described in 21.1), and cannot practically be guessed or brute-forced. This is why hardening guides near-universally recommend **disabling password authentication entirely** once key-based access is confirmed working (21.4).

### 21.3 `~/.ssh/config`: a client-side convenience and consistency tool

Rather than typing long `ssh -i ... -p ... user@host` commands repeatedly, define shortcuts in `~/.ssh/config`:
```
Host myserver
    HostName 203.0.113.10
    User telos
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
```
Then simply `ssh myserver`. This also centralizes per-host settings (like disabling agent forwarding for untrusted hosts, discussed next) in one auditable place rather than scattered across ad-hoc command-line flags.

### 21.4 Hardening `sshd_config`

The server-side configuration lives at `/etc/ssh/sshd_config` (distinct from the client config in 21.3). After any change, validate syntax with `sudo sshd -t` **before** restarting the service — analogous in spirit to `visudo`'s validate-before-save approach in Chapter 9.3, because a broken `sshd_config` can mean losing remote access entirely if you're connected over SSH when it fails.

Key hardening directives, each connected to concepts already taught:
```
PermitRootLogin no              # disable direct SSH login AS root (Chapter 8.1) — force admins to log in as a normal user and sudo (Chapter 9), preserving per-action accountability
PasswordAuthentication no        # disable password auth entirely, per 21.2's reasoning — ONLY do this after confirming key-based login works, or you can lock yourself out
PubkeyAuthentication yes          # ensure key-based auth is enabled (usually the default)
Port 2222                         # change from the default port 22 — NOT real security (an attacker can still port-scan, Chapter 19, and find it), but meaningfully reduces automated, opportunistic scanning/brute-force noise in logs
AllowUsers telos deploy            # explicit ALLOWLIST of usernames permitted to SSH in at all — a strong, simple control
MaxAuthTries 3                     # limit password/key attempts per connection before disconnecting
X11Forwarding no                    # disable forwarding graphical application display over SSH unless specifically needed — reduces attack surface
```
After editing: `sudo sshd -t && sudo systemctl restart sshd` — the `&&` (Chapter 4.4) ensures you never restart with a config that failed validation.

⚠️ **DANGER**: Always keep your **current** SSH session open while testing changes and validate with `sshd -t` first — if a new connection attempt fails due to a config mistake, your still-open original session is your escape hatch to fix it, rather than being locked out of a remote box entirely (a real, common, and sometimes career-notable mistake).

### 21.5 Private key file permissions

SSH itself **enforces** strict permissions on private key files and will refuse to use a key that's too permissive, printing a clear warning:
```
$ chmod 600 ~/.ssh/id_ed25519       # rw------- : only the owner can read or write it. Directly applying Chapter 7's permission model.
$ chmod 700 ~/.ssh                   # rwx------ : only the owner can enter/list the directory at all
```
This directly enforces the least-privilege principle from Chapter 9.1 at the filesystem level: if a private key were group- or world-readable, any other local user on a shared system could copy it and impersonate you on every system that key grants access to.

### 21.6 `scp` and `sftp`: file transfer over SSH

```
$ scp localfile.txt user@remote-host:/home/user/          # copy a local file TO a remote host
$ scp user@remote-host:/path/remotefile.txt .                # copy FROM a remote host to the current local directory (recall '.' from Chapter 2.3)
$ scp -r localdir/ user@remote-host:/home/user/               # -r for recursive directory copy, same convention as cp (Chapter 3.4)
$ sftp user@remote-host                                          # opens an interactive file-transfer session (put/get/ls/cd commands inside)
```
Both ride on the same encrypted, authenticated SSH connection and channel already established — no separate credentials or configuration needed beyond what you've already set up for SSH login itself.

### 21.7 SSH agent forwarding — a security-relevant convenience

An **SSH agent** is a background helper process that holds your decrypted private keys in memory for the duration of your session, so you're not re-prompted for your key's passphrase on every single connection. **Agent forwarding** (`ssh -A`) lets a *remote* server you've connected to use your **local** agent to authenticate onward to a *third* machine, without ever copying your private key to that intermediate server.

🔐 **SECURITY**: Agent forwarding is convenient but has a real risk: if the intermediate server is compromised (or its root user is malicious/untrusted), a process there can potentially use your forwarded agent connection to authenticate as *you* to anywhere else your key grants access, for as long as your session and forwarding remain active — even though your actual private key file never left your machine. Only enable `-A` (or `ForwardAgent yes` in `~/.ssh/config`) for hosts you fully trust, and never as a blanket global default.

### 21.8 SSH port forwarding (tunneling)

Everything so far in this chapter used SSH for its most obvious purpose — a remote shell. SSH's encrypted, authenticated channel (Chapter 21.1) can also **carry other traffic through it**, a capability called **port forwarding** or **tunneling** — genuinely one of the highest-value SSH skills for security work, both offensive (authorized pivoting during a penetration test) and defensive (safely reaching an internal admin interface without exposing it directly).

**Local forwarding (`-L`)** — make a **remote** service reachable as if it were on **your own machine**:
```
$ ssh -L 8080:internal-db.lab:5432 user@jumphost
```
```
   YOUR machine                    jumphost                  internal-db.lab
   localhost:8080  ──SSH tunnel──►  (has network access   ──►  :5432 (a service
   (connect here                    to internal-db.lab,        NOT directly
    like it's local)                 which you might not)       reachable from
                                                                  where you are)
```
Now connecting to `localhost:8080` on your own machine actually reaches port `5432` on `internal-db.lab`, tunneled through `jumphost` — useful when a service is only reachable from a specific host you have SSH access to, but not directly from where you're sitting.

**Remote forwarding (`-R`)** — the reverse: make **your own machine's** service reachable **from the remote side**:
```
$ ssh -R 9000:localhost:3000 user@remotehost
```
Now, connecting to `localhost:9000` **on `remotehost`** reaches port `3000` **on your machine** — useful for exposing something running on your local box (a local web server, a callback listener) to a remote network you otherwise can't be reached from directly.

**Dynamic forwarding (`-D`)** — turn the SSH connection itself into a **SOCKS proxy**:
```
$ ssh -D 1080 user@jumphost
```
This is directly analogous to Chapter 20.2's Tor SOCKS proxy, but tunneled through your SSH connection instead of the Tor network — configure a browser or `proxychains` (Chapter 20.3) to use `127.0.0.1:1080`, and *all* of that tool's traffic gets routed through `jumphost`, reaching anything `jumphost` itself can reach.

```
   -L  = "bring a REMOTE port to me"           (remote → local)
   -R  = "send MY port out to the remote side"   (local → remote)
   -D  = "turn this SSH connection into a general-purpose PROXY"
```

🔐 **SECURITY**: this is a foundational **pivoting** technique in authorized penetration testing and red-team work — reaching a network segment you don't have direct access to, through a host that does, entirely inside SSH's existing encrypted channel. It's equally important from the defensive side: `AllowTcpForwarding no` in `sshd_config` (alongside the hardening directives from Chapter 21.4) disables this capability entirely for a given SSH server, which is a real, specific hardening decision worth making deliberately on any server where this capability isn't a legitimate operational need — an SSH server with forwarding enabled is, in effect, a potential network pivot point for anyone who can authenticate to it.
📝 **EXERCISE 21**: On a lab VM you control, generate an Ed25519 key pair, add the public key to that VM's `authorized_keys` via SSH (using password auth for this one initial step, or copying it manually if that's your only current access), confirm key-based login works, and **only then** set `PasswordAuthentication no`, validate with `sshd -t`, and restart the service — keeping your original session open throughout, exactly as instructed above.

---

## Chapter 22: Firewalls — UFW, iptables, nftables

You now understand ports, services, and SSH hardening — a firewall is the network-layer control that decides which of those exposed ports and services are actually reachable from where.

### 22.1 What a firewall does, conceptually

```
   incoming packet ──► [ RULE 1? ] ──no──► [ RULE 2? ] ──no──► [ default policy ]
                            │yes                │yes                  │
                            ▼                    ▼                    ▼
                        ACCEPT/DENY          ACCEPT/DENY          ACCEPT/DENY

   Rules are checked TOP TO BOTTOM — first match wins, evaluation stops there.
```

A **firewall** inspects network traffic (packets) as they arrive at, leave, or pass through a machine, and decides — based on a configured set of **rules** — whether to **allow**, **deny** (block, often silently), or **reject** (block, with an explicit rejection response sent back) each one. Rules typically match on source/destination IP, source/destination port, and protocol (TCP/UDP, Chapter 18.4) — everything you already know how to reason about from Chapters 18–19.

The underlying Linux kernel firewall framework has evolved over time: **iptables** (built on an older kernel framework called **Netfilter**) has been the long-standing standard; **nftables** is its modern successor, now the default backend on most current distros (sometimes with `iptables` commands transparently translated to `nftables` under the hood for compatibility). **UFW** ("Uncomplicated Firewall") is a simplified, user-friendly *front end* that generates `iptables`/`nftables` rules for you — you should generally reach for UFW first for straightforward host firewall needs, and understand `iptables`/`nftables` directly for anything more complex or when working on a system without UFW installed.

### 22.2 UFW

```
$ sudo ufw status verbose                  # check current status and rules
$ sudo ufw default deny incoming            # sound default: deny everything inbound unless explicitly allowed
$ sudo ufw default allow outgoing            # commonly left permissive outbound, though stricter environments also lock this down
$ sudo ufw allow 22/tcp                       # allow SSH (or use ufw allow ssh, using UFW's built-in service-name shortcuts)
$ sudo ufw allow 80/tcp                       # allow HTTP
$ sudo ufw allow from 192.168.1.0/24 to any port 22   # allow SSH ONLY from a specific subnet (Chapter 18.1's CIDR notation, applied directly)
$ sudo ufw deny 23                             # explicitly deny telnet (insecure legacy protocol — plaintext credentials)
$ sudo ufw enable                               # activate the firewall with the configured rules
$ sudo ufw delete allow 80/tcp                    # remove a specific rule
```
⚠️ **DANGER**: If you're connected over SSH, **always ensure your SSH rule (e.g., `ufw allow 22/tcp`) is in place BEFORE running `ufw enable`** with a default-deny-incoming policy — enabling a firewall that blocks the very connection you're using to configure it will lock you out immediately, with no local session to fall back on unless you have physical/console access.

### 22.3 `iptables`: rule chains

`iptables` organizes rules into **chains**, each corresponding to a point in a packet's journey through the kernel's networking stack: `INPUT` (packets destined for this machine), `OUTPUT` (packets originating from this machine), `FORWARD` (packets passing through this machine to elsewhere, relevant if it's acting as a router).

```
$ sudo iptables -L -v -n                                          # list current rules, verbose, numeric (no DNS resolution, per Chapter 19.4's -n convention)
$ sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT                 # Append a rule to INPUT: TCP, destination port 22, jump to ACCEPT
$ sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT                 # allow HTTP
$ sudo iptables -A INPUT -i lo -j ACCEPT                              # always allow loopback traffic (Chapter 18.1) — many local services depend on it
$ sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT   # allow return traffic for connections we or a related process initiated
$ sudo iptables -P INPUT DROP                                          # set the DEFAULT POLICY for INPUT to drop anything not explicitly matched above
```
Rules are evaluated **in order**, top to bottom, within each chain — the first matching rule decides the packet's fate, and processing for that packet stops there. This ordering sensitivity is a common source of misconfiguration: a broad `ACCEPT` rule placed before a more specific `DROP` rule will make the `DROP` rule unreachable for matching traffic.

⚠️ **DANGER**: The same SSH-lockout risk from 22.2 applies directly and more sharply here — setting `iptables -P INPUT DROP` without first ensuring an `ACCEPT` rule for your current SSH connection exists will disconnect you immediately, with `iptables` rules (unlike a full `ufw enable`) applying instantly, rule by rule, as each command runs.

`iptables` rules are **not persistent** across reboots by default — they must be explicitly saved (commonly via `iptables-save > /etc/iptables/rules.v4`, restored via `iptables-restore`, or handled by a distro-specific persistence package/service) or they simply vanish on the next boot, silently leaving a machine unprotected until re-applied.

### 22.4 `nftables`: the modern successor

`nftables` unifies and replaces the older separate `iptables`/`ip6tables`/`arptables`/`ebtables` tools with one consistent framework and syntax, organizing rules into user-defined **tables** and **chains** (more flexible than iptables's fixed chain names):
```
$ sudo nft list ruleset                              # show current rules
$ sudo nft add table inet filter                       # create a table (inet = handles both IPv4 and IPv6 in one table)
$ sudo nft add chain inet filter input { type filter hook input priority 0 \; policy drop \; }
$ sudo nft add rule inet filter input tcp dport 22 accept
$ sudo nft add rule inet filter input iif lo accept
```
The conceptual model (chains, ordered rule evaluation, first-match-wins, default policy) is the same as 22.3 — only the specific syntax and some added flexibility differ. Given active migration industry-wide, expect to encounter both `iptables` (especially on older systems, and in countless existing tutorials/scripts) and `nftables` (increasingly the default) — understanding the shared underlying concept means switching between their syntaxes is a translation exercise, not new learning.

### 22.5 `firewalld`: the Red Hat-family default

Chapter 22.2's UFW is a Debian/Ubuntu-family-oriented convenience layer. **`firewalld`** is the equivalent default on Red Hat-family distros (RHEL, Fedora, CentOS/Rocky) — also a front end over the same underlying `nftables`/`iptables` machinery from 22.3–22.4, but organized around a different core concept: **zones**.

```
   A ZONE is a named trust level, applied PER INTERFACE:

   eth0 (internal LAN)  ──assigned to──►  zone: "internal"   (more permissive)
   eth1 (public internet) ──assigned to──► zone: "public"      (more restrictive)

   Each zone has its OWN independent rule set — the same service
   (e.g., SSH) can be allowed on one interface's zone and blocked
   on another's, without juggling per-rule interface matching by hand.
```
```
$ sudo firewall-cmd --get-active-zones          # which zones are in use, and on which interfaces
$ sudo firewall-cmd --zone=public --list-all       # full rule set for one zone
$ sudo firewall-cmd --zone=public --add-service=ssh --permanent   # allow SSH in the "public" zone
$ sudo firewall-cmd --reload                         # apply --permanent changes to the RUNNING firewall
```
🧭 **VERIFY — the `--permanent` flag is a common gotcha**: a `firewall-cmd` change without `--permanent` takes effect immediately but is **lost on the next reload/reboot**; `--permanent` alone writes the change to the saved configuration but does **not** apply it to the currently-running firewall until you `--reload`. Getting this backwards is a real, common way people believe a rule is active when it isn't, or believe a rule will survive a reboot when it won't — always do both, or explicitly choose one deliberately, and verify with `--list-all` afterward (Chapter 28.7's "verify after every change" habit, applied here specifically).

🔐 **SECURITY**: the underlying concept — UFW's simple allow/deny list versus `firewalld`'s zone-based model versus raw `iptables`/`nftables` chains (22.3–22.4) — is the same rule-evaluation idea from 22.1 wearing three different front ends. 🧭 **VERIFY which one, if any, is active** on a system you're assessing (`systemctl status firewalld` vs. `sudo ufw status` vs. raw `iptables -L`) before assuming a particular workflow applies — running both UFW and `firewalld` simultaneously is neither supported nor meaningful, directly analogous to Chapter 27.4's warning about not running both SELinux and AppArmor at once.
📝 **EXERCISE 22**: On a lab VM (not a machine you depend on for other access), check current firewall state with `sudo ufw status verbose` (or `sudo iptables -L -v -n` if UFW isn't installed). Following the exact safe order taught above, enable a default-deny-incoming UFW policy while explicitly allowing SSH first, and verify your existing session survives `ufw enable`.

---

## Chapter 23: Fail2Ban and Brute-Force Protection

You now understand SSH, logs will be formally covered next chapter, and firewalls — Fail2Ban is the tool that ties log analysis (previewed in Chapter 4.3 and 6.1) and firewall enforcement (Chapter 22) together automatically.

### 23.1 The problem: automated brute-force attacks

Any internet-facing SSH server is constantly probed by automated bots attempting username/password combinations — visible directly in `/var/log/auth.log` (Debian-family) or `/var/log/secure` (Red Hat-family) as repeated `Failed password for ...` lines, exactly the pattern you learned to `grep` for in Chapter 6.1. Manually watching logs and blocking offending IPs doesn't scale; **Fail2Ban** automates exactly this: watching logs, matching known attack patterns, and automatically instructing the firewall to block offending source IPs after a threshold of failures.

### 23.2 How Fail2Ban works, mechanically

```
   /var/log/auth.log ──watched by──► FILTER (regex: "Failed password")
                                            │
                                    5 failures in 600s? ──► JAIL triggers
                                            │
                                            ▼
                                  ACTION: add firewall rule
                                  blocking that source IP
                                  for bantime seconds
```

Fail2Ban runs as its own daemon (`fail2ban-server`, Chapter 14.3's daemon concept) and is built from three cooperating pieces:

- **Jails**: a jail is a specific monitoring configuration for one service (e.g., `sshd`) — which log file to watch, which pattern (**filter**) identifies a failure, how many failures within what time window trigger a ban, and how long the ban lasts.
- **Filters**: regex patterns (Chapter 6.1's regex knowledge applies directly) that identify a "failure" line in a given service's log format. Filters live in `/etc/fail2ban/filter.d/`.
- **Actions**: what actually happens on a ban — almost always adding a firewall rule (via `iptables`/`nftables`/`ufw`, Chapter 22) to drop traffic from the offending IP, though actions can also send notification emails or trigger custom scripts.

### 23.3 Configuring a jail

Never edit `/etc/fail2ban/jail.conf` directly (it's the package-provided default, liable to be overwritten on upgrade); instead create/edit `/etc/fail2ban/jail.local`, which overrides it — this mirrors the general Linux convention (also seen in `sudoers.d/`, Chapter 9.3) of keeping local customizations separate from package defaults so upgrades don't silently discard your configuration:
```ini
[sshd]
enabled = true
port = 22
filter = sshd
logpath = /var/log/auth.log
maxretry = 5
findtime = 600
bantime = 3600
```
Field meanings: `maxretry = 5` — ban after 5 failures; `findtime = 600` — those failures must occur within a 600-second (10-minute) window to count toward the threshold (an attacker who fails once every 20 minutes for hours never triggers a ban under this config — a real tuning tradeoff); `bantime = 3600` — the ban lasts 3600 seconds (1 hour) before the IP is automatically unblocked. Setting `bantime = -1` bans permanently until manually removed.

```
$ sudo systemctl restart fail2ban        # apply config changes (Chapter 14.4)
$ sudo fail2ban-client status sshd         # check the sshd jail's current state, including currently banned IPs
$ sudo fail2ban-client set sshd unbanip 203.0.113.5   # manually unban a specific IP (e.g., if you accidentally banned yourself)
```

🔐 **SECURITY**: Fail2Ban is complementary to, not a replacement for, the SSH hardening in Chapter 21 (key-based auth) and firewall rules in Chapter 22 (e.g., `AllowUsers`, restricting source subnets) — it's specifically valuable because it adapts *dynamically* to observed attacker behavior (an IP actively brute-forcing gets blocked entirely, reducing log noise and resource consumption from repeated attempts) rather than relying solely on static, upfront rules. It's also worth understanding its limitation: it reacts *after* a threshold of failures, so it does not prevent a low-and-slow attack tuned to stay under `findtime`/`maxretry` thresholds, and it protects nothing if `PasswordAuthentication` is already disabled and password brute-forcing was never a viable vector in the first place — layered defenses, not a single silver bullet.

⚠️ **DANGER**: A misconfigured `findtime`/`maxretry` (too aggressive) combined with, say, a legitimate script that retries a failed connection can result in banning **yourself** or legitimate automation — always test jail configuration changes carefully, and know the manual `unbanip` command above before you need it in a hurry.

📝 **EXERCISE 23**: On a lab VM, install Fail2Ban, configure a `jail.local` for `sshd` with a low `maxretry` (e.g., 3) for testing purposes, restart the service, and — from a **second** machine or a different terminal session (never risk your only access route) — deliberately fail SSH login 3+ times to trigger a ban. Confirm with `fail2ban-client status sshd`, then unban yourself with the command above.

---

### 🧪 Mini-Lab: End of Part VII — "Harden a box end to end"

**Objective**: Combine SSH hardening, firewall configuration, and brute-force protection into one realistic hardening pass — in the correct order, with verification after every step.

**Scenario**: You've been handed a freshly provisioned lab VM with default SSH settings and no firewall, and asked to bring it to a reasonable security baseline before anyone else connects to it.

**Environment assumptions**: A lab VM you can reach via SSH, ideally from a **second** terminal/session you keep open throughout (per the ⚠️ DANGER warnings in Chapter 21 and 22 — never lock out your only session).

**Tasks**:
1. Generate an SSH key pair, install the public key via `ssh-copy-id`, and confirm key-based login works **before** touching any other setting.
2. Edit `sshd_config`: set `PermitRootLogin no`, `PasswordAuthentication no`, and `AllowUsers` to only the account(s) that need access. Validate with `sudo sshd -t` before restarting.
3. Configure UFW: default-deny incoming, explicitly allow SSH **first**, then enable it. Verify your existing session survives.
4. Install and configure Fail2Ban's `sshd` jail with a low `maxretry` for testing. Restart the service.
5. From your second session, deliberately fail SSH login enough times to trigger a ban, confirm with `fail2ban-client status sshd`, then unban yourself.
6. Re-verify every change: `sshd -T | grep -i permitrootlogin`, `sudo ufw status verbose`, `fail2ban-client status sshd` — confirm each one reflects what you intended, not just that nothing broke.

**Hints**: Do the steps in exactly this order — key-based auth confirmed working *before* disabling password auth, SSH allowed in the firewall *before* enabling default-deny. Reversing either order is how people lock themselves out.

**Expected observations**: After step 5's deliberate failures, your test IP should appear in `fail2ban-client status sshd`'s banned list, and further connection attempts from it should be refused until you unban it.

**Common mistakes**: Setting `PasswordAuthentication no` before confirming key-based login actually works — the single most common way people lock themselves out during this exact exercise.

**Concepts reinforced**: Chapter 21 (SSH security), Chapter 22 (firewalls), Chapter 23 (Fail2Ban) — and the "verify after every action" habit from Chapter 28.
---

## Part VIII — Visibility and Depth

## Chapter 24: Logging and Monitoring

Referenced constantly since Chapter 4 — now the formal treatment of where logs live, how they're generated, and how to actually investigate with them.

### 24.1 Why logging architecture matters

Every meaningful action on a Linux system — a login attempt, a `sudo` invocation, a service starting or crashing, a kernel warning, an application error — can and should be recorded somewhere, because **logs are the primary evidence trail** for troubleshooting, auditing, and incident response. Understanding *where* different kinds of events land, and *how* they get there, is what turns "I have a folder full of text files" into an actual investigative capability.

### 24.2 `journald`: the systemd logging system

```
   kernel ──┐
            ├──► journald (binary, structured, indexed) ──► journalctl -u sshd
   systemd ─┤            │
   units   ─┘            └──feeds a copy to──► rsyslog ──► plain-text files
                                                             under /var/log/
```

Since most modern distros use systemd (Chapter 14.3), **`journald`** is the systemd component that collects log data from the kernel, from systemd itself, and from any service started by systemd (which captures its stdout/stderr, Chapter 4.1, automatically) — storing it in a structured, indexed **binary** format (not plain text files), queried with:
```
$ journalctl                              # show the entire journal, oldest first, in a pager (Chapter 5.1's less-style navigation)
$ journalctl -u sshd                       # show logs for ONE specific systemd unit (Chapter 14.5) — extremely precise filtering
$ journalctl -f                             # FOLLOW live, like tail -f (Chapter 5.1) but for the structured journal
$ journalctl --since "1 hour ago"            # time-based filtering, accepts natural language
$ journalctl --since "2026-08-20 09:00:00" --until "2026-08-20 10:00:00"
$ journalctl -p err                          # filter by PRIORITY level (err = error and above)
$ journalctl -k                               # show only KERNEL messages (equivalent in spirit to the older `dmesg`)
$ journalctl -b                                # show logs only from the CURRENT BOOT (-b -1 for the previous boot, etc.)
```
Because the journal is binary and structured (each entry tagged with rich metadata: unit, PID, UID, boot ID, timestamp precision to the microsecond), `journalctl`'s filtering is precise and fast without needing `grep` at all for many common queries — though piping `journalctl` output into `grep` (Chapter 6.1) for content-based searches remains completely valid: `journalctl -u sshd | grep "Failed"`.

By default, the journal may be configured as **volatile** (stored only in `/run`, wiped on reboot) or **persistent** (stored under `/var/log/journal/`, surviving reboots) — check/set this in `/etc/systemd/journald.conf` (`Storage=persistent`). 🔐 For any system where post-incident investigation matters, persistent journal storage (and adequate retention/size limits, also configurable there) is a basic requirement — a volatile-only journal loses all history on every reboot, including, notably, exactly the reboot an attacker might trigger to cover their tracks.

### 24.3 `rsyslog`: traditional plain-text logging

**`rsyslog`** is the traditional Unix syslog daemon, still present and actively used on most distros (often configured to receive a copy of journal data from `journald` and write it out as familiar plain-text files) — this is what actually produces the classic files under `/var/log/`:

| File | Contents |
|---|---|
| `/var/log/auth.log` (Debian-family) or `/var/log/secure` (Red Hat-family) | Authentication events: logins, `sudo` usage, SSH activity — the single most security-relevant log file on most systems |
| `/var/log/syslog` (Debian-family) or `/var/log/messages` (Red Hat-family) | General system messages, catch-all for most services |
| `/var/log/kern.log` | Kernel-generated messages |
| `/var/log/dpkg.log` / `/var/log/yum.log` (etc.) | Package installation/removal history (Chapter 15) |
| `/var/log/apache2/` or `/var/log/nginx/` | Web server access and error logs, if installed |
| `/var/log/cron.log` (or folded into syslog) | Scheduled task execution records (Chapter 14.6) |

Configuration lives under `/etc/rsyslog.conf` and `/etc/rsyslog.d/`, defining rules for what gets logged where, based on **facility** (the general source/category of a message — `auth`, `cron`, `kern`, `mail`, etc.) and **severity** (`emerg`, `alert`, `crit`, `err`, `warning`, `notice`, `info`, `debug`, in decreasing order of importance).

Plain-text logs are directly usable with everything from Chapters 5 and 6: `cat`, `less`, `tail -f`, `grep`, and the full pipeline patterns you already learned (Chapter 4.3's `grep "Failed password" auth.log | grep -oE "..." | sort | uniq -c | sort -rn` recipe applies directly and is exactly how many real investigations begin).

**`journald` vs `rsyslog`, when to use which**: `journalctl` gives you precise structured filtering (by unit, boot, priority, time range) without needing regex gymnastics; plain-text logs under `/var/log/` are simpler, universally portable (grep/scripting-friendly, easy to ship off-box for centralized collection), and are what most external log-shipping/SIEM tooling still expects. On a modern systemd distro, both usually coexist, fed by the same underlying events — use whichever fits the specific investigative question, and know that both exist so you don't waste time searching for a log source that's actually available in the *other* format.

### 24.4 `auditd`: fine-grained security auditing

**`auditd`** (the Linux Audit Framework's daemon) is a specialized subsystem for **fine-grained, rule-based auditing at the syscall level** (Chapter 1.2) — well beyond what general-purpose service logging captures. Where `auth.log` tells you *that* someone logged in, `auditd` can tell you that a *specific user* opened, read, or modified a *specific file*, or executed a *specific syscall*, regardless of which program did it.

```
$ sudo auditctl -w /etc/passwd -p wa -k passwd_changes     # WATCH /etc/passwd for Write/Attribute-change events, tag matches with a searchable KEY
$ sudo auditctl -l                                            # list active audit rules
$ sudo ausearch -k passwd_changes                              # search recorded events by that key
$ sudo ausearch -ui 1000                                        # search all recorded events by a specific UID (Chapter 8.1)
$ sudo aureport --summary                                        # generate a summarized report of recorded activity
```
Persistent rules survive reboots when placed in `/etc/audit/rules.d/`. 🔐 **SECURITY**: `auditd` is the tool of choice when a specific, sensitive resource needs *guaranteed, tamper-evident* visibility — watching `/etc/shadow` (Chapter 8.3), `/etc/sudoers` (Chapter 9.3), or SUID binaries (Chapter 7.8) for any modification is a standard high-value hardening/monitoring configuration, precisely because general service logs won't reliably tell you "user X read this specific file at this specific time" the way an audit rule targeted at that file will.

### 24.5 How an analyst reconstructs events from logs

This is the payoff of everything above. A realistic incident-investigation workflow, using only tools and files already taught in this book:

1. **Establish a timeframe**: if you have any anchor point (a suspicious file's modification time from `ls -l`/Chapter 3.4, an alert timestamp), use `journalctl --since ... --until ...` or `grep` combined with the log's own timestamps to narrow the window.
2. **Check authentication logs first**: `grep -E "Accepted|Failed" /var/log/auth.log` (or `journalctl -u sshd`) — who logged in, from where, when, successfully or not. Cross-reference source IPs against expected ranges (Chapter 18.1's private-range knowledge helps immediately flag an unexpected *external* login source).
3. **Check `sudo` usage**: `grep sudo /var/log/auth.log` — every `sudo` invocation is logged with the invoking user and the exact command run, directly connecting back to the accountability rationale from Chapter 9.1.
4. **Correlate with process/service state**: cross-reference log timestamps against `journalctl -u <service>` for any service that started, crashed, or restarted around the same time (Chapter 14.4), and against currently running processes if the incident is ongoing (Chapter 14.2's `ps`/`htop`).
5. **Check for persistence**: review crontabs and systemd timers (Chapter 14.6) and recently modified/added unit files (Chapter 14.5) for anything unfamiliar appearing in the relevant timeframe.
6. **Check file-level evidence**: `find` for recently modified files in the relevant window (Chapter 6.2's `-mtime`/`-newer`), review SUID binaries (Chapter 7.8/6.2) for anything unexpected, and — if `auditd` rules were in place — `ausearch` for exact syscall-level activity on sensitive files.

Notice that this entire methodology is built **entirely** from tools and concepts taught earlier in this book — that's the point: log analysis isn't a separate skill from everything else you've learned, it's the *application* of all of it to a specific investigative question.

### 24.6 A note on track-clearing: detection over operational instruction

You will encounter the concept of **log clearing/tampering** as something attackers attempt post-compromise (deleting or truncating `auth.log`, clearing `bash` history, stopping `rsyslog`/`auditd` mid-session). Consistent with this book's ethical scope (Chapter 0), the useful, actionable content here is the **defensive** side:

- **Centralized/remote logging** (shipping logs to a separate log server or SIEM in real time, so an attacker who gains control of the source machine cannot retroactively edit evidence that already left it) is the single strongest structural defense against local log tampering — if you only remember one thing from this section, remember this.
- Sudden **gaps** in a log's timestamp sequence, a `rsyslog`/`journald`/`auditd` service showing an unexpected stop/restart in `systemctl status`/`journalctl`, or a log file's size/modification time (Chapter 29) not matching its expected growth pattern, are all direct indicators an analyst looks for as signs of tampering.
- Command history (`~/.bash_history`) being unexpectedly short, missing, or showing a suspicious final timestamp gap is a similarly recognizable, commonly-checked indicator during IR.

This book will not provide operational instructions for deleting or falsifying logs on systems you don't own or lack authorization to test — the defensive framing above is what's actually useful for your stated goal of becoming a competent security professional.

### 24.7 `logrotate`: keeping logs from growing forever

Chapter 24.3's `/var/log` files would, left unmanaged, grow without bound — eventually exhausting disk space (Chapter 16.1's `df` warning made concrete). **`logrotate`** is the standard tool that periodically renames, compresses, and eventually deletes old log files on a schedule, run itself via a systemd timer or cron job (Chapter 14.6).

```
   auth.log         (currently being WRITTEN to)
        │  logrotate runs (e.g., daily)
        ▼
   auth.log          (fresh, empty — actively written to)
   auth.log.1          (yesterday's, now static)
   auth.log.2.gz          (2 days ago, compressed)
   auth.log.3.gz             (3 days ago, compressed)
   ...
   auth.log.7.gz                (oldest KEPT copy — older ones get DELETED
                                  once the configured retention count is exceeded)
```
Configuration lives in `/etc/logrotate.conf` and, more commonly, one file per service under `/etc/logrotate.d/` (mirroring the same "don't edit the shared default, drop a specific file in a `.d/` directory" convention you've already seen for `sudoers.d/`, Chapter 9.3, and `sshd_config`-adjacent drop-ins):
```
/var/log/nginx/*.log {
    daily
    rotate 14
    compress
    missingok
    notifempty
}
```
`rotate 14` keeps 14 old copies before deleting the oldest; `compress` gzips rotated files (Chapter 17); `missingok` and `notifempty` avoid errors on missing or empty log files.

🔐 **SECURITY**: log retention length is a genuine, deliberate security decision, not just a disk-space knob — rotating too aggressively (a short `rotate` count) can mean the specific log data an incident investigation needs (Chapter 24.5) has already been deleted by the time anyone realizes an incident occurred, especially for a slow-burn compromise discovered weeks after the fact. Checking a system's actual `logrotate` retention settings, and confirming they match how far back you might realistically need to investigate, is a legitimate part of a hardening review — alongside, not instead of, the centralized/remote logging recommendation from Chapter 24.6, since rotation only manages *local* copies regardless of where else logs may also be shipped.
📝 **EXERCISE 24**: On your lab machine, run `journalctl -u sshd --since "1 hour ago"` and `grep -E "Accepted|Failed" /var/log/auth.log` (or the Red Hat-family equivalent) side by side, and confirm they show consistent information from two different logging paths (24.3's `journald`-vs-`rsyslog` coexistence, made concrete). If you have `auditd` available, set a watch rule on `/etc/passwd`, make a harmless change with `sudo useradd` (Chapter 8.5) or similar, and confirm it appears via `ausearch`.

---

## Chapter 25: Privilege Escalation Concepts and Linux Capabilities

This chapter deliberately comes after logging (24) and before containers (26) because privilege escalation reasoning depends on nearly everything taught so far — permissions, SUID, `$PATH`, sudo configuration, processes, and cron — and understanding it is what lets you *audit* a system for these exact weaknesses, which is the framing this book maintains throughout.

### 25.1 What privilege escalation means, precisely

**Privilege escalation** is the process of a user or process gaining privileges beyond what they were originally granted — most commonly, going from a low-privilege user account to root (**vertical** escalation), or from one low-privilege account to a different one with different access (**horizontal** escalation). Every mechanism below is something you already have the conceptual foundation to fully understand, because this book taught the underlying pieces first.

This section is written, and should be read, as an **enumeration/auditing checklist** — the same list a defender or an authorized tester runs through to find weaknesses *before* they're exploited, not an operational attack guide against systems you don't own.

### 25.2 The classic checklist, mapped to chapters you've already read

- **SUID/SGID binaries** (Chapter 7.8): `find / -perm -4000 -type f 2>/dev/null` — any *unusual* or custom SUID-root binary (not a well-known, vetted one like `passwd`) is worth investigating; some are exploitable directly if they call other programs without a full path (connecting to 25.3 below) or have a design flaw letting them read/write arbitrary files.
- **Sudo misconfiguration** (Chapter 9.3): `sudo -l` — an overly broad `NOPASSWD` grant, or a permitted command whose arguments aren't restricted (letting an allowed program be abused to read/write far more than intended, or spawn a shell), is one of the most common real-world escalation paths, precisely because it requires no exploit at all — just reading the configuration.
- **`$PATH` manipulation / binary planting** (Chapter 10.2): a writable directory earlier in root's `$PATH`, or a privileged script/cron job/SUID binary that calls another program by bare name instead of full path, lets an attacker's malicious same-named file run with elevated privilege instead of the real one.
- **Writable cron jobs / systemd units** (Chapter 14.5–15.6): if a cron job or unit file run by root points to a script that a lower-privileged user can *write to*, that user can substitute their own code, which then executes with root's privileges the next time the job fires.
- **Writable `/etc/passwd`** (Chapter 8.2 — rare, but instructive): historically, if `/etc/passwd` itself were writable by a non-root user, that user could add a new UID-0 entry directly, instantly creating a second root account — a stark illustration of why `/etc/passwd`'s permissions, and the UID-0-means-root rule from Chapter 8.1, both matter.
- **Kernel exploits**: bugs in the kernel itself (Chapter 1.2's kernel/user-space boundary) that allow a user-space process to break out of its restricted privilege level entirely — this is why keeping the kernel patched (Chapter 15's package management, specifically applied to `linux-image`/kernel packages) is a genuine security control, not just a general best practice.
- **Credentials in files/history/environment**: passwords or keys accidentally left in world-readable config files, shell history (`~/.bash_history`), or environment variables visible to other users via `/proc/<PID>/environ` (an extension of the `/proc` exploration from Chapter 16.3) — a human/process-hygiene issue as much as a technical one.

### 25.3 Linux capabilities: privilege, unbundled

```
   SUID (all-or-nothing):              Capabilities (narrow, specific):

   process runs as FULL owner          process gets ONLY the exact
   identity — every root privilege     privilege it needs:
   the owner has, whether needed          CAP_NET_BIND_SERVICE  (bind <1024)
   or not                                 CAP_NET_RAW           (raw packets)
                                           ...dozens more, independently grantable
```

Recall SUID from Chapter 7.8: it grants a process the **full** identity (and therefore full privilege set) of the file's owner, all-or-nothing. **Linux capabilities** solve the "all-or-nothing" problem by breaking root's traditionally monolithic privilege into dozens of **discrete, independently grantable units** — a program can be given *exactly* the specific privileged abilities it needs, without full root.

A few concrete examples: `CAP_NET_BIND_SERVICE` allows binding to privileged ports below 1024 (Chapter 18.4) without full root (this is how some modern services listen on port 80/443 while running as an unprivileged user, a direct, safer alternative to either running as root or relying on SUID); `CAP_NET_RAW` allows raw packet capture (this is what genuinely, precisely permits `tcpdump`/`ping` to function for non-root users on systems configured this way, connecting directly to Chapter 19.1 and 20.6); `CAP_SYS_ADMIN` is a notably broad, catch-all capability that in practice grants such wide-ranging privilege it should be treated with nearly the same caution as full root.

```
$ getcap /usr/bin/ping                         # view capabilities set on a specific binary
/usr/bin/ping cap_net_raw=ep

$ sudo setcap cap_net_bind_service=+ep /usr/local/bin/mywebapp   # grant a SPECIFIC capability to a binary, instead of using SUID or running the whole thing as root
```
🔐 **SECURITY**: Capabilities are a genuine least-privilege improvement over SUID (Chapter 9.1's principle, applied at the binary level) — a service needing only `CAP_NET_BIND_SERVICE` granted via `setcap`, instead of SUID-root or running entirely as root, has a dramatically smaller blast radius if compromised: a bug in that program can abuse *only* the one narrow capability it was granted, not arbitrary root-level file/process access. When auditing a system, `getcap -r / 2>/dev/null` (recursive, listing every file with any capability set) is the direct capabilities-aware counterpart to the SUID-hunting `find -perm -4000` command from Chapter 6/7 — both are hunting for the same underlying category of risk: files granting privilege beyond the base permission model.

### 25.4 The mindset, restated

Every item in 25.2 is something you can now read, understand structurally, and check for yourself on a system you're authorized to assess, because this book built each underlying piece — permissions, ownership, users, `$PATH`, cron, capabilities — before asking you to combine them here. That combination, checking a system methodically against a list like this, *is* what a privilege-escalation-focused enumeration actually is; there is no separate hidden skill beyond applying what you already know, systematically.

📝 **EXERCISE 25**: On your lab VM (never a system you don't own or lack explicit authorization for), work through the checklist in 25.2 item by item: find SUID binaries, review `sudo -l` output, inspect `$PATH` for writable directories (you built the exact check for this in Chapter 12.6's `basic_enum.sh`), and run `getcap -r / 2>/dev/null` to see which binaries on your own system already use capabilities instead of SUID/full-root.

---

## Chapter 26: Containers and Virtualization Security Fundamentals

Everything you've learned about processes, filesystems, users, networking, and privilege applies *inside* a container too — this chapter is about how containers isolate (or fail to isolate) all of that from the host.

### 26.1 Virtualization vs. containers — a critical distinction

```
   VIRTUAL MACHINES:                    CONTAINERS:

   ┌────────┐ ┌────────┐               ┌────────┐ ┌────────┐
   │ Guest  │ │ Guest  │               │Process │ │Process │
   │ KERNEL │ │ KERNEL │               │  A     │ │  B     │
   ├────────┤ ├────────┤               └───┬────┘ └───┬────┘
   │  VM A  │ │  VM B  │               ─────┴───┬──────┴─────
   └───┬────┘ └───┬────┘                  namespaces / cgroups
    ───┴─Hypervisor┴───                  ────────┬─────────────
   ┌─────────────────┐                     ONE SHARED HOST KERNEL
   │   Host kernel    │                  ┌─────────────────────┐
   └─────────────────┘                   │     Host kernel      │
                                          └─────────────────────┘
   strong isolation:                     weaker isolation:
   separate kernels                      one kernel bug/misconfig
                                          can affect every container
```

**Virtualization** (VMs, via a **hypervisor** like KVM, VirtualBox, or VMware) runs a **complete separate operating system**, including its own kernel, on top of virtualized hardware — genuinely strong isolation, because a VM's kernel never directly shares the host kernel; a compromise inside the VM must additionally break out of hardware-level virtualization to touch the host at all.

**Containers** (Docker, Podman, and the underlying `containerd`/`runc` machinery) take a fundamentally different approach: **all containers on a host share the same single kernel** (Chapter 1.1–1.2). What a container provides is not a separate kernel, but **kernel-enforced isolation *within* that one shared kernel**, using two primary kernel mechanisms:

- **Namespaces**: give a process (and its children) its *own isolated view* of a specific kind of system resource — a **PID namespace** makes a container's process see only its own processes, appearing to start at PID 1 (recall Chapter 14.1's PID/process-tree concepts, now namespaced); a **network namespace** gives it its own network interfaces, IP addresses, and routing table (Chapter 18), isolated from the host's; a **mount namespace** gives it its own filesystem view (Chapter 16.2's mounting concept, applied per-container).
- **cgroups** (control groups): limit and account for **resource usage** (CPU, memory, disk I/O) per group of processes, preventing one container from starving others or the host of resources.

The crucial security consequence of this design: because containers share one kernel, **a kernel-level vulnerability, or a container misconfiguration granting excessive privilege, can allow a process to break out of its namespace isolation and directly affect the host** — a categorically different (and generally weaker) isolation boundary than a VM's hypervisor-enforced separation.

### 26.2 The Docker daemon and the `docker` group, revisited

Recall the specific warning from Chapter 8.4: the Docker daemon runs as **root**, and by design, any member of the `docker` group can instruct it to do essentially anything — including starting a container with the host's root filesystem bind-mounted in and full privileges, which trivially yields root on the host itself. Concretely:
```
$ docker run -v /:/host -it ubuntu chroot /host
```
Anyone able to run this (i.e., anyone in the `docker` group, or with `sudo` access to `docker`) now has an interactive root shell on the **host**, not just inside an isolated container — because they mounted the *entire host filesystem* into a container they fully control. This is why, restated precisely now that namespaces (26.1) are understood: **`docker` group membership is not "container access," it is unrestricted root-equivalent access to the host**, and should be granted with exactly the same caution as direct root/sudo access (Chapter 9.1).

### 26.3 Container security fundamentals

- **Don't run containers as root inside the container** by default — most official images support a `--user` flag or a `USER` directive in the Dockerfile to run the containerized process as a non-root user, applying least privilege (Chapter 9.1) *inside* the container too, so a compromise of the containerized application doesn't automatically have root even within its own isolated namespace.
- **Avoid `--privileged`**: this Docker flag disables most of the namespace/capability restrictions (Chapter 25.3's capability concept applies directly — a privileged container is granted essentially the full capability set) that provide container isolation in the first place, and should be reserved for specific, well-understood cases (certain nested-virtualization or hardware-access scenarios), never as a default troubleshooting step.
- **Limit capabilities explicitly**: Docker drops many capabilities by default and lets you both drop further (`--cap-drop`) and add back only what's specifically needed (`--cap-add`) — directly applying the Chapter 25.3 principle of granting narrow, specific privilege rather than broad, at the container level.
- **Image provenance** matters the same way package provenance does (Chapter 15.5) — pulling and running arbitrary, unverified images from public registries grants whatever that image's build process included the same execution opportunity as any other software supply-chain risk.
- **Keep the host kernel patched** (Chapter 15, applied to the kernel package specifically) — since containers share the host kernel, an unpatched kernel-level container-escape vulnerability is a host-wide risk, not one contained to a single isolated environment the way a VM escape would at least be somewhat more bounded.

📝 **EXERCISE 26**: On a lab system with Docker installed, run `id` and check whether your user is in the `docker` group (Chapter 8.4's `id`/`groups` commands). If so, explain in your own words — connecting explicitly to 26.1's namespace concept — precisely why that group membership is equivalent to host root, rather than just accepting it as a rule to memorize.

### 26.4 seccomp: restricting which syscalls a process can even make

Chapter 25.3 introduced Linux **capabilities** as a way to unbundle root's monolithic privilege into narrow, independently-grantable pieces. **seccomp** (secure computing mode) works at a different, lower layer entirely: instead of controlling *what a process is allowed to do with the privilege it has*, it controls **which syscalls (Chapter 1.2) the process is allowed to make at all** — a direct filter on the kernel/user-space boundary itself.

```
   process wants to make a syscall
            │
            ▼
   seccomp FILTER checks: is this specific syscall on the ALLOWED list?
            │
      allowed?  ──┬── yes ──► syscall proceeds normally
                   └── no ───► process is killed, or the syscall is denied
                                with an error (behavior depends on the filter's action)
```
Docker applies a **default seccomp profile** to every container that blocks a substantial list of syscalls containers essentially never legitimately need (several syscalls related to kernel module loading, raw system reconfiguration, and other host-level operations) — this is a meaningful part of container isolation that exists **independently of, and in addition to**, namespaces (Chapter 26.1) and capabilities (Chapter 25.3). Running a container with `--security-opt seccomp=unconfined` removes this filtering entirely, meaningfully widening the attack surface available to a compromised process inside that container — treat it with the same caution as `--privileged` (Chapter 26.3).

### 26.5 Linux Security Modules: the framework namespaces, capabilities, and seccomp all plug into

Namespaces, capabilities, and seccomp are enforced through a common kernel framework called **LSM (Linux Security Modules)** — a set of hooks the kernel calls at security-relevant decision points (opening a file, sending a signal, making a syscall), which one or more loaded **security modules** can inspect and allow or deny. This is the same framework that **SELinux** and **AppArmor** — covered in full in the next chapter — plug into, enforcing **mandatory access control** policy on top of (not instead of) everything you've learned about traditional Unix permissions (Chapter 7) and namespaces/capabilities here.

```
   traditional Unix permissions (Ch.7)   ┐
   namespaces (Ch.26.1) + capabilities    ├──►  LSM HOOKS  ──►  loaded module(s)
   (Ch.25.3) + seccomp (Ch.26.4)         ┘      (kernel                (SELinux / AppArmor /
                                                   framework)            container runtimes'
                                                                          own LSM policy)

   A container can be denied an action by ANY layer — traditional permissions,
   a missing capability, a seccomp filter, OR an LSM policy — independently.
```

The point to take away now, and the reason this book returns to it in the next chapter: **containers are not "lightweight virtual machines"** — they are a specific combination of kernel-enforced isolation mechanisms (namespaces for *view*, cgroups for *resource limits*, capabilities for *unbundled privilege*, seccomp for *syscall filtering*, and optionally LSM policy for *mandatory access control*), all sharing one kernel underneath (Chapter 26.1). Understanding each layer separately — rather than treating "container" as one opaque security boundary — is exactly what lets you reason correctly about what a container escape actually requires, and what each additional layer of hardening (dropping capabilities, enabling seccomp, adding an LSM profile) is actually buying you.

## Chapter 27: Mandatory Access Control — SELinux and AppArmor

Chapter 26.5 introduced **LSM (Linux Security Modules)** — the kernel framework that namespaces, capabilities, and seccomp all plug into. This chapter covers the two most common LSM-based policy systems you'll encounter on real Linux systems, and — more importantly — the conceptual shift they represent: **everything you've learned about access control so far (Chapter 7's permissions, Chapter 9's sudo) is *discretionary*.** This chapter is about what changes when it isn't.

### 27.1 Discretionary vs. mandatory access control

Every access-control mechanism this book has covered through Chapter 26 is a form of **DAC — Discretionary Access Control**: the **owner of a resource decides** who can access it. If you own a file, you can `chmod 777` it (Chapter 7.5) and grant the whole system access — nothing stops you, because the *discretion* is yours as owner. Even root's power is, in this specific sense, discretionary: root can typically change any permission on the system.

**MAC — Mandatory Access Control** is different in kind, not just degree: a **system-wide policy**, defined separately from file ownership and typically not alterable by an unprivileged process no matter what it owns, additionally restricts what can happen — enforced by the kernel via the LSM hooks from Chapter 26.5, checked **in addition to**, not instead of, ordinary DAC permissions.

```
   REQUEST: process wants to read /etc/shadow

   ┌─────────────────────┐        ┌─────────────────────┐
   │   DAC CHECK (Ch.7)   │  BOTH  │   MAC CHECK (LSM —   │
   │  "does this UID have │  MUST  │  SELinux/AppArmor)   │
   │   permission per the │  PASS  │  "does POLICY allow   │
   │   file's rwx bits?"  │        │   this process TYPE  │
   └──────────┬───────────┘        │   to touch this      │
              │                     │   resource TYPE?"     │
              │                     └──────────┬───────────┘
              ▼                                ▼
           ALLOW ──────────────  both say yes  ──────────────► ACCESS GRANTED
           or DENY ─────────────  either says no ─────────────► ACCESS DENIED
```
The practical consequence that trips people up constantly: **a file can have wide-open DAC permissions (`rwxrwxrwx`) and still be completely inaccessible**, because MAC policy denies it — and the reverse confusion runs the other way too, where an admin "fixes" an access problem by loosening `chmod`/`chown` (Chapter 7) when the actual blocker was MAC policy the whole time. Recognizing *which* layer denied an operation is the single most useful diagnostic skill this chapter teaches (see 27.5, and Chapter 28's troubleshooting methodology).

### 27.2 SELinux (Security-Enhanced Linux)

**SELinux**, used by default on Red Hat-family distros (RHEL, Fedora, CentOS/Rocky/Alma), enforces policy based on **security contexts** — labels attached to every process and every file, specifying a **user, role, type, and (optionally) sensitivity level**. In practice, for the large majority of day-to-day work, the **type** is what matters: policy rules are almost entirely expressed as "type X may perform action Y on type Z" (this is why SELinux's everyday enforcement style is often called **type enforcement**).

```
$ ls -Z /var/www/html/index.html
unconfined_u:object_r:httpd_sys_content_t:s0   index.html
                        └───────┬───────┘
                          the TYPE — this is what
                          policy rules actually key on
```
```
$ ps -eZ | grep httpd
system_u:system_r:httpd_t:s0   1234 ?  httpd
                  └───┬───┘
              httpd's process TYPE — policy says
              httpd_t MAY read httpd_sys_content_t,
              which is exactly why a web server can
              serve files labeled that way
```
**Modes** — check and set with:
```
$ getenforce
Enforcing
$ sudo setenforce 0      # switch to Permissive (LOGS denials, does NOT block them) — for TESTING/diagnosis only
$ sudo setenforce 1        # back to Enforcing
```
- **Enforcing** — policy violations are blocked and logged.
- **Permissive** — policy violations are only **logged**, not blocked — genuinely useful for diagnosing "is SELinux the reason this is failing?" without fully disabling protection, but should not be left this way on a production system.
- **Disabled** — SELinux is off entirely (set in `/etc/selinux/config`, requires a reboot to change).

⚠️ **DANGER**: `setenforce 0` is a common, tempting "make the error go away" shortcut when a service fails mysteriously — resist reaching for it as a fix. Use it, if at all, as a **temporary diagnostic step** (confirm SELinux is/isn't the blocker, then return to `Enforcing` and fix the actual **labeling** or **policy**, per 27.5), never as a permanent workaround.

A very common, specific gotcha: **copying or moving a file can change its type** in ways that break intended access, even when ownership/permissions (Chapter 7) look identical to a working file — e.g., copying a web page into `/var/www/html` from your home directory can leave it labeled with your home directory's default type instead of `httpd_sys_content_t`, causing `httpd_t` to be denied even though `ls -l` shows perfectly normal, permissive Unix permissions. `restorecon -v /path/to/file` resets a file's label to the policy-defined default for its location — often the actual fix behind what looks like a permissions problem.

### 27.3 AppArmor

**AppArmor**, used by default on Debian-family distros (Ubuntu, Debian) and some others, takes a **path-based** approach rather than SELinux's label-based one: policy ("**profiles**") is written per-application, listing the specific files, capabilities, and network access that program is allowed, referenced by **path** rather than by an abstract type attached to the file itself.

```
$ sudo aa-status
apparmor module is loaded.
12 profiles are loaded.
8 profiles are in enforce mode.
4 profiles are in complain mode.
   /usr/sbin/sshd (enforce)
   /usr/sbin/nginx (enforce)
   /usr/bin/man (complain)
```
Modes, directly analogous to SELinux's (27.2) but named differently:
- **enforce** — violations blocked and logged (equivalent to SELinux's Enforcing).
- **complain** — violations only logged, not blocked (equivalent to Permissive) — same diagnostic use case, same caution about leaving it there.

Profiles live under `/etc/apparmor.d/`, one file per confined application, human-readable and directly editable (a real, practical difference from SELinux's more abstract, typically tool-managed policy):
```
/usr/sbin/nginx {
  #include <abstractions/base>
  /var/www/html/** r,
  /var/log/nginx/*.log w,
  network inet stream,
}
```
This says: nginx may read anything under `/var/www/html/`, write to its own log files, and open inet stream (TCP) sockets — and, implicitly, **nothing else** it isn't explicitly granted. Switch a profile's mode with `sudo aa-enforce /path/to/binary` or `sudo aa-complain /path/to/binary`.

### 27.4 SELinux vs. AppArmor — the core distinction, and why it matters practically

```
   SELinux:  LABEL-based                    AppArmor:  PATH-based

   file's TYPE (in its metadata,             file's PATH (as written in
   independent of location)                   the specific profile) is
   is what policy checks                      what policy checks
        │                                            │
        ▼                                            ▼
   move the file elsewhere?                    move the file elsewhere?
   type travels WITH it (mostly) —              profile rule for the OLD
   but a copy can pick up the                   path no longer applies —
   DESTINATION's default type                   may now be UNRESTRICTED
   (see restorecon, 27.2)                       at the new path entirely
```
Neither is strictly "better" — they express different tradeoffs (SELinux: more precise and portable across renames/moves, steeper learning curve, more machinery; AppArmor: more approachable and directly readable, but a profile's protection is tied to a specific path). 🧭 **VERIFY which one your system uses, or whether either is active at all** — running both simultaneously is neither supported nor meaningful, and plenty of systems (including many minimal/embedded and some non-default configurations of major distros) run with **neither active**:
```
$ getenforce 2>/dev/null || echo "SELinux not present/active"
$ sudo aa-status 2>/dev/null || echo "AppArmor not present/active"
```

### 27.5 Diagnosing a MAC denial

This is where Chapter 27.1's "which layer denied it" question becomes a concrete workflow — and it previews the systematic diagnostic habit Chapter 28 builds out fully.

```
   Something is unexpectedly denied.

   1. Check DAC first (Ch.7): ls -l, ls -ld on every directory in the path,
      id (Ch.8) for the acting user — rule out ordinary permissions.
            │  DAC looks fine, still denied?
            ▼
   2. Check MAC mode: getenforce / aa-status — is it even Enforcing/enforce?
      (If Permissive/complain or absent, MAC is NOT your blocker.)
            │  Enforcing and still denied?
            ▼
   3. Check MAC-specific logs (below) for a DENIED entry matching the
      timeframe and resource — this tells you EXACTLY which policy rule
      (or missing label) is responsible.
```
- **SELinux**: denials are logged via `auditd` (Chapter 24.4) — search with `sudo ausearch -m avc -ts recent`, or use `sealert -a /var/log/audit/audit.log` (from the `setroubleshoot` package, if installed) for a human-readable explanation and suggested fix.
- **AppArmor**: denials appear in the kernel log / `journalctl -k` (Chapter 24.2) or `dmesg`, each line tagged `apparmor="DENIED"`, naming the profile, the path, and the specific permission that was refused.

🔐 **SECURITY**: Beyond troubleshooting your *own* legitimate work, this same denial log is one of the highest-signal places to look during incident response on a MAC-enabled system — a process attempting an action its policy denies (a web server process trying to read `/etc/shadow`, spawn a shell, or write outside its expected content directory) generates exactly this kind of log entry, often catching exploitation attempts that would otherwise succeed under DAC permissions alone. A hardened, correctly-labeled/profiled system with SELinux or AppArmor in enforcing/enforce mode is a meaningfully harder target than DAC permissions alone provide — this is precisely why disabling MAC "to make things easier" (27.2's `setenforce 0` warning) gives up a real layer of defense, not a redundant one.

📝 **EXERCISE 27**: 🧭 **VERIFY** which MAC framework (if any) your lab system runs, using the commands in 27.4. If SELinux: switch to Permissive, attempt an action you'd expect it to normally block (research a simple, safe example for your distro — e.g., serving a file from a non-standard directory via a package like `httpd`/`nginx`), confirm it now succeeds, check `ausearch -m avc -ts recent` for the denial that *would* have fired, then return to Enforcing. If AppArmor: run `sudo aa-status`, pick one enforced profile, read its file under `/etc/apparmor.d/`, and identify exactly what it does and doesn't permit. *Expected observation*: you should be able to point to the specific log line or profile rule that explains the access decision, not just observe that something was allowed or denied. *Common mistake*: concluding "SELinux/AppArmor isn't doing anything" just because DAC permissions alone were sufficient for your test action — that only tells you MAC didn't need to intervene for *that specific* action, not that it's inactive or ineffective.

---

## Chapter 28: Troubleshooting Methodology

Every chapter so far has taught you *what a tool shows*. This chapter is about *how to think* when something is broken and you don't yet know which layer the problem lives in — a distinct skill from knowing individual commands, and one this book has been building toward since Chapter 6's first enumeration instinct. Everything here is a synthesis; no new commands are introduced that earlier chapters haven't already covered in depth.

### 28.1 Why "just try things" doesn't scale, and what replaces it

An unstructured approach to a failure ("try restarting it," "try `chmod 777`," "try disabling the firewall") tends to either not find the real cause, or "fix" the symptom while introducing a new problem (an over-permissive `chmod`, a disabled security control) that outlasts the original issue. A **systematic** approach instead works through the system in **layers**, from the most specific/local cause toward the most general/distant one — or vice versa — ruling out entire categories at each step rather than guessing individual fixes.

```
                     "It doesn't work." — but WHERE, exactly, is "it" failing?

   ┌──────────────────────────────────────────────────────────────────┐
   │  1. Is the PROCESS even running?           (Ch.14)                │
   │  2. Is the SERVICE healthy per systemd?      (Ch.14.4)             │
   │  3. Is it LISTENING on the port you expect?    (Ch.19.4)            │
   │  4. Do PERMISSIONS/OWNERSHIP allow the access?  (Ch.7)               │
   │  5. Does MAC policy allow it (if active)?         (Ch.27)             │
   │  6. Is the NETWORK PATH actually reachable?         (Ch.18, 19)        │
   │  7. Is DNS resolving what you think it's resolving?  (Ch.18.8)          │
   │  8. What do the LOGS say, precisely, at that timestamp? (Ch.24)          │
   └──────────────────────────────────────────────────────────────────┘

   Work through these in order for a NEW problem; jump directly to the
   layer you suspect for a FAMILIAR one — but always VERIFY, don't assume.
```

### 28.2 Layer 1–2: is it even running, and is systemd happy with it?

```
$ systemctl status <service>          # Chapter 14.4 — Active: running? failed? Recent log excerpt included.
$ ps aux | grep <process-name>          # Chapter 14.2 — confirm a PROCESS actually exists, independent of what systemd believes
```
A mismatch between these two is itself informative: a process running but systemd showing `failed` (or vice versa) tells you the *service definition* (Chapter 14.5's unit file) may not match reality — perhaps it was started manually outside systemd's management, or crashed and was replaced by something else.

### 28.3 Layer 3: is it listening where, and on what, you expect?

```
$ ss -tulnp                             # Chapter 19.4 — is the port open at all? bound to WHICH address (18.10's wildcard-vs-loopback distinction)?
```
Recall Chapter 19.4's core analyst questions — reapply them as a *troubleshooting* checklist, not just an audit one: does the owning process match what you expect? Is it bound to `127.0.0.1` when you actually need it reachable from the network (or the reverse — bound to `0.0.0.0` when you meant to restrict it)? A "connection refused" almost always means **nothing is listening there at all** (rule out layers 1–2 first); a "connection timed out" more often points toward layers 6–7 (network path) or a firewall (Chapter 22) silently dropping the packets rather than rejecting them.

### 28.4 Layer 4–5: DAC permissions, then MAC policy

```
$ ls -l /path/to/resource                # Chapter 7 — owner, group, mode
$ id                                       # Chapter 8 — YOUR uid/gid/groups, or the SERVICE ACCOUNT's if it's a service failing
$ namei -l /full/path/to/resource            # walks EVERY directory in the path, showing permissions at each level —
                                              # catches the classic mistake of checking only the FINAL file's permissions
                                              # while an intermediate directory lacks the traversal (x) bit from Ch.7.4
```
If DAC permissions look completely correct and the denial persists, that's precisely the signal to move to **MAC** (Chapter 27.5's diagnostic flow) rather than continuing to adjust `chmod`/`chown` — widening DAC permissions further will not fix a MAC-layer denial, and only weakens the DAC layer for no benefit.

### 28.5 Layer 6–7: is the network path actually there, and does DNS agree with reality?

```
$ ip addr show                            # Chapter 18.1 — does THIS machine have the address/interface you think it does?
$ ip route show                            # Chapter 18.5 — is there a route to the destination at all?
$ ping -c 3 <target>                        # Chapter 19.1 — basic reachability (remember: no reply ≠ definitely down, Ch.19.1)
$ ip neigh show                              # Chapter 18.7 — for LOCAL-segment targets, did ARP actually resolve a MAC?
$ dig <hostname>                              # Chapter 19.3 / 18.8 — is the NAME resolving to the IP you expect?
$ cat /etc/hosts                               # Chapter 18.8 — rule out a stale static override BEFORE blaming DNS
$ resolvectl status 2>/dev/null                 # Chapter 18.8 — confirm which resolver is ACTUALLY being used
```
A huge fraction of "it works from one machine but not another" problems are DNS returning a different, stale, or unexpected answer on the failing machine — always confirm what name is actually resolving to what address **on the specific machine having the problem**, rather than assuming DNS is uniform across your environment.

### 28.6 Layer 8: what do the logs say, precisely, at that timestamp?

By the time you reach this layer, you should already have a reasonably narrow hypothesis from layers 1–7 — logs (Chapter 24) confirm or refute it with specifics, rather than being the first place to go fishing:

```
$ journalctl -u <service> --since "10 min ago"     # Chapter 24.2
$ journalctl -k --since "10 min ago"                 # kernel messages — Ch.24.2, catches driver/hardware/some MAC denials
$ sudo ausearch -m avc -ts recent 2>/dev/null          # Chapter 27.5 — SELinux denials, if applicable
$ grep -i denied /var/log/kern.log 2>/dev/null           # Chapter 27.5 — AppArmor denials, if applicable
```

### 28.7 Verification after every fix — closing the loop

Every fix you make deserves the same scrutiny you applied to finding the problem: **confirm the change actually took effect, at the layer you changed it, not just that the original symptom went away.** This isn't optional diligence — a fix that "seems to work" but didn't actually apply the way you think (a service that needed a restart and didn't get one, Chapter 14.4; a firewall rule added to the wrong chain, Chapter 22.3; a mount that didn't persist, Chapter 16.2) will silently resurface, often at a worse moment.

```
   change made  ──►  VERIFY at the layer you changed  ──►  VERIFY the original symptom is gone

   permission change (Ch.7)    →  ls -l again — does the string actually show what you set?
   service change (Ch.14)      →  systemctl status again — Active AND the config you expect?
   mount (Ch.16)                →  df -h / mount — is it ACTUALLY mounted, not just in fstab?
   firewall rule (Ch.22)         →  ufw status / iptables -L again — is the rule THERE, in the
                                     right chain, in the right ORDER relative to other rules?
   MAC policy/label change (Ch.27) → getenforce/aa-status, re-attempt the denied action directly
```
🧭 **VERIFY** is not a one-time habit for a handful of chapters — by this point in the book it should be your default reflex after *any* change to a running system, security-relevant or not.

### 28.8 A complete worked example

*Symptom*: "I can't SSH into my web server anymore."

```
1. Process/service (Ch.14):    systemctl status sshd  →  active (running). Not this.
2. Listening (Ch.19.4):        ss -tulnp | grep :22   →  LISTENING on 0.0.0.0:22. Not this.
3. DAC (Ch.7):                 n/a for SSH daemon startup itself at this stage.
4. MAC (Ch.27):                getenforce → Permissive. Not blocking anything right now.
5. Network path (Ch.18-19):    ping <server-ip>  →  no reply.
                                traceroute <server-ip>  →  stops at your own gateway.
   → the problem isn't SSH, sshd, or the server AT ALL — it's the network path
     between you and it, and probably closer to YOUR end than the server's.
6. Logs:                       not reached — the hypothesis is already narrow and
                                confirmed at layer 5; chasing sshd's logs would have
                                been time spent on the wrong layer entirely.
```
This is the payoff of working in layers rather than guessing: two minutes of systematic checking (layers 1, 2, 5) ruled out SSH, the service, and the server, and pointed precisely at the network path — without ever touching `sshd_config` (Chapter 21.4), which had nothing to do with the problem.

📝 **EXERCISE 28**: On a lab VM, deliberately break something using only techniques already covered in this book (stop a service with `systemctl stop`, revoke a directory's execute bit with `chmod`, add a bogus `/etc/hosts` entry, or add a `deny` firewall rule) **without telling yourself in advance which layer you broke**. Then work through 28.1's checklist from the top, layer by layer, writing down what each check showed, until you identify and fix the actual cause. *Expected observation*: you should be able to point to the exact command output that told you which layer was responsible. *Common mistake*: jumping straight to the layer you *assume* is broken based on the symptom's surface appearance (assuming "can't connect" always means firewall, or "permission denied" always means DAC) — the whole point of this chapter is that the same symptom can originate at almost any layer, and only systematic checking tells you which one it actually was this time.

---

## Chapter 29: File Integrity, Timestamps, and Forensics Basics

The final depth chapter, tying together inodes (Chapter 3), permissions (Chapter 7), and logging (Chapter 24) into the specific discipline of examining evidence on a filesystem.

### 29.1 The three timestamps, precisely

```
        mtime                atime                  ctime
   (content changed)     (last READ/opened)    (METADATA changed —
        │                     │                 perms, owner, OR content)
        ▼                     ▼                      ▼
   what `ls -l`          often disabled          what an attacker
   shows by default       for performance         CANNOT fake with
                                                    plain `touch`
```

Every inode (Chapter 3.2) actually tracks **three** distinct timestamps, commonly confused:

- **`mtime`** (modification time): when the file's **content** was last changed. What `ls -l`'s default timestamp column shows.
- **`atime`** (access time): when the file was last **read/opened**. Often disabled or reduced-precision on modern systems (`noatime`/`relatime` mount options — Chapter 16.2) for performance reasons, since updating this on every single read is expensive at scale — an important caveat: don't assume `atime` is reliably tracked on every system you investigate.
- **`ctime`** (change time — **not** "creation time," a very common and important misconception): when the inode's **metadata** was last changed — permissions (`chmod`), ownership (`chown`), or the content itself (which also updates `ctime`, since modifying content changes metadata like size too). Critically, `ctime` **cannot be directly, arbitrarily set** by a normal user the way `mtime`/`atime` can via `touch` — it's automatically updated by the kernel whenever the inode changes, which makes it a comparatively more trustworthy indicator during investigation.

View all three with `stat filename`:
```
$ stat notes.txt
  File: notes.txt
  Size: 82        Blocks: 8    IO Block: 4096 regular file
Access: 2026-08-20 09:15:03
Modify: 2026-08-20 09:10:11
Change: 2026-08-20 09:10:11
```

🔐 **SECURITY — timestomping**: An attacker with sufficient privilege can use `touch -r reference_file target_file` (Chapter 3.4) to copy `mtime`/`atime` from a legitimate, innocuous file onto a malicious one, disguising when it was actually placed — a technique called **timestomping**. Because `ctime` cannot be forged the same direct way, a forensic red flag is a file whose `ctime` is *inconsistent* with its `mtime` in a way that doesn't match ordinary editing behavior (e.g., `mtime` claiming a file is a year old while `ctime` shows metadata changed moments ago) — exactly the kind of discrepancy `stat`, understood at this level of precision, is used to catch.

### 29.2 File integrity: hashing

A **cryptographic hash function** (Chapter 8.3 introduced the concept for passwords; here applied to whole files) takes arbitrary input data and produces a fixed-length output (a **hash** or **digest**) with the property that any change to the input, however tiny, produces a completely different, unpredictable output — making hashes ideal as a compact "fingerprint" for detecting whether a file has changed at all.

```
$ sha256sum /bin/ls
a1b2c3...  /bin/ls
```
`md5sum` also exists and is faster but **cryptographically broken** for security purposes (deliberate hash collisions are practical to construct) — acceptable for basic accidental-corruption checks, but `sha256` (or stronger) should be used for anything security-relevant, including file-integrity monitoring.

**File Integrity Monitoring (FIM)** tools (AIDE and Tripwire are the classic examples) work by taking a baseline hash (and metadata snapshot) of critical system files when the system is known-good, then periodically re-hashing and comparing — any mismatch flags that the file changed, catching exactly the kind of tampering (a swapped `/bin/ls` that hides malicious files from directory listings, a modified `sshd` binary with a backdoor) that a purely permissions-based or log-based view might miss entirely, connecting directly back to the "why is a binary in the wrong place" instinct from Chapter 2.2.

### 29.3 A minimal forensic mindset, tying the book together

When examining a potentially compromised or suspicious Linux system, the questions you now know how to ask, and precisely which tool answers each one:

- *What changed, and when?* — `stat` (29.1), `find -newer`/`-mtime` (6.2), `journalctl --since` (24.2).
- *Who did it?* — UID/owner fields (7.2, 8.1), `auth.log`/`journalctl -u sshd` for login attribution (24.3), `auditd` for syscall-level attribution (24.4).
- *What is running right now that shouldn't be?* — `ps`/`htop` (14.2), cross-referenced with `/proc/<PID>/exe` (16.3) to catch disguised process names.
- *What's listening on the network that shouldn't be?* — `ss -tulnp` (19.4), `lsof -i` (19.7).
- *How is it persisting?* — cron/systemd timers (14.6), systemd unit files (14.5), SUID/capability-bearing binaries (7.8, 25.3), `authorized_keys` entries (21.2), `sudoers` entries (9.3).
- *Has evidence been tampered with?* — timestamp consistency (29.1), log gaps (24.6), hash mismatches against known-good baselines (29.2).

This closing list is deliberately not new material — it is a map back onto everything this book already taught, organized as questions instead of chapters, which is exactly the mental shift this book has been building toward from Chapter 0 onward: from "I know individual Linux commands" to "I can investigate a Linux system."

### 29.4 Order of volatility: what to collect first, and why

Every technique in this chapter — timestamps, hashing — assumes the evidence is still there to examine. In a **live** investigation (a system you're actively responding to, not one already powered off), the *order* in which you collect evidence matters, because some evidence disappears faster than other evidence, and collecting the durable stuff first while ignoring the fragile stuff can mean losing it forever. This principle is called the **order of volatility**, and it's a foundational forensics concept independent of any specific Linux tool.

```
   MOST volatile (collect FIRST — gone in seconds/on reboot)
        │
        ▼
   CPU registers, cache                    (essentially inaccessible without
                                             specialized tooling — mentioned
                                             for completeness, not practical here)
   RAM contents                             (running processes, Chapter 14.2;
                                             network connections, Chapter 19.4;
                                             decrypted data that only exists
                                             in memory)
   Network state                             (active connections — Chapter 19.4's
                                              `ss`, Chapter 18.7's ARP/neighbor table)
   Running process state                       (Chapter 14.2, Chapter 16.3's /proc)
   Temporary filesystem contents                 (/tmp, Chapter 2.2 — often cleared
                                                   on reboot)
   Disk contents                                    (persists across reboot —
                                                       what most of this chapter
                                                       has focused on)
   Log files shipped to a remote                       (Chapter 24.6 — the MOST
   collector                                            durable, precisely because
        │                                               it survives even the local
        ▼                                               disk being wiped)
   LEAST volatile (can wait — durable)
```

The practical consequence for how you *sequence* an investigation: if a system is still running and you have a genuine reason to believe rebooting or shutting it down would lose something important (an active malicious connection, a process that only exists in memory, a decrypted volume), capture that volatile state (Chapter 14.2's `ps`, Chapter 19.4's `ss`, Chapter 16.3's `/proc` inspection) **before** anything that requires a reboot or extended downtime — including, notably, before running a full disk image if that process would take the system offline for hours. Conversely, once you've captured what's fragile, the disk-level evidence (Chapter 29.1–29.2) will still be there — there's no rush, and rushing disk-level work at the expense of volatile capture is how real, un-recoverable evidence gets lost.

🔐 **SECURITY**: two specific Linux artifacts back this principle directly: `/var/log/wtmp` and `/var/log/btmp` are the actual on-disk files behind the `last`/`lastb` commands from Chapter 8.6 — durable, disk-based, and reasonably low on the volatility order; **live network connections and in-memory-only process state** are not backed by any file at all and vanish the moment the process exits or the system reboots, which is exactly why Chapter 28's troubleshooting layers (process/service state before logs) and this chapter's volatility order point in the same direction: **check what's fragile before what's durable**, every time, not out of habit but because the durable evidence will still be waiting for you afterward and the fragile evidence won't.
📝 **EXERCISE 29**: On your lab VM, pick any file, note its three timestamps with `stat`, modify it with `touch`, and observe exactly which timestamps changed and which didn't. Then compute its `sha256sum`, modify one byte of its content, and recompute the hash — confirm the two hashes are completely different despite the tiny change, directly observing the avalanche property that makes hashing useful for integrity checking.

---

### 🧪 Mini-Lab: End of Part VIII — "Full mini incident response"

**Objective**: Combine logging, privilege-escalation awareness, container/MAC concepts, and the Chapter 28 troubleshooting methodology into one realistic, layered investigation — the closest this book gets to a genuine capstone before the final reference material.

**Scenario**: You're told "something happened on this box in roughly the last hour" with no further detail, and asked to reconstruct what you can and assess the system's overall hardening posture.

**Environment assumptions**: A lab VM with `sudo`. If you completed earlier mini-labs on the same VM, this one can build on that history; otherwise, generate a small amount of realistic activity first (a few SSH logins, a cron job, a package install) to have something to find.

**Tasks**:
1. Using `journalctl --since "1 hour ago"` and `grep -E "Accepted|Failed" /var/log/auth.log` (or your distro's equivalent), reconstruct a timeline of authentication events.
2. Check for persistence mechanisms: every user's crontab, `/etc/cron.d/*`, and `systemctl list-timers` (Chapter 14.6).
3. Run a SUID/capability sweep: `find / -perm -4000 -type f 2>/dev/null` and `getcap -r / 2>/dev/null` (Chapter 25).
4. Check whether SELinux or AppArmor is active and in which mode (Chapter 27.4) — note what this does and doesn't tell you about the findings above.
5. If Docker or another container runtime is installed, check whether your user is in a group equivalent to host root (Chapter 26.2).
6. Using Chapter 28's layered troubleshooting checklist, pick ONE thing that looks even slightly unexpected from steps 1–5 and work it down to a root cause rather than leaving it as an open question.
7. Verify file integrity on one sensitive file (e.g., `/etc/passwd` or your own script from an earlier lab) with `sha256sum`, and note the result for future comparison.

**Hints**: Not finding anything alarming is a completely valid, common outcome — the point of this lab is the *process* of working through each layer systematically, not manufacturing a finding.

**Expected observations**: A written timeline (even a short one) covering at least authentication events and any scheduled tasks you found, plus a one-paragraph note on the system's current MAC posture and whether traditional DAC permissions alone would have caught what MAC did (or didn't).

**Common mistakes**: Treating "I didn't find anything obviously malicious" as "I didn't need to check" — the checks themselves, and being able to say confidently what you *did* rule out, are the actual skill being practiced here.

**Concepts reinforced**: Chapter 24 (logging), Chapter 25 (privilege escalation), Chapter 26 (containers), Chapter 27 (MAC), Chapter 28 (troubleshooting methodology), Chapter 29 (file integrity) — effectively the entire "Visibility and Depth" part, applied together.
---

## Part IX — Reference

## Chapter 30: Distro/Kernel Enumeration and System Fingerprinting

This short chapter is placed last deliberately: fingerprinting an unfamiliar system is usually the **very first practical action** you take when you land on one (a new lab box, a CTF target, a system you've just been asked to assess) — but it's placed here in the *learning order* because every field it reports (kernel version, distro family, shell, architecture) only became meaningful once you understood what it was describing in earlier chapters.

### 30.1 Identifying the distribution

```
$ cat /etc/os-release
NAME="Ubuntu"
VERSION="22.04.3 LTS (Jammy Jellyfish)"
ID=ubuntu
ID_LIKE=debian
VERSION_ID="23.04"
```
`/etc/os-release` is the modern, standardized cross-distro file for exactly this purpose — present on essentially every current distro, and preferred over older, distro-specific alternatives like `/etc/lsb-release` or distro-named release files (`/etc/debian_version`, `/etc/redhat-release`) which still exist for compatibility but are less consistently structured. `ID_LIKE` is particularly useful: it tells you which *family* (Chapter 1.4) a less-common distro is derived from, letting you correctly guess its package manager and file conventions even if you've never used that specific distro before.

### 30.2 Identifying the kernel

```
$ uname -a
Linux hostname 5.15.0-91-generic #101-Ubuntu SMP ... x86_64 x86_64 x86_64 GNU/Linux
```
Fields, left to right: kernel name (`Linux`), hostname, **kernel version** (`5.15.0-91-generic` — the version relevant to Chapter 25.2's "keep the kernel patched" advice, and the first thing checked against known kernel-exploit databases during an authorized privilege-escalation assessment), build details, and **architecture** (`x86_64` — the CPU instruction set; you'll also encounter `aarch64`/`arm64` on ARM systems, relevant when a downloaded binary or compiled exploit needs to match the target architecture exactly).

`uname -r` prints just the kernel release string alone, useful for scripting.

### 30.3 Shell and environment

```
$ echo $SHELL              # the shell configured as your DEFAULT login shell (from /etc/passwd, Chapter 8.2) — NOT necessarily what's currently running
$ echo $0                    # the NAME of the CURRENTLY RUNNING shell/script (Chapter 12.2) — can differ from $SHELL if you launched a different shell manually
$ ps -p $$                    # authoritative: show the actual process currently running as your shell, using $$ (your shell's own PID, from Chapter 16.4's exercise)
```

📝 **EXERCISE 30**: On any Linux system available to you, run `cat /etc/os-release`, `uname -a`, and `echo $SHELL`, and write one sentence per output line explaining exactly what it tells you and why a security assessor would care — you should be able to answer this entirely from material already covered in this book, without looking anything up.

---

## Appendix A: Command Reference

A single-page index, grouped by the chapter that teaches it in depth — use this for revision, not first-time learning.

| Command | Chapter | One-line purpose |
|---|---|---|
| `pwd`, `cd`, `ls` | 2 | Navigation |
| `mkdir`, `touch`, `cp`, `mv`, `rm`, `ln` | 3 | File/directory manipulation, links |
| `chattr`, `lsattr` | 3 | Immutable/extended attributes, beyond rwx |
| `cat`, `less`, `head`, `tail` | 5 | Viewing files |
| `nano` | 5 | Simple terminal editing |
| `vim` — modes, basic motion/edit/save (`hjkl i a Esc dd yy p x u :wq :q!`), `:w !sudo tee %` | 5 | Survival-level modal editing; full grammar, text objects, macros in Appendix F |
| `grep` (`-E -P -o -v -w -r -n -c -m -f`), full BRE/ERE regex | 6 | Search inside text, pattern extraction |
| `sed`, `awk` | 6 | Stream editing and field-based text processing |
| `find` | 6 | Search the filesystem by properties |
| `locate`, `updatedb` | 6 | Fast indexed filename search |
| `xargs`, `tee`, `<(...)` process substitution | 4 | Turning pipelines into commands, splitting output |
| `chmod`, `chown`, `chgrp`, `umask` | 7 | Permissions and ownership |
| `setfacl`, `getfacl` | 7 | Access Control Lists |
| `useradd`, `usermod`, `userdel`, `passwd`, `su`, `id`, `groups` | 8 | Users and groups |
| `last`, `lastb`, `lastlog`, `who`, `w`, `chage` | 8 | Login history and account aging |
| `sudo`, `visudo` | 9 | Privilege elevation |
| `export`, `alias`, `source`, `history` | 10 | Shell environment and command history |
| `jobs`, `fg`, `bg`, `kill`, `nohup` | 11 | Job control and signals |
| `<<DELIM` heredocs, `<<<` herestrings | 11 | Inline multi-line/single-line stdin |
| `lsmod`, `modprobe`, `modinfo` | 1 | Kernel modules |
| `update-grub`, `grub2-mkconfig`, `grub-mkpasswd-pbkdf2` | 13 | Boot process and GRUB |
| `ps`, `htop`, `systemctl`, `journalctl`, `crontab`, `systemd-analyze security` | 14 | Processes, services, and unit-file sandboxing |
| `apt`, `dnf`, `pacman`, `dpkg` | 15 | Package management |
| `df`, `du`, `lsblk`, `mount`, `umount` | 16 | Disks and mounts |
| `cryptsetup` | 16 | LUKS/dm-crypt disk encryption |
| `tar`, `gzip`, `zip`/`unzip` | 17 | Archiving and compression |
| `ip`, `ifconfig` (legacy) | 18 | Interfaces and addressing |
| `ping`, `traceroute`, `dig`, `nslookup`, `ss`, `netstat` (legacy), `curl`, `tcpdump`, `lsof`, `nc` | 19 | Network investigation |
| `ssh`, `ssh-keygen`, `scp`, `sftp`, `ssh -L/-R/-D` tunneling | 21 | Remote access and pivoting |
| `ufw`, `iptables`, `nft`, `firewall-cmd` | 22 | Firewalls |
| `fail2ban-client` | 23 | Brute-force protection |
| `logrotate` | 24 | Log retention |
| `getenforce`, `setenforce`, `restorecon`, `ausearch -m avc`, `aa-status`, `aa-enforce`/`aa-complain` | 27 | SELinux and AppArmor (mandatory access control) |
| `namei -l`, `resolvectl status`, `ip neigh` | 28 | Systematic troubleshooting across layers |
| `stat`, `sha256sum` | 29 | Forensics, integrity, and order of volatility |
| `uname`, `cat /etc/os-release` | 30 | System fingerprinting |

---

## Appendix B: Conceptual Map

How the major pillars of this book connect — read top to bottom as "depends on":

```
Kernel & user space (1)
        │
        ▼
Filesystem hierarchy & paths (2) ──► Inodes, links (3) ──► Streams & pipes (4)
        │                                                        │
        ▼                                                        ▼
Permissions & ownership (7) ◄── Viewing/editing (5), grep/find (6)
        │
        ▼
Users, groups, sudo, PAM (8-9)
        │
        ▼
Shell config, expansion, scripting (10-12)
        │
        ▼
Boot process & GRUB (13)
        │
        ├──────────────► Processes, systemd, packages, disks, archives (14-17)
        │                         │
        ▼                         ▼
Networking fundamentals (18) ──► Investigation tools (19) ──► Tor/Proxychains (20)
        │
        ▼
SSH (21) ──► Firewalls (22) ──► Fail2Ban (23)
        │
        ▼
Logging & monitoring (24)
        │
        ├──────────────► Privilege escalation & capabilities (25)
        ├──────────────► Containers & virtualization (26) ──► Mandatory access
        │                                                      control: SELinux/
        │                                                      AppArmor (27)
        ├──────────────► Troubleshooting methodology (28) ◄── draws on ALL of
        │                                                      the above layers
        └──────────────► File integrity & forensics (29)
                                  │
                                  ▼
                    System enumeration methodology (30, Appendix C)
```

---

## Appendix C: Enumeration Methodology Checklist

A consolidated, repeatable checklist for approaching any authorized Linux system — your own lab, a CTF box, or a system you've been engaged to assess. Every line references the chapter that explains *why* it matters.

**System identity**
- [ ] `cat /etc/os-release`, `uname -a` (30) — distro, kernel version, architecture
- [ ] `hostname` — machine name

**Boot-time posture** (physical/console access scenarios)
- [ ] Check whether a GRUB password is set (13.6) — an unset one means physical access bypasses every control below it
- [ ] Confirm Secure Boot status if UEFI (13.2) — relevant to bootkit/rootkit resistance

**Identity and privilege**
- [ ] `id`, `groups` (8) — your current UID/GID and group memberships
- [ ] `sudo -l` (9) — what you're permitted to run elevated, and how
- [ ] `cat /etc/passwd` (8.2) — enumerate accounts, shells, and UID-0 entries
- [ ] `find / -perm -4000 -type f 2>/dev/null` (7.8, 25) — SUID binaries
- [ ] `getcap -r / 2>/dev/null` (25.3) — capability-bearing binaries
- [ ] `getenforce` / `sudo aa-status` (27.4) — is a MAC framework active, and in which mode

**Filesystem**
- [ ] `find / -writable -type d 2>/dev/null` — world/group-writable directories
- [ ] `echo $PATH` and check each directory's writability (10.2, 25.2) — PATH hijack risk
- [ ] `find / -mtime -N 2>/dev/null` (6.2) — recently modified files, tuned to your incident window

**Processes and services**
- [ ] `ps aux`, `systemctl list-units --type=service --state=running` (14) — what's actually running
- [ ] `systemctl list-timers`, `crontab -l` for each user, `/etc/cron.d/*` (14.6) — scheduled persistence vectors

**Network**
- [ ] `ip addr show`, `ip route show` (18) — addressing and routing
- [ ] `ss -tulnp` (19.4) — listening services, bound interface, owning process
- [ ] `cat /etc/hosts`, `resolvectl status` (18.8) — static overrides and the real resolver in use
- [ ] `sudo ufw status verbose` / `iptables -L -v -n` (22) — firewall posture

**Remote access**
- [ ] `cat /etc/ssh/sshd_config` (21.4) — `PermitRootLogin`, `PasswordAuthentication`, `AllowUsers`
- [ ] `~/.ssh/authorized_keys` for every user's home directory (21.2) — unexpected key entries

**Logging and integrity**
- [ ] `journalctl -p err -b` (24.2) — recent errors this boot
- [ ] `grep -E "Accepted|Failed" /var/log/auth.log` (24.5) — authentication history
- [ ] `stat` on any suspicious file, cross-checking `mtime`/`ctime` consistency (29.1)

---

## Appendix D: Practical Labs

Four cumulative labs, deliberately combining concepts across multiple chapters. Do these on a VM/CTF environment you own or are authorized to use. (These are broader, end-of-book capstone labs; shorter mini-labs tied to each Part appear inline throughout the book, right after that Part's chapters.)

**Lab 1 — "The misconfigured server" (Chapters 7–9, 21–23)**
Set up a lab VM. Create two users. Deliberately misconfigure one thing at a time — an overly permissive `sudoers` entry, a world-writable script referenced by root's crontab, SSH with password auth still enabled and no `Fail2Ban` — and, as a *separate* exercise, find and fix each one using only the audit commands from Appendix C. This builds the "misconfigure, then rediscover" loop that's the fastest way to internalize *why* each hardening step exists.

**Lab 2 — "Reconstruct the timeline" (Chapters 6, 14, 19, 24, 29)**
On a lab VM, simulate a benign "incident": SSH in from a second terminal a few times (some with a deliberately wrong username to generate failures), create and run a small script via cron, and touch a few files with altered timestamps. Then, from a fresh terminal, using **only** Appendix C's checklist and no memory of what you just did, reconstruct as much of the timeline as you can — who connected, when, what ran, what changed.

**Lab 3 — "Bandit-style privilege chain" (Chapters 6, 7, 9, 12, 25)**
This book referenced OverTheWire's **Bandit** wargame in its original brief — it is genuinely one of the best free, legal, structured environments to practice exactly the skills in Chapters 2–9 and 25, level by level, against a real (intentionally vulnerable) remote SSH server, with each level requiring you to find a password using file-search, permissions, or basic scripting knowledge to `ssh` into the next level. Complete Bandit levels 0 through at least 15, keeping notes on which chapter of this book each level's solution came from — you'll find nearly every level maps directly onto material here.

**Lab 4 — "Physical access wins" (Chapter 13)**
On a lab VM only, boot normally and confirm you can reach a root shell via single-user/rescue mode with no password, exactly as Chapter 13.6 describes. Then set a GRUB password, reboot, and confirm the same path now demands authentication. Finally, write one paragraph connecting this specific gap back to Appendix C's "Boot-time posture" checklist and to the least-privilege discussion in Chapter 9.1 — why does a control that's entirely absent before the kernel even loads matter for a system whose *normal* access controls (Chapters 7–9) you've otherwise spent this whole book learning to trust?

---

## Appendix E: Progression Roadmap

Where to go once you've internalized this book, roughly in order of natural next step:

1. **Go further with Bash automation** — `getopts` for proper argument parsing, writing idempotent scripts (safe to re-run), and packaging your enumeration scripts as reusable tools now that Chapter 12.7–12.12 has given you the error-handling, validation, and ShellCheck habits to do it safely.
2. **Complete OverTheWire's Bandit fully**, then move to their other wargames (Natas for web, Krypton for crypto) as your interests specialize.
3. **Learn `nmap` in depth** — this book taught you *why* port scanning works (Chapter 18.4, 19) but not the tool itself in detail; it's the natural next practical step, directly building on Chapter 19's foundation.
4. **Study Wireshark** as the GUI counterpart to `tcpdump` (19.6) for deeper packet analysis.
5. **Pursue a structured cert path** aligned with your CDS/armed-forces cybersecurity goal — CompTIA Linux+/Security+ as a foundation, then OSCP-track material (which assumes almost exactly this book's content as a prerequisite) once you want a rigorous, hands-on offensive-security credential.
6. **Go deeper on one specialization** from what this book only introduced: `auditd` and SIEM tooling if defense/SOC work interests you most; `iptables`/`nftables` and network segmentation if infrastructure security; container/Kubernetes security (building directly on Chapter 26) if cloud-native environments are your target.
7. **Read source, not just docs**, for at least one tool you use constantly (`grep`, `ss`, or similar) — understanding how a familiar tool is actually implemented deepens the mental model this entire book has been building.

You now have a complete, dependency-ordered map of Linux from first principles through security-relevant depth. Return to any chapter as a reference as you continue — but you should no longer need to leave this document to understand anything it covers.

---

## Appendix F: Vim In Depth

Chapter 5.2 gave you enough vim to survive: modes, basic movement, save/quit, and the `sudo`-save trick. This appendix is the full picture — the operator+motion grammar, text objects, visual mode, search-and-replace, and macros that turn vim from "an editor I can escape" into a genuinely fast tool for the kind of repetitive, structured editing security work involves constantly (cleaning up exported logs, reformatting IOC lists, editing config files under time pressure). Read it whenever you're ready; nothing later in this book depends on it.

### Vim's mental model: modes as a state machine

Everything confusing about vim at first resolves once you stop thinking of it as "a text editor with weird shortcuts" and start thinking of it as a **state machine**: at any moment you are in exactly one **mode**, and the *same key* does something completely different depending which mode you're in. `d` in Normal mode starts a delete operation; `d` in Insert mode just types the letter "d." This is the single idea underneath everything else in this section.

```
                          Esc
        ┌───────────────────────────────────┐
        │                                    │
        ▼                                    │
  ┌─────────────┐    i, a, o, O, ...    ┌─────────────┐
  │             │ ─────────────────────►│             │
  │   NORMAL    │                       │   INSERT    │
  │   (default; │◄───────────────────── │  (typing    │
  │   commands) │          Esc          │   literal   │
  │             │                       │   text)     │
  └─────────────┘                       └─────────────┘
     │      ▲
 v,V,^V│    │ Esc                 :              ┌─────────────┐
     ▼      │                ┌─────────────────► │  COMMAND-   │
  ┌─────────────┐            │                    │  LINE       │
  │   VISUAL    │            │                    │  (:w :q :s  │
  │ (selecting  │            │                    │   etc.)     │
  │  text)      │────────────┘                    └─────────────┘
  └─────────────┘        (after acting on
                           a selection)
```

Four modes matter for day-to-day use:

| Mode | What keystrokes do | How you enter it | How you leave it |
|---|---|---|---|
| **Normal** | Each key (or short key sequence) is a **command**: move, delete, copy, etc. This is where you spend most of your time and where vim starts. | Default on open; `Esc` from anywhere | — |
| **Insert** | Keys are typed as literal text, like any ordinary editor. | `i`, `a`, `o`, `O`, `c`+motion (5.5), etc., from Normal | `Esc` |
| **Visual** | Movement keys **extend a selection** instead of just moving the cursor; then an operator acts on the whole selection. | `v` (character), `V` (line), `Ctrl+v` (block), from Normal | `Esc`, or an operator applied |
| **Command-line** | Typing after `:` runs an **Ex command** — save, quit, search-and-replace, settings. | `:` (or `/`, `?` for search) from Normal | `Enter` (runs it) or `Esc` (cancels) |

**The one command that always gets you out of trouble**: `Esc` then `:q!` then `Enter` — discard any changes and quit, regardless of what mode or mess you're currently in.

### Movement (motions) — moving without ever touching arrow keys

The reason vim is fast once learned is that your hands never leave the "home row" — `h`/`j`/`k`/`l` replace the arrow keys, positioned exactly where your fingers already rest:

```
              ↑
        h  ◄  j/k  ►  l
     (left) (down/up) (right)

        ┌───┬───┬───┬───┐
        │ h │ j │ k │ l │   ← physically adjacent on a QWERTY keyboard,
        └───┴───┴───┴───┘     directly under your right hand's resting fingers
         ◄   ▼   ▲   ►
```

Beyond single characters, vim gives you **motions** that jump by meaningful units of text — and every motion below can be prefixed with a **count** to repeat it (`5j` = down 5 lines, `3w` = forward 3 words):

**Word motions:**
```
The quick-brown fox jumps
 w──►      w──►    w──►      (w = start of NEXT word; punctuation counts as its own word)
      e──►     e──►    e──► (e = end of current/next word)
 W──────►      W──►    W──►  (W = next WORD — whitespace-delimited only, ignores punctuation)
```
- `w` — jump forward to the start of the next word (stops at punctuation as its own "word").
- `b` — jump backward to the start of the previous word.
- `e` — jump forward to the end of the current/next word.
- `W`/`B`/`E` — same, but treat punctuation as part of the word (only whitespace separates "WORDS") — useful for jumping across `my-file_name.txt` in one hop instead of stopping at every `-` and `.`.

**Line motions:**
```
    0         ^                                              $
    │         │                                               │
    ▼         ▼                                               ▼
    ····text starts here, rest of the line continues on...
    ▲                                                          ▲
  column 0                                              end of line
 (true start,               ^ = first NON-BLANK           (last char)
  incl. leading spaces)       character
```
- `0` — start of line (column 0, literally, including leading whitespace).
- `^` — first non-blank character of the line (where the actual content starts — usually what you want).
- `$` — end of line.

**Vertical/file motions:**
- `gg` — jump to the very first line of the file.
- `G` — jump to the very last line of the file.
- `:N` or `NG` — jump to line number `N` (e.g., `:42` or `42G` jumps to line 42 — genuinely useful when a compiler error or `grep -n` (Chapter 6.1) points you at an exact line).
- `Ctrl+d` / `Ctrl+u` — scroll half a screen down/up.
- `{` / `}` — jump backward/forward by a whole **paragraph** (blank-line-separated block).

**Search as movement** — this is a critical idea: in vim, **searching moves the cursor**, and once there, you can immediately combine it with an editing operator (5.5):
- `/pattern` then `Enter` — search forward for `pattern` (vim's search uses regex, so everything from Chapter 6.1's grep patterns largely transfers directly); `n` repeats the search forward, `N` repeats it backward.
- `?pattern` — search backward.
- `*` — search forward for the **word currently under the cursor**, instantly — one of the most-used vim shortcuts in practice, since you almost never want to type out a word you're already looking at.
- `f x` / `t x` — jump forward on the **current line** to the next literal character `x` (`f` lands ON it, `t` lands just BEFORE it); `F`/`T` do the same backward. `;` repeats the last `f`/`t`, `,` reverses it.
- `%` — jump to the matching bracket/parenthesis/brace — extremely useful for navigating code and config files.

### Editing: the operator + motion grammar (this is the actual key to vim)

Here is the single idea that turns vim from "a list of shortcuts to memorize" into something you can *derive on the fly*: normal-mode editing follows a **grammar**, exactly like a sentence — **operator + motion = action**. Once you know a handful of operators and a handful of motions (which you already have, from 5.4), you can combine *any* operator with *any* motion and it does exactly what you'd expect, without memorizing the combination as a separate command.

```
   OPERATOR          +          MOTION          =           RESULT
  ┌─────────┐                 ┌─────────┐               ┌──────────────────┐
  │    d    │  (delete)       │    w    │  (word)       │  dw = delete to   │
  │    c    │  (change)   +   │    $    │  (end of line)│      next word    │
  │    y    │  (yank/copy)    │    j    │  (down a line)│                   │
  └─────────┘                 └─────────┘               └──────────────────┘

        Examples, read as "OPERATOR the text covered by MOTION":

        d  w    →  delete   [to start of next word]
        d  $    →  delete   [to end of line]
        c  i"   →  change   [inside the quotes]
        y  y    →  yank     [the whole line]  (operator doubled = "whole line")
        d  d    →  delete   [the whole line]
        >  }    →  indent   [to end of paragraph]
```

The three operators you'll use constantly:
- **`d`** (delete) — deletes the text covered by the motion, and **also copies it** to the unnamed register (so a delete doubles as a cut, ready to paste — see 5.7).
- **`c`** (change) — deletes the text covered by the motion **and drops you into Insert mode** immediately after, ready to type the replacement. Think of `c` as "delete, then let me type."
- **`y`** (yank) — copies the text covered by the motion, without deleting anything.

Doubling any operator (`dd`, `cc`, `yy`) is shorthand for "apply this operator to the **whole current line**."

A count works on either side and multiplies: `3dw` (delete 3 words) and `d3w` (same thing) both work; `2dd` deletes 2 lines.

**Beyond `d`/`c`/`y`, the standalone single-key edits** (no motion needed — they act immediately):
- `x` — delete the single character under the cursor (shorthand for `dl`).
- `X` — delete the character before the cursor.
- `r` then a character — replace just the character under the cursor with the one you type next, staying in Normal mode.
- `R` — enter Replace mode: typing overwrites existing characters instead of inserting, until `Esc`.
- `J` — join the current line with the next one (removing the newline between them, inserting a space).
- `~` — toggle the case of the character under the cursor.
- **`u`** — undo the last change; **`Ctrl+r`** — redo. Vim's undo history is deep (many steps) and, unlike some editors, undo itself is undoable via redo — you can move freely back and forth.
- **`.`** — **repeat the last change**. This is disproportionately powerful: make one edit (say, `cw` to change a word), move somewhere else, press `.`, and the exact same edit happens again at the new cursor position — a huge fraction of real vim speed comes from combining a precise motion, one edit, and repeated `.` presses instead of retyping the same edit repeatedly.

### Text objects: editing by *structure*, not just position

**Text objects** extend the operator+motion grammar with units that understand the *structure* of what's around your cursor — a word, a quoted string, a set of parentheses — regardless of exactly where inside that structure your cursor currently sits. They always take the form `i` (inner — the contents only) or `a` (a/around — the contents **plus** the surrounding delimiters), followed by a structure letter:

```
        function(  "hello world"  ,  42  )
                    ▲
              cursor is HERE, anywhere inside the quotes

    ci"  →  changes:     function(  ""  ,  42  )     ← quotes KEPT, contents replaced
                                     ▲ cursor now here in insert mode

    ca"  →  changes:     function(  ,  42  )         ← quotes REMOVED along with contents
```

| Text object | Meaning |
|---|---|
| `iw` / `aw` | inner word / a word (aw includes trailing whitespace) |
| `i"` / `a"` | inside double quotes / including the quotes (same idea for `i'`/`a'`, `` i` ``/`` a` ``) |
| `i(` `ib` / `a(` `ab` | inside parentheses / including the parens (also `i)`, both work identically) |
| `i{` `iB` / `a{` `aB` | inside curly braces / including the braces |
| `i[` / `a[` | inside square brackets / including the brackets |
| `ip` / `ap` | inner paragraph / a paragraph (including trailing blank line) |
| `it` / `at` | inside an HTML/XML tag / including the tags — e.g. useful editing config XML |

The reason this matters so much for real editing speed: **your cursor does not need to be at the boundary of anything.** If your cursor is anywhere inside a quoted string, anywhere inside a function call's parentheses, `ci"` or `di(` does the right thing without you first navigating to an exact character — this is precise, structural editing, not character-counting.

### Visual mode: select first, then act

Visual mode flips the grammar around: instead of "operator then motion," you **select** a region first (using the exact same motions from 5.4, now extending a highlighted selection instead of just moving), then apply an operator to whatever's selected.

```
  NORMAL mode grammar:   [operator] + [motion]           →  dw
  VISUAL mode grammar:   [enter visual] + [motion(s) to select] + [operator]  →  v  e  d
```

Three flavors, entered from Normal mode:
- **`v`** — **characterwise** visual: selection grows character by character as you move.
- **`V`** — **linewise** visual: selection grows whole line by whole line — ideal for "delete/copy/indent these 5 lines."
- **`Ctrl+v`** — **blockwise (column) visual**: selection is a rectangular block, independent per line — this is the one most editors *cannot* do at all, and it's genuinely powerful:

```
  Deleting a common prefix from every line (e.g., stripping "    " indentation,
  or a log-line timestamp) with a column-block selection:

  [2024-08-20] ERROR: connection refused         [2024-08-20] ─┐
  [2024-08-20] ERROR: timeout                     [2024-08-20]  ├─ Ctrl+v, move
  [2024-08-20] WARN:  retry attempt                [2024-08-20] ─┘  down + right
                                                                     to select the
       Ctrl+v, select the block, then  d                            BLOCK, then
       deletes that exact rectangle from EVERY                      one `d` removes
       selected line simultaneously:                                it from all lines
                                                                      at once
  ERROR: connection refused
  ERROR: timeout
  WARN:  retry attempt
```

Once a selection is active, most operators from 5.5 apply directly to it: `d` deletes the selection, `y` yanks it, `c` changes it, `>`/`<` indent/outdent it, `gu`/`gU` lowercase/uppercase it. In **block** visual specifically, `I` (insert) or `A` (append) lets you type text that's inserted at the same column on **every selected line simultaneously** — e.g., commenting out a block of config lines by block-selecting the first column and pressing `I#Esc`.

### Search and replace, and the global command

Vim's `:s` (substitute) command is `sed`-like, and once you've internalized it you can do precise, previewable, multi-line edits vastly faster than hand-editing:

```
:s/old/new/        →  replace the FIRST match on the CURRENT line only
:s/old/new/g        →  replace ALL matches on the current line   (g = global on this line)
:%s/old/new/g         →  replace ALL matches in the WHOLE FILE   (% = every line)
:%s/old/new/gc          →  same, but ASK for confirmation before each replacement (c = confirm)
:5,12s/old/new/g          →  replace only within LINES 5 through 12
:%s/\d\+/[REDACTED]/g       →  regex on the LEFT side works too (here: replace every run
                                of digits with the literal text [REDACTED] — genuinely
                                useful for sanitizing a log file before sharing it)
```
```
                  :  %   s   /  old  /  new  /  g  c
                  │  │   │   │   │    │   │   │  │
                  │  │   │   │   │    │   │   │  └─ flag: confirm each one
                  │  │   │   │   │    │   │   └──── flag: all matches, not just first
                  │  │   │   │   │    │   └──────── replacement text
                  │  │   │   │   │    └──────────── (delimiter — can be any character,
                  │  │   │   │   │                    e.g. use : instead of / when your
                  │  │   │   │   │                    pattern itself contains slashes,
                  │  │   │   │   │                    like a file path)
                  │  │   │   │   └───────────────── pattern to find
                  │  │   │   └───────────────────── (delimiter)
                  │  │   └───────────────────────── substitute command
                  │  └───────────────────────────── range: EVERY line
                  └──────────────────────────────── enter command-line mode
```

The **global command**, `:g`, is a different, even more general tool: it runs **any** Ex command against every line matching a pattern:
```
:g/DEBUG/d              # delete every line containing "DEBUG" — instant log noise cleanup
:g/^$/d                  # delete every BLANK line in the file
:g/ERROR/normal A [!]     # append " [!]" to the end of every line containing "ERROR"
```
🔐 **SECURITY**: `:g/pattern/d` run against a large config or log file, opened directly over an SSH session (Chapter 21), is a genuinely common, fast way to strip noise or redact sensitive lines before copying a file's contents elsewhere — no separate `sed` invocation needed, done entirely inside the editor you already have open.

### Registers, marks, and macros

**Registers** are vim's version of clipboards — but there are many of them, not just one. Every `d`, `c`, and `y` from 5.5 writes to the **unnamed register** by default (accessed with a bare `p`/`P`), but you can direct any yank/delete into a **named register** (`a` through `z`) by prefixing with `"letter`:
```
"ayy      →  yank the current line into register a  (instead of the unnamed default)
"ap        →  paste FROM register a
"Ayy         →  UPPERCASE letter APPENDS to register a instead of overwriting it
```
This lets you hold several different pieces of copied text simultaneously — impossible with a single-clipboard editor.

**Marks** let you bookmark a position and jump back to it instantly:
```
ma      →  set mark "a" at the current cursor position
`a       →  jump back to exactly that position (backtick + letter)
'a        →  jump back to the START OF THE LINE that mark is on (apostrophe + letter — less precise, often what you want)
``          →  jump back to where you were BEFORE your last jump (two backticks — a "toggle back" shortcut)
```

**Macros** record a sequence of keystrokes and let you replay it — this is where vim genuinely outperforms almost every other editor for **repetitive, structured edits**, which is exactly the kind of editing security work involves constantly (cleaning up exported log data, reformatting a list of IOCs, normalizing a config file line by line):

```
  RECORD:  q  a   [... any normal-mode keystrokes/edits ...]   q
           │  │                                                 │
           │  └─ into register "a"                              └─ stop recording
           └──── start recording a macro

  PLAY:    @a          →  replay the macro stored in register a, once
           @@           →  replay the LAST-PLAYED macro again (repeat without retyping @a)
           10@a           →  replay the macro 10 times in a row
```
Worked example — you have a file with one IP address per line and need to turn each into a `ufw deny from <ip>` firewall command (Chapter 22.2):
```
203.0.113.5             qa  I ufw deny from <Esc> A <Esc> j q     10@a
198.51.100.20     ──►   (record: go to start of line, insert       (replay 9 more
203.0.113.44               "ufw deny from ", go to end of          times — now
...                         line, move down a line, stop)          every line is
                                                                     transformed)
```
becomes
```
ufw deny from 203.0.113.5
ufw deny from 198.51.100.20
ufw deny from 203.0.113.44
...
```
🔐 **SECURITY**: This exact pattern — record one transformation, replay it across every remaining line with a count — is a genuinely common technique for turning a raw list of indicators (IPs, hashes, domains) pulled from a log-analysis pipeline (Chapter 6) into ready-to-use firewall rules, `grep` patterns, or YARA/Sigma-style entries, entirely inside the editor, without writing a separate script for a one-off transformation.

### Buffers, windows, and multiple files

Open several files at once: `vim file1.txt file2.txt file3.txt`. Each open file is a **buffer**; navigate between them with `:bn` (next buffer), `:bp` (previous), `:b2` (jump to buffer 2), `:ls` (list all open buffers).

**Splits** let you see multiple buffers on screen simultaneously:
```
  :split (or :sp)          :vsplit (or :vsp)
  ┌─────────────────┐      ┌─────────┬─────────┐
  │   buffer A       │      │         │         │
  ├─────────────────┤      │ buffer  │ buffer  │
  │   buffer B       │      │   A     │   B     │
  └─────────────────┘      │         │         │
   (horizontal split)      └─────────┴─────────┘
                             (vertical split)
```
Move between split windows with `Ctrl+w` followed by a direction (`h`/`j`/`k`/`l`), or `Ctrl+w` `Ctrl+w` to cycle through them. A common real workflow: split-open a config file and its corresponding log file side by side (`:vsp /var/log/nginx/error.log`) to correlate a change with its effect without leaving the editor.

### Configuration, and the trick every sysadmin eventually needs

Vim reads `~/.vimrc` on startup for personal settings. A minimal, genuinely useful starting config:
```vim
set number          " show line numbers (matches what grep -n / error messages report)
set relativenumber   " show line numbers RELATIVE to the cursor -- makes counts like 5dd trivial to aim
syntax on              " syntax highlighting
set hlsearch            " highlight all matches of the current search
set ignorecase           " case-insensitive search...
set smartcase              " ...unless the search pattern itself contains an uppercase letter
```

**Why vim specifically, one more time**: recall from Chapter 5.2 that `vi`/`vim` ships on essentially every Unix-like system by default — and note that `visudo` (Chapter 9.3) and `crontab -e` (Chapter 14.6) both open your `$EDITOR`, which defaults to `vi`/`vim` on most systems. Everything in this section — modes, motions, operators, text objects, `:%s`, macros — is therefore not optional trivia for a Linux security professional; it's the editor you will be handed, with no alternative, at some of the most privileged, highest-stakes editing moments you'll encounter (editing `/etc/sudoers`, a live firewall script, a crontab under time pressure during an incident).

📝 **EXERCISE F1**: Create a file with 10 lines, each containing a fake IP address (one per line, anything like `10.0.0.` + a number). Using only what this section taught: (1) use `V` + `j` a few times + `d` to delete a block of 3 lines; (2) undo that with `u`; (3) use `:%s/10\.0\.0\./192.168.1./g` to rewrite every line's prefix; (4) record a macro that prepends `ufw deny from ` to one line and replay it across the rest with a count; (5) finally, use `dd` on the first line, then `p` to paste it back one line lower, confirming you understand exactly what `d`/`p`/registers did.