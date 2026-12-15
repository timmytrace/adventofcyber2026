# Day 9 — Next Door Neighbour

**Event:** TryHackMe Advent of Cyber 2026
**Room:** Next Door Neighbour
**Category:** IDOR (Insecure Direct Object Reference)
**Difficulty:** Beginner
**Time:** ~60 min

## Learning Objectives

- Understand what an IDOR is and why it happens
- Spot a number in a web address that you are allowed to change
- Read another user's private data by changing it
- Understand why hiding the number does not fix anything

## The Story

McSkidy knows who she's up against now — the GET Bandits (Echo and Techo), working endpoint by endpoint through sites. The next question is how much damage they've already done, and the Gazette's **subscriber portal** — thousands of resident accounts with names, addresses, and payment details — is her biggest worry. She logs in as herself with her own real subscriber credentials and tries the first thing an attacker would try.

## Walkthrough

### The coat check

**IDOR = Insecure Direct Object Reference.** Websites store data in numbered slots and often put that number straight into the URL so the page knows what to fetch. It becomes an IDOR the moment the site fetches whatever number is requested **without checking whether it actually belongs to the requester** — the equivalent of a coat-check attendant handing over ticket #43 to anyone who asks for it, without ever looking at a face.

### Your own account first

Logging into the portal (`mcskidy:h0meAl0ne2026`) lands on McSkidy's own account page — name, subscription, address, account notes. All perfectly legitimate to see. The URL:

```
http://MACHINE_IP/account.php?user_id=54
```

Everything before `?` is the page; everything after is a **parameter** — a name/value pair telling that page what to show. Here, `user_id=54` is McSkidy's slot number. The page isn't showing her account *because she's logged in as herself* — it's showing her account *because the address says 54*.

### Changing one number

Editing `54` to any other number in the address bar and hitting enter loads a **completely different subscriber's** account — their name, address, private notes. No tools, no payload, nothing that would look unusual in a log. Just a different number.

### How far does it go

Accounts are created in order, so the lowest numbers are the oldest — usually whoever set the system up. Working down to `user_id=1` lands on the **Gazette's head of security's** account, whose notes contain a flag and commentary on the bandits' activity that they'd rather nobody read.

**Enumeration:** manually trying numbers works for a handful of accounts, but an attacker would script a loop from 1 upward, saving every response — a site with fifty thousand subscribers can be fully scraped in minutes this way. This is the exact mechanism behind real-world breaches affecting millions of records.

### Why did that work

Two separate checks need to happen on any request:
- **Authentication** — "who are you?" (answered by logging in)
- **Authorization** — "are you allowed to have *this specific thing*?" (the site must answer this itself, every time)

The Gazette portal does the first and skips the second entirely. It confirms you're logged in as *somebody*, then blindly trusts the number in the URL to decide what to return. Being logged in as any user gets treated as implicit permission to view any user's data. The flaw is present on *every* request — it was always there; nothing revealed it until a different number was asked for on purpose.

### Why hiding the number doesn't fix it

**Attempt 1 — disguise it (Base64):** `user_id=54` becomes `user_id=NTQ=`. This looks meaningful but is trivially reversible (`base64 -d`, or pasting into CyberChef) with no password required. Decode, add one, re-encode — the "fix" buys about ten seconds.

**Attempt 2 — random identifiers:** replacing sequential IDs (1, 2, 3...) with long random ones genuinely helps — there's no "next number" to guess. But it's still not a real fix: if an attacker obtains a *valid* identifier some other way (a shared link, a forwarded email), the site hands over that account exactly as readily as before. **Guessing got harder. Asking did not.**

**The only actual fix:** the server must check, on *every single request*, that the account being asked for belongs to the person asking — enforced server-side, where the client/browser can't bypass it. Anything enforced only in the browser can simply be ignored.

## Answers

| # | Question | Answer |
|---|---|---|
| 1 | What is the name of the parameter in the address bar that decides which account is displayed? | `user_id` |
| 2 | What flag is stored in the head of security's account notes? | `THM{n3v3r_ch3ck3d_th3_t1ck3t}` |

## Key Takeaway

This is arguably the scariest room so far precisely because of how *un*-dramatic the exploit is: there's no payload, no tool, nothing a log would flag as abnormal — just a logged-in, authenticated user changing one digit in a URL they already had legitimate access to. It's the cleanest possible illustration that authentication and authorization are different questions, and that confusing "logged in" with "allowed" is a single-sentence bug with a city-sized blast radius. McSkidy's closing line is the right one to sit with: if the subscriber portal was this easy, the rest of Wareville's infrastructure is now the real open question.
