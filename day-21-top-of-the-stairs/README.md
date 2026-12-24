# Day 21 — Top of the Stairs

**Event:** TryHackMe Advent of Cyber 2026
**Room:** Top of the Stairs
**Category:** Linux Privilege Escalation (CVE-2025-32463, sudo chroot)
**Difficulty:** Beginner
**Time:** ~45 min

## Learning Objectives

- What privilege escalation is, and why a low-privilege foothold isn't the same as controlling a machine
- How trusted, privileged Linux components can become the route to root
- How to enumerate a machine to find and confirm a weakness before exploiting it
- How to escalate from an ordinary user to root, verify it, and understand the defense

## The Story — the twist

The SOC hall goes quiet for one second: **Echo** drops the truth McSkidy waited all December to hear. The phishing wave, the break-ins, the GET Bandits picking Wareville apart endpoint by endpoint — all of it was a single **authorized penetration test**, signed off one sleepless night by a TBFC employee who then took the holiday and forgot about it entirely. Every intrusion had been sanctioned.

Then a monitor flares red: **TECHO: ROGUE.** Echo's own partner, having seen exactly how wide open Wareville really was, has swapped the white hat for a black one. This time the attack is real.

The target is **techo-relay** — the same grid relay box the Bandits held during the town-wide blackout (Day 20). Echo never decommissioned it, and Techo has quietly reclaimed root while everyone thought that case was closed. He hasn't pulled the trigger yet, but he's holding the grid override as leverage.

Echo's already secured a foothold: a working low-privilege login (`bandit-hunter` / `CatchMeIfYouCan`). The job now is to climb from that foothold to full root.

## Walkthrough

### Task 2 — Why trusted tools become the way in

Real-world framing: **PwnKit (CVE-2021-4034)**, disclosed 2022, was a bug in `pkexec` (part of `polkit`) shipped by default on every major Linux distro — any ordinary user could turn it into full root, and the flaw had existed since 2009 before anyone noticed. The danger was always on the box; nobody had to break in, they just had to know it was there.

