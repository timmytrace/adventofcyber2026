# Day 20 — Casing the Joint

**Event:** TryHackMe Advent of Cyber 2026
**Room:** Casing the Joint
**Category:** Network Reconnaissance (Nmap, port knocking)
**Difficulty:** Beginner
**Time:** ~60 min

## Learning Objectives

- Run a basic TCP port scan with nmap and interpret the results
- Use `-p-` to scan all 65535 TCP ports
- Detect service names and version strings with `-sV`
- Grab a raw service banner using netcat (`nc`)
- Run a UDP scan with `nmap -sU` and understand why it behaves differently
- Perform a port knock sequence to open a gated TCP port

## The Story

Week 3 of Advent of Cyber, and Wareville is dark. **Techo** has seized the town's power grid control server and cut electricity to thousands of homes right before the holidays. McSkidy and Echo are done playing defense — this room is step one of the offensive: recon the seized server, find the hidden control channel the Bandits are using to maintain access, and find the way back in.

## Walkthrough

Port scanning finds which "doors" on a target machine are open and what's listening behind them. **Nmap** sends packets to each port and interprets the response to determine open/closed/filtered state.

### Step 1 — Default TCP scan

```
root@ip-10-64-69-41:~# nmap 10.64.172.157
Not shown: 996 closed tcp ports (reset)
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
3000/tcp open  ppp
8080/tcp open  http-proxy
```

By default, Nmap scans only the 1000 most common TCP ports — a sensible starting point since most services live in well-known ranges, but it won't catch anything hiding elsewhere, and the service column is just a best guess based on port-number convention, not a real version check.

**Scanning every port with `-p-`:**

```
root@ip-10-64-69-41:~# nmap -p- 10.64.172.157
Not shown: 65530 closed tcp ports (reset)
PORT     STATE    SERVICE
22/tcp   open     ssh
80/tcp   open     http
1225/tcp filtered slinkysearch
3000/tcp open     ppp
8080/tcp open     http-proxy
```

Port **1225** shows up as `filtered` — it exists but is gated behind a firewall rule. That's the control channel to chase down.

### Step 2 — Reading the dashboard (port 80)

Visiting `http://MACHINE_IP` (or `curl`) shows the Power Grid Operations Dashboard, tampered with by the Bandits. Viewing the page source reveals a left-behind notice:

> "grid relay still broadcasting on UDP 40311, kill it later"

That's the hint pointing to the UDP side of the investigation.

### Step 3 — Service/version detection on port 8080

A default scan tells you a port is open; it doesn't tell you *what's* running. `-sV` probes more aggressively for an actual service name and version string:

```
root@ip-10-64-69-41:~# nmap -sV -p 8080 10.64.172.157
PORT     STATE SERVICE    VERSION
8080/tcp open  http-proxy GridManager/1.6.1
```

This is **GridManager 1.6.1** — the grid's own management software, running an old version. Version numbers matter: a real penetration tester immediately checks CVE databases against exactly this string, since outdated software versions are often the actual weak point.

### Step 4 — Banner grabbing port 3000 with netcat

Banner grabbing connects directly to a port and reads whatever the service volunteers immediately, no standardized probe required:

```
root@ip-10-64-69-41:~# nc 10.64.172.157 3000
+--------------------------------------------------+
|                 Techo-Relay v3.1                 |
+--------------------------------------------------+
|  Crew-only comms daemon.  If you are reading     |
|  this, you are either one of us or you are       |
|  very much not supposed to be here.              |
|                                                  |
|  Credentials dumped from comms relay:            |
|  FLAG: THM{b4nd1t_c0mms_l3ak3d}                  |
|                                                  |
+--------------------------------------------------+
```

A chatty service leaking a flag directly in its connection greeting — Techo's own comms infrastructure giving away data it shouldn't.

### Step 5 — UDP scanning the grid relay beacon (port 40311)

TCP vs UDP: UDP is connectionless, no handshake, so a non-response is ambiguous — it could mean the port is closed, or open-but-silent. This makes UDP scanning inherently slower and less definitive than TCP.

```
root@ip-10-64-69-41:~# sudo nmap -sUVC -p 40311 10.64.172.157
PORT      STATE SERVICE VERSION
40311/udp open  unknown
| fingerprint-strings:
|   **** GRID RELAY BEACON ****
|   Wareville Power-Grid Relay Frequency 40311
|   have found the grid relay broadcast!
|   control channel is locked down.
```

- `-sU` — UDP scan mode
- `-V` — version detection
- `-C` — default NSE scripts for fingerprinting

The beacon's response includes the **port-knock sequence**: `24, 12, 2026`.

### Step 6 — Port knocking to open 1225

Port knocking: a specific sequence of connection attempts to closed ports silently triggers a firewall rule that opens a gated port for the knocking IP, in the right order, within a tight time window.

```
nmap -Pn -n -p 24 10.64.172.157 && nmap -Pn -n -p 12 10.64.172.157 && nmap -Pn -n -p 2026 10.64.172.157
```

- `&&` — strict sequential execution; order matters to the knock daemon
- `-Pn` — skip host discovery
- `-n` — skip DNS resolution

Both flags keep each scan near-instant, since the knock daemon expects the full sequence within a tight window — a slow scan can time out before the last knock lands.

### Step 7 — Connecting to port 1225

After the knock, port 1225 opens for the knocking IP:

```
root@ip-10-64-69-41:~# nc 10.64.172.157 1225
+--------------------------------------------------+
|    *** TECHO'S RELAY UNLOCKED - ACCESS OK ***    |
|                                                  |
|   You found the way in.                          |
|   Techo did not expect anyone left               |
|   in town to come knocking.                      |
|                                                  |
|   Here is your proof of access:                  |
|   THM{f0und_th3_w4y_1n}                          |
+--------------------------------------------------+
```

Techo's own control channel into the power grid — found, and now open to McSkidy instead.

## Answers

| # | Question | Answer |
|---|---|---|
| 1 | How many TCP ports were open on the initial nmap scan? | **4** |
| 2 | What version string does the service on port 8080 report? | `1.6.1` |
| 3 | What flag does the Techo-relay service on port 3000 reveal in its banner? | `THM{b4nd1t_c0mms_l3ak3d}` |
| 4 | What is the port-knock sequence broadcast on UDP 40311? | `24, 12, 2026` |
| 5 | Which TCP port opens after a successful knock? | `1225` |
| 6 | Final flag from the uncovered service | `THM{f0und_th3_w4y_1n}` |

## Key Takeaway

This room is the reconnaissance toolkit that everything from Day 8 onward (enumeration, exposed endpoints) depends on at a lower layer: a default nmap scan only checks 1000 ports, so `-p-` is what actually finds a gated service hiding at an unusual port number like 1225. Port knocking is a neat piece of security-through-obscurity — it doesn't replace real authentication, but it does keep a sensitive control channel invisible to an ordinary scan, which is exactly why the beacon on UDP 40311 (a completely separate protocol from the TCP side) had to leak the sequence before the TCP port would even acknowledge existing to a plain scan.
