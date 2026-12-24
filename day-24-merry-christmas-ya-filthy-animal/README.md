# Day 24 — Merry Christmas, Ya Filthy Animal

**Event:** TryHackMe Advent of Cyber 2026
**Room:** Merry Christmas, Ya Filthy Animal
**Category:** Series Finale — Cumulative Review
**Difficulty:** Beginner
**Time:** ~30 min

## The Story

The final showdown. With full access to the power grid secured (Day 23), McSkidy and Echo storm the gates and corner Techo — face to face, all or nothing. He has four escape routes out of the power grid, and every one has to be locked down before he slips away.

## Format

Rather than a traditional walkthrough room, Day 24 is a **peg-board game** — aim and fire a ball into a field of pegs to clear the board. Every second shot is a multiple-choice question (three labelled pegs, the rest turned see-through so the ball can be bounced off walls to reach the right one); a correct hit detonates a radius of pegs around it, the fastest way to clear a level. Four levels, each one a cumulative review of one week of Advent of Cyber:

| Level | Covers |
|---|---|
| 1 | Week 1 (Days 1–7: passwords, phishing, Linux fundamentals, OSINT, LLMs, web fundamentals) |
| 2 | Week 2 (Days 8–14: enumeration, IDOR, SQL injection, and beyond) |
| 3 | Week 3 (Days 15–21: network recon, privilege escalation) |
| 4 | Week 4 (Days 22–24: prompt injection, cloud security) |

Questions are randomized per playthrough, so there's no fixed question/answer set to document here — the format itself (review quiz disguised as a physics peg-board game) is the content.

## Result

**Flag:** `THM{A0C_2026_C0mpl3t3}`

All four escape routes locked down. Techo cornered, Wareville's power grid fully back under McSkidy and Echo's control. Advent of Cyber 2026 complete.

## Series Wrap-Up

Across 2026's Advent of Cyber, the story ran from a single phishing email that emptied an entire town through to tracking down and cornering the attacker behind it — with the technical skill of each room building directly on the last:

- **Week 1 — Foundations:** password security, phishing/social engineering, Linux fundamentals, OSINT, how LLMs actually generate text, and core web mechanics (HTML/CSS/JS, DNS, HTTP)
- **Week 2 — Web exploitation:** directory brute-forcing (Gobuster), IDOR, SQL injection authentication bypass
- **Week 3 — Offense & infrastructure:** nmap reconnaissance and port knocking, Linux privilege escalation (CVE-2025-32463 / sudo chroot)
- **Week 4 — AI & cloud security:** indirect prompt injection, AWS IAM enumeration and privilege escalation

Each week's rooms weren't isolated CTF challenges — they were sequential beats in one continuous incident: a phishing email (Week 1) led to reconnaissance of the same attacker group's other targets (Week 2), which led to tracking and compromising their actual infrastructure (Week 3), which led to using AI security and cloud misconfiguration knowledge to locate and finally lock down the attacker for good (Week 4).

*(Note: this repo's day numbering follows actual TryHackMe completion dates, not a strict 1–24 sequence — Days 11–19 were completed on TryHackMe but not documented here.)*
