# Day 2 — Gone Phishing

**Event:** TryHackMe Advent of Cyber 2026
**Room:** Gone Phishing
**Category:** Social Engineering / Phishing Fundamentals
**Difficulty:** Beginner
**Time:** ~30 min

## The Story

McSkidy wakes up on December 1st to an empty town. Not quiet-morning empty — *nobody-anywhere* empty. No cars, no neighbors, no lights. Every resident of Wareville appears to have left overnight.

The cause was sitting in every inbox the day before: a personalized email offering a fully paid December off, courtesy of "your employer." Every resident believed it and left town. Every resident except McSkidy — who runs the town's SOC out of TBFC HQ at `wareville.thm`, and is now the only person left to deal with the malicious traffic now hammering the town's systems.

The key detail: **nobody broke in.** No firewall was defeated, no password cracked. One email talked an entire town into walking out its own front door.

## Walkthrough

### Task 1 — A Deserted Town

The room opens by establishing the premise: phishing doesn't need to beat your security, it only needs to beat your judgment for one moment. An entire town emptied itself because the message *looked* legitimate and asked for something people wanted to believe.

### Task 2 — Phishing Is Persuasion, Not Hacking

This task grounds the lesson in a real case: between 2013 and 2015, a man in Lithuania wired over **$120 million** out of Google and Facebook — two of the most heavily defended companies on the planet — not by hacking anything, but by registering a shell company under the same name as a real hardware supplier (Quanta Computer) both firms already paid, then emailing forged invoices and contracts to the staff responsible for paying those bills. The paperwork looked expected, so it got paid.

**Phishing** is a scam delivered electronically (usually email) that tricks a person into acting: clicking a link, entering a password, approving a payment. The operative word is *person* — it doesn't defeat a firewall or crack code, it defeats a busy, trusting human. That makes it a form of **social engineering**: manipulating people rather than machines, the same way a con artist in a fake maintenance uniform doesn't pick a lock — he just persuades staff to hold the door.

**The three levers behind the Wareville email** (and most convincing phishing):

| Lever | How it showed up |
|---|---|
| **Authority** | Claimed to come from the reader's own employer — we tend to comply with requests that appear to come from someone in charge |
| **A tempting offer** | A fully paid December off — an unexpected reward lowers your guard |
| **Urgency** | Act now before the offer disappears — time pressure pushes people to react instead of verify |

Stacked together, even a careful reader feels the pull.

**Why scale no longer gives phishing away:** the old tell for a mass scam was sameness — the same clumsy email hitting thousands of inboxes. AI has erased that tell. An attacker can now generate thousands of unique, personalized variants in a single campaign, each addressed correctly by name and employer — which is exactly how one campaign reached every inbox in Wareville simultaneously.

**The phishing campaign lifecycle** (five steps, every campaign follows this shape):

1. **Pick the target** — the whole town at once
2. **Build the bait** — fake council email, free holiday
3. **Send it out** — from a lookalike address
4. **The hook** — everyone clicks the link
5. **The payoff** — town emptied, logins stolen

Spam filters and automated email checks catch a lot of this in the background, but they're not perfect, and polished AI-written phishing slips through — which makes **the reader the last line of defense.** McSkidy held that line because she knew what to look for (the subject of Task 3).

## Answers

| # | Question | Answer |
|---|---|---|
| 1 | Phishing tricks a person into acting rather than breaking into software. What is the general category of attack this makes it? | **Social engineering** |
| 2 | The Wareville email pushes readers to act before the offer disappears. Which persuasion lever does that time pressure create? | **Urgency** |
| 3 | The Google and Facebook fraud reached the staff who paid the invoices, never the security teams. Phishing therefore targets ______ rather than machines? | **People / humans (human judgment)** |

## Key Takeaway

The Google/Facebook case is the sharpest possible illustration that phishing isn't a "gullible user" problem — it worked on two of the best-resourced tech companies in the world because it targeted the one layer no firewall patches: human judgment under authority, reward, and time pressure. Scale and personalization (now AI-assisted) have removed the old visual tells, so the fix isn't "look for bad grammar" anymore — it's recognizing the *persuasion pattern itself*, which is what Task 3 covers next.

*(Task 3 — Reading the Red Flags — to be picked up and added here next session.)*
