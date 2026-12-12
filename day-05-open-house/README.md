# Day 5 — Open House

**Event:** TryHackMe Advent of Cyber 2026
**Room:** Open House
**Category:** OSINT (Open Source Intelligence)
**Difficulty:** Beginner
**Time:** ~60 min

## Learning Objectives

- Understand what OSINT is and why attackers start there
- Find pages a website did not intend you to visit
- Read the hidden details stored inside a file
- Follow a username to the person behind it

## The Story

Every personalized phishing email that emptied Wareville started with information somebody left out in the open. The baker's email mentioned her bakery by name. The harbourmaster's knew which boat he owned. Nothing was broken into — the town simply handed the information over, one page and one post at a time, and nobody noticed.

McSkidy opens a browser and starts looking at Wareville the way an attacker would.

## Walkthrough

### Nothing was stolen

**OSINT** = Open Source Intelligence. "Open source" here has nothing to do with software — it just means the information is publicly available to anyone who looks. Reading a public profile, browsing a company's staff page — no hacking, no passwords, no laws broken. That's exactly what makes it so effective for attackers and so hard to spot: the target never knows anyone was looking. An attacker's first move is almost always to read, not hack.

### The town notice board

The target site, `http://MACHINE_IP`, is the public-facing **Wareville Gazette** newspaper site. The **Our Team** page lists every staff member: name, job title, and work email address — all in one place.

Once you know the email format (`firstname.lastname@gazette.thm`), you can reach anyone in the building without ever being told their address directly. Nobody publishing a staff page is doing anything wrong — it's genuinely useful to readers — but an attacker reads it as a target list.

### The page nobody linked to

Most sites have a `robots.txt` file at their root — a plain-text note to search engines listing pages the owner doesn't want indexed. It's public and readable by anyone just by visiting it. Critically: **"don't index this" is not "you can't access this."** It's a polite request to search engines, nothing more.

```
http://MACHINE_IP/robots.txt
```

The `Disallow:` line names a path that has no link anywhere on the Gazette's public pages. Appending that path directly to the URL loads it anyway — it was never actually protected, just never linked.

### The report that talks too much

The hidden page hosts an old annual report PDF. Every file quietly carries **metadata** describing itself — a photo remembers its camera and GPS location, a document remembers the software that created it and, often, the account name of whoever wrote it. None of this is visible when you open the file normally.

`exiftool` reads it directly:

```bash
root@attackbox:~# exiftool Downloads/WarevilleGazetteAnnualReport2025.pdf
ExifTool Version Number         : 12.76
File Name                       : WarevilleGazetteAnnualReport2025.pdf
File Size                       : 2.4 kB
File Type                       : PDF
Create Date                     : 2025:11:14 09:42:17+00:00
Creator                         : Microsoft Word
Producer                        : Microsoft Word
Title                           : The Wareville Gazette - Annual Report 2025
Author                          : jfrostwood
```

The `Author` field isn't a real name — it's the login username of whoever actually wrote the document.

### One name, everywhere

People rarely invent a fresh username per site; they reuse the same handle across social media, forums, gaming, and work systems. One username found in one place becomes a thread to pull — tools like **Sherlock** and **WhatsMyName** automate checking a single handle against hundreds of sites at once.

Searching `jfrostwood` on the Gazette site turns up an unlinked **Contributor Archive** page — an internal newsdesk reference, never linked from the public site, listing byline handles alongside real names, roles, and bios:

| Username | Name | Role |
|---|---|---|
| `mholloway` | Marguerite Holloway | Editor since 2011 |
| **`jfrostwood`** | **Jamie Frostwood** | **Features desk since 2023; covers town council, harbour redevelopment, winter markets** |
| `pdanniston` | Priya Danniston | Harbour/fishing fleet reporter |
| `amarchetti` | Ade Marchetti | Business/economy, compiles circulation figures |

That's a complete profile assembled from four public sources — a staff page, a `robots.txt` entry, a PDF's metadata, and an unlinked bio page — **none of it hidden, none of it stolen.** Name, face, job, email format, and personal bio details: exactly the raw material behind a convincing, personalized phishing email.

## Answers

| # | Question | Answer |
|---|---|---|
| 1 | What is the name of the file that tells search engines which pages to skip? | `robots.txt` |
| 2 | Which username is stored in the report's metadata? | `jfrostwood` |
| 3 | Which member of Gazette staff does that username belong to? | **Jamie Frostwood** |

## Key Takeaway

This room is the mechanical follow-up to Day 3's phishing lesson: it shows exactly *how* an attacker gets the personal detail that makes a phishing email convincing, without breaking a single rule. A staff page, a forgotten `robots.txt` disallow entry, document metadata nobody strips before publishing, and username reuse across sites — four completely legal, completely public steps chain into a full dossier on one person. The practical defenses are the inverse of the attack chain: strip metadata before publishing documents, don't rely on `robots.txt` as access control, and assume anything with a staff bio or reused handle is discoverable.
