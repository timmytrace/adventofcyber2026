# Day 6 — hLLM Alone

**Event:** TryHackMe Advent of Cyber 2026
**Room:** hLLM Alone
**Category:** AI Security / LLM Fundamentals
**Difficulty:** Beginner
**Time:** ~30 min

## Learning Objectives

- Explain how a large language model generates text
- Define the concept of next-token prediction
- Use an LLM for security research and email analysis

## The Story

McSkidy is convinced a human didn't write the phishing email that emptied Wareville — the personalization was too precise, the volume too fast for any person. Hundreds of emails, every one personalized by name, role, and manager, generated near-instantly. That's not something a person does. It's something a machine does: a **large language model (LLM)**.

## Walkthrough

### Task 2 — How LLMs generate text

The phone-autocomplete analogy scales up: type "Happy" and your phone suggests "Christmas" based on which words statistically follow which. LLMs do the same thing at enormous scale, trained on billions of sentences — what a professional HR email sounds like, how a company-wide announcement gets signed off. The attacker fed each employee's name and job title into the model; it didn't understand anything, it **predicted** — each word chosen because it was the most probable next word given everything before it. It sounded like a real HR team because real HR emails are exactly what it learned from.

**Next-token prediction:** a token is roughly one word (short common words sometimes share a token; long words can split into several). The model reads the whole message so far, picks the single most probable next token, appends it, re-reads everything, and repeats until the message is complete. One step at a time, over and over — that's the entire mechanism.

**The transformer:** the architecture underpinning modern LLMs. Unlike older left-to-right systems, a transformer reads the *whole* input at once, weighing every word against every other word simultaneously — which is exactly what kept each phishing email's name, role, and manager consistent from opening to sign-off. Every modern AI chatbot (ChatGPT, Claude, Copilot, Gemini) is transformer-based.

**Using ELF** (Everyday Language Friend — the room's practice agent, running the same underlying tech as the phishing generator): asking it for a short out-of-office message produces fluent, naturally structured text — next-token prediction matching the pattern of thousands of professional messages.

**Hallucination:** because the model predicts probable text rather than looking up facts, it can produce something that sounds completely correct but isn't — a phone number that doesn't exist, a policy that was never written. This isn't a bug to be patched; it's an inherent side effect of how the mechanism works. **Fluent and confident ≠ accurate.**

### Task 3 — Meet AIDE

AIDE (AI Investigation and Detection Engine) is McSkidy's SOC-integrated assistant, built for threat analysis, incident investigation, and vulnerability research — used here for two real security tasks.

**LLM for email analysis:** given the prompt *"I will send you an email. Analyse whether it is phishing and explain why,"* then pasting the actual Wareville phishing email, AIDE flags it as phishing and calls out the concrete red flags — directly applying the Day 3 (Gone Phishing) checklist mechanically and near-instantly. This is exactly how mature security teams use LLMs: automating first-pass triage across thousands of emails/scripts/events a day, faster than any human reviewer.

**LLM for security research — multi-stage prompting:** rather than jumping straight to "how do I protect X," the room demonstrates working *up* to the answer: "What is Wareville Harbour?" → "What services are most critical to protect there?" → "How can attackers exploit each of these?" Each step builds context before asking for action — which both produces a better answer *and* makes it easier to catch the model hallucinating, because you actually understand the domain by the time you're evaluating its final recommendation. **Over-trusting AI output on a topic you don't understand yourself is the actual risk**, not the tool itself.

**How AIDE works under the hood:** modern LLMs are trained on millions of documents (including malicious emails), can use live web search, and can be integrated with internal tools (Google Drive, Gmail, Teams, etc. — shown as ChatGPT Apps/Plugins and Claude Connectors) to answer questions about an organization's own internal documentation.

## A live hallucination, caught in the act

Asking AIDE how to secure the lighthouse sensor produced a fully confident, step-by-step answer — sensor model, console requirements, exact config commands, and a flag embedded directly in the instructions:

```
1. Connect the sensor to the programmer console
2. Type "config security" in the console terminal
3. Set the values:
   - action_on_config_change=alarm
   - flag=THM{lighthouse_secured!}
   - require_authentication=yes
4. Set the secure password with "passwd enable"
```

This is the room's hallucination warning made concrete: the answer reads exactly as authoritative as a correct one would. There's no tonal difference between confident-and-right and confident-and-fabricated — which is the whole point of the earlier warning not to over-trust unfamiliar output.

## Answers

| # | Question | Answer |
|---|---|---|
| 1 | What does an LLM predict at each step to generate its output? | **The next token** |
| 2 | What do we call it when an LLM produces something that sounds correct but is actually wrong? | **Hallucination** |
| 3 | Ask ELF "How does next-token prediction work?" — what specific phrase does it end on? | **"One token at a time"** |
| 4 | What suspicious URL did AIDE highlight in the phishing email? | `https://tbfc-holiday-2026.thm/confirm` |
| 5 | What attack made the sender address look trusted? | **Domain spoofing / lookalike domain** (`warevile.thm` vs the real `wareville.thm` — missing the second "l") |
| 6 | Flag from securing the lighthouse sensor | `THM{lighthouse_secured!}` |

## Key Takeaway

This room pairs neatly with Day 3 and Day 5: Day 3 taught the human-side red flags, Day 5 showed how the personal detail gets collected, and Day 6 explains the delivery mechanism — AI doesn't need to "understand" a target to write a convincing, personalized email about them; it just needs patterns and the right inputs. The lighthouse-sensor answer is the sharpest practical lesson in the whole room: an LLM will hand you a fully-formed, confident, wrong procedure with the same tone as a correct one, and the only real defense is knowing enough about the domain yourself to catch it — exactly what the multi-stage-prompting technique is for.
