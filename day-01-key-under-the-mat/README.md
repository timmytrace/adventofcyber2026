# Day 1 — Key Under the Mat

**Event:** TryHackMe Advent of Cyber 2026
**Room:** Key Under the Mat
**Category:** Password Security Fundamentals
**Difficulty:** Beginner

## The Story

McSkidy's SOC dashboard had been blinking non-stop since dawn. Dozens of alerts poured in overnight, but one made her stomach drop: unauthorised access confirmed on **SleighTrack**, Wareville's mission-critical gift-tracking system. Someone had walked straight into multiple elf accounts and tampered with shipment routes across three entire regions.

Investigating, the pattern was obvious — every compromised account shared one thing: a terrible password.

| Elf | Password |
|-----|----------|
| Frosty | `snowflake123` |
| Jingle | `santa` |
| Tinsel | `wareville1` |

None of these would have slowed down even an amateur attacker. Before the team can draft a password policy for the whole town, the job is to understand exactly *why* these passwords failed, and what makes a password actually strong.

## Learning Objectives

- Understand what makes a password weak or strong
- Build a strong password using known best practices
- Understand password managers and multi-factor authentication (MFA)

## Walkthrough

### Why passwords fail

A weak password is one an attacker can guess, crack, or simply find with minimal effort. There's a short list of recurring mistakes behind almost every weak password:

- **Keyboard patterns** — e.g. `qwerty`, `asdfgh`
- **Personal data** — names, birthdays, pet names
- **Dictionary words** — plain language, no complexity
- **Password reuse** — same password across multiple accounts
- **Poor storage** — written down, unencrypted, shared insecurely

The analogy the room uses is a good one: a common password is like locking your front door but leaving the key under the welcome mat — it's the first place an intruder checks.

| Password | Why it's weak |
|---|---|
| `123456` | Simple numeric pattern; the #1 most common password globally |
| `password` | A literal dictionary word; on every attacker's list |
| `sarah1990` | First name + birth year; guessable from social media |
| `qwerty` | Keyboard-walk pattern; instantly crackable |
| `iloveyou` | Common phrase; top-20 leaked password every year |
| `Fluffy99` | Pet name + short number string |

### How attackers actually exploit this

Knowing *why* a password is weak only matters because it maps directly to how it gets broken:

| Attack | How it works | What it exploits |
|---|---|---|
| **Brute force** | Tries every possible character combination systematically | Short passwords, limited character variety |
| **Dictionary attack** | Tests a pre-built list of common words/phrases/leaked passwords | Dictionary words, predictable substitutions |
| **Credential stuffing** | Reuses stolen username/password pairs across multiple services | Password reuse across accounts |

Applying this back to the elves: `123456` would fall to brute force in under a second; `password` is a top entry in every dictionary list; and if Frosty reused `snowflake123` on both SleighTrack and his personal email, one breach anywhere compromises both accounts — that's credential stuffing.

### Building a strong password

A strong password rests on three ideas: it's **long**, it's **unpredictable**, and it's **used in only one place**. Rather than just listing rules, the room walks through fixing a terrible password one step at a time.

**Starting point:** a single dictionary word — short, and near the top of every leaked-password list. An attacker's tool guesses it almost instantly.

**Step 1 — Make it longer.** Length is the single most important lever you have. Every extra character multiplies the number of combinations an attacker has to try. Turning a single word into a handful of words is already a massive jump in strength.

**Step 2 — Make it unpredictable.** A string of related words is still a pattern an attacker expects. Length alone only helps if the attacker can't also guess the *shape*. The fix: pick words that are random and unrelated — ideally via a tool or dice roll, not chosen by you. Self-picked words "feel" random but usually aren't, because our brains default to familiar associations.

**Step 3 — Sprinkle in complexity.** Numbers and symbols (used as separators, for example) raise the bar further and satisfy sites that require them — but this is the finishing touch, not the foundation. Predictable substitutions like `password` → `P@ssw0rd!` don't fool modern cracking tools, since those swaps are tried automatically. Length and randomness do the real work; complexity just polishes it.

### Password managers and the reuse problem

McSkidy's investigation found the real danger wasn't just weak passwords — it was the elves **reusing** them across SleighTrack and their personal accounts. It's the same mistake as using one key for your house, car, and office: lose it once and everything is open. When one site is breached, attackers take the leaked password and try it everywhere else (credential stuffing again, from a different angle).

The fix is a **password manager** — a secure vault that generates a unique, random password per account and stores them all. You only need to remember one password, the **master password**; the manager handles autofill, new-password generation, and breach warnings. Options range from cloud-based (e.g. 1Password) to fully offline/local (e.g. KeePass), depending on how much you want tied to a third-party service.

### Multi-Factor Authentication (MFA)

Even a perfect password has one structural weakness: it's *something you know*, and anything you know can be stolen — most commonly via phishing, where an elf types a flawless passphrase into a fake login page that looks identical to the real one. At that point password complexity is irrelevant; the attacker just has the password.

MFA closes that gap by requiring two or more proofs of identity from **different categories**:

- **Something you know** — password or PIN
- **Something you have** — phone, authenticator app, hardware key
- **Something you are** — fingerprint, face

Stealing one factor isn't enough — the attacker still doesn't have the others.

### PassSec — practical OSINT password guessing

The room's practical exercise is a static game built by "Elf Robin": given a social-media-style profile (bio, follower counts, a handful of posts), guess that person's password using only what's publicly visible — 5 attempts per profile, with the game highlighting a clue after each miss.

The point lands harder once you're actually guessing instead of reading about it: attackers don't brute-force these, they just read your posts. A pet's name, a nickname for a car, an anniversary date buried in a caption — any of it is a viable password seed, and most people use exactly that kind of detail because it's memorable *to them*.

**The Stalker's Notebook round — three profiles, think like the attacker:**

| Profile | Key OSINT clue | Password |
|---|---|---|
| Elf Jake T. | Named his (used) Mustang "Bessie" | `Bessie2015` ✅ |
| Elf Priya K. | Cat named Milo; married 7 years as of 2019 → married 2012 | `Milo2012` ✅ |
| Elf Tom R. | "State champs in 2011" post | `Tom2011` ✅ (missed on `Champs2011` / `StateChamps2011` first — the actual pattern used his own first name, not the event name) |

Score: 2/3 solved live, third one confirmed after the fact. The miss is as instructive as the hits: people don't always password the event they're proudest of — sometimes it's just their name plus the year that mattered to them. There's no fully generalizable rule for guessing it, which is exactly why relying on "attackers can't guess this specific thing" is a bad defense in the first place — length and randomness remove the guessing game entirely, rather than just making it harder.

*(The Break-In and The Spare Key challenges, plus the room's final flags, are still open — to be picked up and added here next session.)*

## Answers

| # | Question | Answer |
|---|---|---|
| 1 | Which attacker technique reuses the same leaked password across multiple services? | **Credential stuffing** |
| 2 | What is the name of the error users make when they create passwords such as `qwerty`, `tyuiop`? | **Keyboard walk pattern** |
| 3 | What is the most important best practice you should use in a password? | **Length (make it longer)** |
| 4 | What is the name of the password you can't forget when you are using a password manager? | **Master password** |

## Key Takeaway

Weak passwords aren't broken by clever hacking — they're broken by predictability. Every attack technique above only works because a human took a shortcut somewhere: a short password, a dictionary word, or reuse. The fix isn't cleverness either — it's length, randomness, uniqueness per account, and (as the room sets up next) offloading the memory problem to a password manager plus MFA as a second layer.
