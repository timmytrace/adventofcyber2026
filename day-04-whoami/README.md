# Day 4 — Whoami?

**Event:** TryHackMe Advent of Cyber 2026
**Room:** Whoami?
**Category:** Linux Fundamentals
**Difficulty:** Beginner

## Learning Objectives

- Move around a Linux file system
- Read the contents of a file from the terminal
- Check basic system information
- Investigate a running service

## The Story

With Wareville deserted, McSkidy's been doing the least glamorous job in cybersecurity: inventory. If she's defending this town alone, she needs to know exactly what's plugged in, what's running, and what can be weaponized against her.

Walking the Wareville Data Centre, she spots something tucked in a back corner — an old test machine, dusty, clearly untouched for a long time. She still has the login. From... whenever this was. She can't quite remember.

## Walkthrough

### Orienting on an unfamiliar machine

First instinct on any machine you don't recognize: figure out where you are and what's around you.

```bash
mcskidy@ECTO1-WEB:~$ pwd
/home/mcskidy
```

`pwd` ("print working directory") prints your exact location in the file system — simple, no real flags needed, but used constantly to stay oriented.

```bash
mcskidy@ECTO1-WEB:~$ ls
notes.txt
```

`ls` lists directory contents. Add `-l` for a detailed view (permissions, size, modified date) or `-a` to include hidden dotfiles.

### Wait, I know you

```bash
mcskidy@ECTO1-WEB:~$ whoami
mcskidy
mcskidy@ECTO1-WEB:~$ hostname
ECTO1-WEB
```

`whoami` shows the logged-in user; `hostname` shows the machine's network name. The hostname `ECTO1-WEB` triggers recognition — McSkidy knows this machine.

```bash
mcskidy@ECTO1-WEB:~$ uptime -p
up 397 days, 16 hours, 51 minutes
```

`uptime` shows how long the system has been running (plus logged-in users and load); `-p` gives a plain-English format. 397 days unattended — this machine has been running silently for over a year.

### The old note

```bash
mcskidy@ECTO1-WEB:~$ cat notes.txt
2025-11-02 23:07
starting development
TODO: think of a name

2025-11-09 21:47
things are not great, branching is horrible
might need to use regex
thought of calling it ELIZA but could be misleading
TECHNO does not sound right either
TODO: find a proper name

2025-11-15 01:17
it does something, not sure what
answers are all over the place
named it ECTO1 in the end, it sounds nice
TODO: polish the interface

2025-11-16 16:40
milk
potatoes
eggs
candy
TODO: use a real grocery list app

2025-11-30 11:56
leaving everything running before the holidays
hope nothing breaks
TODO: add guardrails
```

`cat` ("concatenate") dumps a file's full contents straight to the terminal — ideal for a short file like this one. The twist: this is McSkidy's own abandoned side project, forgotten after "last year's incident."

### System check

```bash
mcskidy@ECTO1-WEB:~$ lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 24.04.4 LTS
Release:        24.04
Codename:       noble
```

`lsb_release -a` prints distribution details — quick fingerprinting of what you're working with.

```bash
mcskidy@ECTO1-WEB:~$ free -h
               total        used        free      shared  buff/cache   available
Mem:           435Mi       282Mi       7.6Mi       1.2Mi       180Mi       153Mi
Swap:             0B          0B          0B

mcskidy@ECTO1-WEB:~$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        20G   17G  2.5G  88% /
tmpfs           218M     0  218M   0% /dev/shm
tmpfs            88M  852K   87M   1% /run
tmpfs           5.0M     0  5.0M   0% /run/lock
tmpfs            44M   12K   44M   1% /run/user/1001
```

`free -h` shows RAM/swap usage in human-readable units; `df -h` does the same for disk usage per mount point. Disk is at 88% — log rotation was never automated.

```bash
mcskidy@ECTO1-WEB:~$ systemctl status
● ECTO1-WEB
    State: degraded
    Units: 421 loaded (incl. loaded aliases)
     Jobs: 0 queued
   Failed: 1 units
    Since: Sun 2025-11-02 20:07:44 UTC; 376 days ago
...

mcskidy@ECTO1-WEB:~$ systemctl status apache2
● apache2.service - The Apache HTTP Server
     Active: active (running) since Sun 2025-11-02 20:07:58 UTC; 376 days ago
     Main PID: 693 (apache2)
```

`systemctl status` with no argument shows the overall system state; with a service name, it shows that specific unit's status — here, Apache has been running, unattended, for 376 days.

### Finding the ghost

```bash
mcskidy@ECTO1-WEB:~$ cd /var/www/
mcskidy@ECTO1-WEB:/var/www$ ls
ecto1  html

mcskidy@ECTO1-WEB:/var/www$ cd ecto1
mcskidy@ECTO1-WEB:/var/www/ecto1$ ls
call-ecto1.sh  index.html  quotes.txt
```

`cd` changes directories — Apache's default web root is `/var/www/`, the natural first place to look for whatever this server is actually serving. `call-ecto1.sh` stands out immediately: a `.sh` script, not a web page.

```bash
mcskidy@ECTO1-WEB:/var/www/ecto1$ cat call-ecto1.sh | less
```

The pipe (`|`) chains commands — the output of `cat` becomes the input to `less`, giving a scrollable view (`q` to exit) instead of dumping the whole file at once. Reading through the script reveals it's McSkidy's own old project: a simple keyword-pattern-matching "chatbot" (no real AI), with a secret hardcoded directly into the script — "classic past-me, putting secrets in scripts."

## Answers

| # | Question | Answer |
|---|---|---|
| 1 | What is the secret revealed in the script file? | `THM{m3rry_chr1stm4s_mcsk1dy}` |

## Key Takeaway

This room is Linux fundamentals wearing a forensics costume: `pwd`, `ls`, `whoami`, `hostname`, `uptime`, `cat`, `lsb_release`, `free`, `df`, `systemctl`, `cd`, and piping with `less` are the exact same commands you'd run to get oriented on *any* unfamiliar box, whether it's a CTF machine or a real incident. The actual lesson underneath the story: an abandoned, unattended service (376 days of uptime, 88% disk, one failed unit) is itself a security problem — forgotten infrastructure is exactly where secrets get left behind in plaintext, because nobody expected anyone to ever go looking again.
