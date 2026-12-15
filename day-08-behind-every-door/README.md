# Day 8 — Behind Every Door

**Event:** TryHackMe Advent of Cyber 2026
**Room:** Behind Every Door
**Category:** Enumeration / Directory Brute-Forcing
**Difficulty:** Beginner
**Time:** ~25 min

## Learning Objectives

- Explain what a "hidden" web page or folder actually is
- Understand what directory brute-forcing means
- Use a real brute-forcing tool to discover hidden pages on a website
- Find an exposed configuration file and use it to log into an admin panel

## The Story

McSkidy has been watching the GET Bandits' pattern (Echo and Techo, introduced Day 7). Every target so far has one thing in common: a website. They don't kick down doors — they click around until they find the one door nobody remembered to lock. Their next target looks like the **Wareville Gazette**, the town's local newspaper site. McSkidy wants to find that door before they do.

## Walkthrough

### Task 1-2 — Not every folder has a sign on the door

A website works like a filing cabinet: the homepage is one file, and clicking links opens other folders on the same server. The difference from a real cabinet is that not every folder gets labelled for visitors — an admin login, a folder of backups, a forgotten settings file can all exist at a working address with zero link pointing to it anywhere on the public site.

Finding these by hand (guessing `/admin`, `/staff`, `/backup` one at a time) works but doesn't scale. **Directory brute-forcing** automates exactly that: a tool tries thousands of common names in seconds and reports which ones actually resolve.

Two brute-forcing approaches:
- **Dictionary attack** — try the names most likely to work first, from a curated wordlist (what Gobuster does by default)
- **Pure brute-force** — try every possible combination in order (like a 4-digit bike lock: `0000` → `9999`); slower but guaranteed, used only when a dictionary attack comes up empty

### Task 3 — Meet Gobuster

The Gazette's homepage looks completely ordinary — news articles, a search bar, no visible login link. But any CMS-backed site needs *some* way for staff to publish — meaning a hidden door exists somewhere.

Gobuster needs two inputs: a target URL and a wordlist (a text file of one folder/file name guess per line).

**First pass — finding folders:**

```bash
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt
```

- `dir` — search for hidden folders/files
- `-u` — target website
- `-w` — wordlist to try

Relevant status codes:

| Code | Meaning |
|---|---|
| `200` | Found and open — a real, visitable page |
| `301` | Found, but redirects elsewhere — still worth checking |
| `403` | Found, but locked — interesting, not accessible today |

Result: `/admin` returned `301` — a real, unlinked admin login panel.

**Second pass — finding exposed files, not just folders:**

```bash
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt -x env
```

`-x env` appends `.env` to every wordlist entry, catching files like `config.env` — small settings files storing things like database logins and admin credentials, meant to be read by the site's own backend code, never by a visitor's browser directly. If one sits in a public-facing folder, though, nothing stops it from being opened like any other file. This pass turned up `config.env` at `200 OK` — invisible to the first scan because it's a file extension match, not a folder name.

### Reading the leaked file and logging in

Visiting `/config.env` directly returns its raw contents in plaintext, no auth required:

```
APP_NAME=Wareville Gazette CMS
CMS_USERNAME=admin
CMS_PASSWORD=Gazette2026!
```

Logging into `/admin` with those credentials lands on the Gazette's CMS dashboard — the exact door the GET Bandits were counting on nobody finding first.

## How Real Companies Protect Against This

- Never rely on "hidden" as protection — assume everything gets found eventually
- Put a real login in front of anything sensitive, so *finding* the page isn't the same as *getting in*
- Remove leftover config/backup files once they're no longer needed
- Watch for the traffic pattern itself — a real directory brute-force generates a recognizable burst of rapid requests that defenders can detect

## Answers

| # | Question | Answer |
|---|---|---|
| 1 | What is the path of the hidden admin panel that Gobuster discovered? | `/admin` |
| 2 | What is the admin password disclosed in the config.env file? | `Gazette2026!` |
| 3 | Flag after logging into the admin dashboard | `THM{WEBSITE_HACKED001}` |

## Key Takeaway

This is the exact mechanical follow-through on Day 7's DNS/HTTP fundamentals: knowing a server responds to *any* valid path means you can systematically ask it about paths nobody told you existed. The real finding isn't the admin panel itself — it's that a `.env` file, explicitly designed to never be requested by a browser, was sitting in a directory the web server would happily serve to anyone who asked by name. "Unlinked" and "secured" are not the same property, and this room is the cleanest possible demonstration of that gap.