**Privilege escalation** is the bridge from a foothold (running commands as one ordinary user) to ownership (reading/changing/destroying anything). Two directions:
- **Vertical** — climbing straight up to an admin account on the same machine (what this room covers — Techo's access is root-level, not a peer account)
- **Horizontal** — moving sideways into a different ordinary account at the same permission level

**Root** = UID 0, the all-powerful Linux account with no restrictions.

**The SUID mechanism:** normally a program runs with the privileges of whoever launched it. The **SUID (set user ID) bit** changes that — a program with SUID set runs with the privileges of the *file's owner* instead, visible as a lowercase `s` in the permission string (`-rwsr-xr-x`). This is deliberately safe for something like `/usr/bin/passwd` (root-owned, needed to update the password file) — it becomes dangerous only when an SUID program can be tricked into running arbitrary commands, handing root to whoever runs it.

Another named example: **Baron Samedit (CVE-2021-3156)**, disclosed 2021, abused `sudo` itself — a flaw in argument parsing let almost any local user become root without a password. The pattern across both: the route to root is rarely exotic; it's a trusted, everyday, privileged tool with a hidden flaw.

### Task 3 — Enumerate first, exploit second

Logging into `techo-relay` via SSH as `bandit-hunter`:

```
bandit-hunter@techo-relay:~$ id
uid=1001(bandit-hunter) gid=1001(bandit-hunter) groups=1001(bandit-hunter)
```

An ordinary account, no sudo group membership — worth remembering for the twist below.

```
bandit-hunter@techo-relay:~$ sudo --version
Sudo version 1.9.15p5
```

`1.9.15p5` falls inside the vulnerable range for **CVE-2025-32463** (affecting sudo 1.9.14 through 1.9.17) — critical severity (9.3 CVSS by the CVE assigner; NVD rates it 7.8/High since it requires a local account first, which is exactly the position already held).

```
bandit-hunter@techo-relay:~$ sudo -l
Sorry, user bandit-hunter may not run sudo on techo-relay.
```

On an ordinary box, this line would be a dead end. Here, it isn't — and why is the heart of the vulnerability.

**Why CVE-2025-32463 hands out root:** `sudo` itself is a SUID-root binary (owned by root, SUID bit set) — exactly why a flaw in its own logic can hand out root. The abused option is `--chroot` (`-R`), which normally treats a named directory as a fake filesystem root. The bug is an **ordering flaw**: sudo resolves paths inside that user-controlled fake root *before* checking the sudoers policy that should authorize the request at all.

The attack: build a fake root directory, plant a malicious **`nsswitch.conf`** inside it (normally lives in `/etc`, tells the system where to look up users/groups/hosts), pointing those lookups at an attacker-supplied shared object. When sudo resolves paths against the fake root, it loads that library *as root* and executes the attacker's code — no sudoers entry required at all, which is exactly why the `sudo -l` refusal above was irrelevant.

**Fix:** patched in sudo **1.9.17p1**. Standing defense: least privilege — trimmed accounts/options limit what a single logic bug can grab.

### Task 4 — Running the climb

Echo left two files ready: `library.c` (source for a rogue shared object) and `exploit.sh` (the driver script).

- `library.c` — short on purpose: one function marked as a **constructor**, meaning it runs automatically the instant the library loads, before anything else. It calls `setreuid(0,0)` / `setregid(0,0)` to become root, then launches `/bin/bash`.
- `exploit.sh` — stages the trap: builds a fake root scratch directory (copying `/etc/group` in so group lookups still resolve), plants the malicious `nsswitch.conf` pointing password lookups at the attacker's directory, compiles `library.c` into a rogue shared object matching that lookup, then fires `sudo -R woot woot` to trigger chroot resolution against the fake root — loading the rogue library and running its constructor, with root's privileges.

```
bandit-hunter@techo-relay:~$ cd ~
bandit-hunter@techo-relay:~$ ./exploit.sh
root@techo-relay:/#
```

The prompt changes from `$` to `#` — the entire point of privilege escalation, visible in one character.

**Never trust a changed prompt alone — confirm it:**

```
root@techo-relay:/# id
uid=0(root) gid=0(root) groups=0(root),1001(bandit-hunter)
```

`uid=0(root)` confirms it, with `bandit-hunter`'s old group trailing as a supplementary group.

```
root@techo-relay:/# cat /root/flag.txt
THM{Priv_escing_to_the_grid}
```

Root on Techo's relay box means full control: the grid override he planted is reversible, and whatever he staged next can now be traced.

## Answers

| # | Question | Answer |
|---|---|---|
| 1 | The all-powerful Linux account, UID 0 | **root** |
| 2 | Command abused by Baron Samedit | `sudo` |
| 3 | SUID runs a program with the privileges of the file's ___ | **owner** |
| 4 | Moving straight up to the admin account is called ___ privilege escalation | **Vertical** |
| 5 | Sudo version installed on Techo's box | `1.9.15p5` |
| 6 | Option CVE-2025-32463 abuses | `--chroot` / `-R` |
| 7 | Malicious config file planted in the fake root | `nsswitch.conf` |
| 8 | Sudo release that fixed CVE-2025-32463 | `1.9.17p1` |
| 9 | Final flag after confirming root | `THM{Priv_escing_to_the_grid}` |

## Key Takeaway

The transferable pattern is explicitly named in the room: **enumerate, understand, exploit, verify** — and the room is structured to force that order on you rather than letting you paste a script blind. The `sudo -l` refusal is the sharpest detail: a normal attacker's instinct ("this account can't sudo, dead end") is exactly backwards here, because the vulnerability lives in sudo's *own* path-resolution logic, upstream of the sudoers policy check entirely. That's also the story's own structural twist mirrored at the technical layer — the system that was supposed to gate access (an authorized pentest, a sudoers policy) got bypassed not by force, but by someone who understood its internals well enough to walk around the check instead of through it.
