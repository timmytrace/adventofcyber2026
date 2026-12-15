# Day 10 — Let Myself In

**Event:** TryHackMe Advent of Cyber 2026
**Room:** Let Myself In
**Category:** SQL Injection / Authentication Bypass
**Difficulty:** Beginner
**Time:** ~20 min

## Learning Objectives

- Understand what an authentication bypass is and why login pages are prime targets
- Understand what SQL injection is and why it's dangerous
- Bypass a login using a basic SQL injection payload
- Understand how parameterised queries prevent SQL injection

## The Story

McSkidy has spent weeks tracking the GET Bandits (Echo and Techo) — their tricks, their timing, their target taste, all logged. Their signature move surfaces again against the **Bank of Wareville Admin Portal**: an authentication bypass straight through the login, no valid password needed. Worse, they didn't just get in — they left a stash of their own operation files sitting on the dashboard behind that login. McSkidy decides to go in after them, the exact same way they did.

## Walkthrough

### What is an authentication bypass

Almost every serious application puts a login in front of the valuable stuff. An **authentication bypass** is any trick that gets past that login without valid credentials — no stolen password, no leaked key, just a flaw convincing the app you're already allowed in. The payoff is large (often landing straight in an admin account), which is why **broken authentication** has its own place in the OWASP Top 10.

Common authentication-bypass categories:

| Technique | How it works |
|---|---|
| **Default/weak credentials** | Leftover accounts (`admin`/`admin`) nobody ever changed |
| **Logic flaws** | Browsing directly to a page that never checks login state, or tampering with a client-side value like `isAdmin=false` |
| **Session/token tricks** | Guessing, replaying, or forging the cookie/token that identifies a logged-in user |
| **SQL injection** | Feeding login input that rewrites the underlying database query so it approves you anyway |

Real-world precedent: CVE-2022-1388 (F5 BIG-IP, 2022) let unauthenticated attackers skip the management-interface login entirely. The classic `' OR 1=1 --` bypass has been showing up in real breaches for over two decades.

### What is SQL injection

Most apps store data (usernames, passwords, balances) in a database queried via **SQL**. A login check typically looks like:

```sql
SELECT * FROM users WHERE username = 'mcskidy' AND password = 'letmein';
```

If the app doesn't **sanitize** user input (clean/validate it so it can't be executed as code), you can smuggle SQL syntax into the input fields and rewrite what the query actually does.

**Breaking down `' OR 1=1 --`:**

```sql
SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';
```

- `username = ''` — the leading `'` we typed closes off the username value early, leaving it empty
- `OR 1=1` — the key move: `1=1` is always true, and `OR` makes the *entire* condition true regardless of username/password
- `-- ' AND password = ''` — `--` starts a SQL comment, so the database discards everything after it, including the password check entirely

Instead of "find the user where username AND password both match," the query becomes "find any row where username is empty OR 1=1" — which matches *every row in the table*. The app sees rows returned, assumes success, and lets you straight in. No password needed, just a correctly placed quote.

### Picking the lock — Bank of Wareville

The target login portal ships with a **Query Preview panel** — a debug feature that shows the live SQL query being built as you type, which the developers really shouldn't have left in production. It makes the injection trivial to reason about: type ordinary text first and watch exactly where it lands inside the query string, paying attention to the surrounding quotes.

Submitting an injection payload like `' OR 1=1 -- ` in the username field breaks the query's logic exactly as described above, and the portal opens straight onto the admin dashboard.

### What was inside

Beyond the flag, the real prize is the **GET Bandits' Operation Files** — a log of every endpoint the crew has hit across Wareville, from Town Hall records to the TBFC portals. Exactly the intel needed to anticipate their next move.

### How the bank should have built it

The dashboard also shows a side-by-side of the vulnerable query vs. a safe one using **parameterised queries (prepared statements)**. The core idea: user input is always treated as *data*, never as executable SQL — `' OR 1=1 --` would simply be stored as an oddly-formatted username string rather than being interpreted as a command. (See: OWASP SQL Injection Prevention Cheat Sheet.)

## Answers

| # | Question | Answer |
|---|---|---|
| 1 | What type of vulnerability allows an attacker to manipulate SQL queries through user input? | **SQL injection** |
| 2 | Flag displayed on the admin dashboard after bypassing the login | `THM{SN34K3D_P45T_TH3_FR0NT_D00R}` |
| 3 | What type of SQL query defence treats user input as data rather than executable code? | **Parameterised queries / prepared statements** |
| 4 | What is the name for the `--` sequence that tells the database to ignore the rest of a line? | **Comment** |

## Key Takeaway

This room makes Day 9's lesson (authorization vs. authentication) sharper from the opposite angle: SQL injection doesn't bypass authorization checks, it bypasses *authentication itself* — by making the database believe credentials matched when the query's actual logic was rewritten underneath it. The single most important fact in this room isn't the payload, it's that `' OR 1=1 --` has worked for over 20 years in real breaches, because the actual fix (treat input as data, never as code) requires a specific engineering discipline — parameterised queries — rather than just "validating" input with filters, which is exactly the kind of half-measure that keeps failing the same way Day 9's Base64 "fix" did.
