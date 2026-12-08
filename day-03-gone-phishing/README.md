# Day 3 — Gone Phishing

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

### Task 3 — Reading the Red Flags

Opens with a real-world case that's almost painful in hindsight: in March 2016, a senior staffer on a US presidential campaign received a fake Google security alert warning that his password had been used by someone else, with a button to change it immediately. The email was flagged and forwarded to the campaign's own help desk — who replied that it was **legitimate**. The aide who wrote that reply later said he'd meant to type *illegitimate*. On that clearance, the button was clicked, credentials went into a lookalike login page, and the resulting leaked Gmail messages became a major story that year. The attackers didn't break Google — they persuaded a busy, trusted gatekeeper to hand over the key, through one typo's worth of false confidence.

The lesson: the check happened, it just landed on the wrong answer — which is exactly why a *checklist* of independent signals matters more than any single judgment call.

**The persuasion levers from Task 2 leave fingerprints — five concrete red flags to check:**

1. **Real sender vs. display name** — the friendly name ("TBFC HR") is just a label the sender chooses; anyone can set it. What matters is the real address underneath it (tap/click the name to expand it). A mismatch between label and address is the first flag.
2. **Lookalike domains** — attackers register domains that survive a glance and fail a careful look: `wareville.thm` vs `wareviIle.thm` (lowercase `l` swapped for capital `I`), or `wareville-hr.thm`, or `warevile.thm` (dropped letter).
3. **Masked links** — the visible link text is not necessarily the real destination; a button reading "Confirm my holiday" can point anywhere.
4. **Urgency and pressure** — "act today or lose your paid December off." Real organizations rarely demand action in the next five minutes; pressure exists specifically to stop you thinking.
5. **Generic greetings** — "Dear Customer" instead of your actual name often means the same message went to thousands of people at once.

One old rule is dead: bad spelling used to be the tell. AI now writes flawless, personalized phishing, so **clean grammar is no longer proof of anything.**

**Checking a link without clicking it:**
- Desktop — hover your mouse over the link and read the true destination shown in the browser's bottom corner
- Mobile — press and hold (long-press) to preview the address in a popup

If the preview domain doesn't match the promised text, don't click. For an unexpected request, confirm through a **second channel** — call a number you already trust, not any contact detail inside the suspicious message itself.

The verification order that generalizes to any inbox: **verify the source → verify the destination → verify the request** — treating urgency as a reason to slow down, not speed up.

Notably, in the 2016 case, the sender address looked right, the greeting used his first name, and the grammar was clean — four of five signals passed. The link was the one tell: it pointed to a shortened `bit.ly` address, and no genuine Google security alert ever routes through a link shortener. **When four signals look fine, the fifth still decides it.**

## Answers

| # | Question | Answer |
|---|---|---|
| 1 | Phishing tricks a person into acting rather than breaking into software. What is the general category of attack this makes it? | **Social engineering** |
| 2 | The Wareville email pushes readers to act before the offer disappears. Which persuasion lever does that time pressure create? | **Urgency** |
| 3 | The Google and Facebook fraud reached the staff who paid the invoices, never the security teams. Phishing therefore targets ______ rather than machines? | **People / humans (human judgment)** |
| 4 | On a desktop, what action lets you preview a link's true destination without clicking it? | **Hover (mouse over the link)** |
| 5 | An email's display name reads TBFC HR, but the real address uses a capital I where a lowercase l should be. What kind of deceptive domain is this? | **Lookalike domain** |
| 6 | Before acting on an unexpected, urgent request, you should confirm it through a separate, known-good route. What is this route called? | **Second channel** |

### Task 4 — Sit in McSkidy's Chair

The final task puts the five-point checklist from Task 3 into live practice: a simulated Wareville inbox, the same emails that convinced the whole town to leave, one at a time. For each message: expand the sender to see the real address, hover/long-press the link to reveal its true destination, and weigh the greeting, urgency, and offer — then call it real or phishing. Wrong answers reveal the red flags and explain the verdict, turning the five rules into pattern recognition rather than a memorized list.

**The twist worth remembering:** not every alarming email is fake, and not every well-written one is real. A genuine message can still use a scary subject line and demand quick action. A lookalike domain or a mismatched link gives away most scams long before tone or spelling does — and some phishing comes from a **real, correct address** because the sender's own mailbox was compromised first. That's why an unexpected request still needs a second-channel confirmation even when the sender *and* the link both check out: judge the sender and the destination, not the mood.

**Flag:** `THM{wareville_mcskidy_last_line_of_defense}`

## Key Takeaway

The Google/Facebook case (Task 2) showed phishing defeats judgment, not firewalls. The 2016 campaign case sharpens that further: even when the judgment call *is made*, a single typo in a help-desk reply ("legitimate" vs "illegitimate") was enough to undo it. That's the real argument for a checklist over gut instinct — five independent, mechanical checks don't depend on one tired person getting one word right under time pressure. And Task 4's twist is the sharpest point in the whole room: the checklist isn't "does this feel off," it's "does the sender and the destination verify" — because a compromised real account proves even a correct-looking sender isn't sufficient on its own.
