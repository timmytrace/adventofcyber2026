# Day 7 — Home (Page) Alone

**Event:** TryHackMe Advent of Cyber 2026
**Room:** Home (Page) Alone
**Category:** Web Fundamentals
**Difficulty:** Beginner
**Time:** ~30 min

## Learning Objectives

- Learn the building blocks of a web page: HTML, CSS, and JS
- Explore how the World Wide Web works behind the scenes
- Investigate the URL and get closer to uncovering the AoC mystery

## The Story

Home alone in an empty Wareville, McSkidy isn't ready to panic. Last week she used an LLM (Day 6) to investigate the phishing email itself. Today the focus shifts to the suspicious link buried inside it: `https://tbfc-holiday-2026.thm/confirm`. The attackers have already disabled live access to it, but McSkidy saved a copy before it went down. Taking it apart, and understanding how a website actually works, is the next step toward uncovering who was behind it.

## Walkthrough

### Task 1 — The Bait Behind the Holidays

Opening the saved site reveals three tabs: what email recipients actually saw (a **TBFC Holiday Gift Portal** form requesting a system password), the page's underlying code, and a third tab saved for later. A browser builds every page from three layers — HTML, CSS, and JavaScript.

**HTML (HyperText Markup Language)** defines structure — text, buttons, images — via tags like `<h1>`, `<p>`, `<img>` that label content and tell the browser what each piece is:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>AoC Website</title>
</head>
<body>
  <img src="https://tryhackme.com/img/favicon.png" width="100px">
  <h2>Welcome to Wareville!</h2>
  <p>
  This town is home to the places that keep the Christmas running:
  the town hall, harbour, power grid, TBFC office, and more.
  Don't forget to visit The Rusty Packet, our local pub!
  </p>
</body>
</html>
```

Every page is wrapped in `<html>`, containing `<head>` (styles/JavaScript) and `<body>` (what's actually visible).

**CSS (Cascading Style Sheets)** defines style — color, font, size, alignment, background — via rules rather than tags (e.g. `h1 { color: red; }`), placed inside a `<style>` tag in the head:

```html
<style>
  body {
    background-color: #f0f4f8;
    text-align: center;
    font-family: "Comic Sans MS", cursive;
    max-width: 600px;
    margin: 40px auto;
  }
  h2 {
    color: red;
  }
</style>
```

**JavaScript** is what makes modern sites interactive — animations, pop-ups, notifications. A simple credential-harvesting phishing page like this one doesn't need it; a complex app like TryHackMe itself couldn't function without it.

**The site's actual purpose:** once a victim clicks "Confirm," everything entered is sent straight to the attacker — internal tools employees use, security software installed, roles. The form is designed specifically to harvest reconnaissance data about Wareville/TBFC's defenses ahead of a larger attack, while McSkidy is alone and undefended.

## Answers

| # | Question | Answer |
|---|---|---|
| 1 | What language defines the structure of web pages and uses tags like `<p>`? | **HTML** |
| 2 | In the demo site's Code tab, what is the hex value of the page's background? | `#fdf6e3` |
| 3 | What language can be used for web page animation and interactivity? | **JavaScript** |

## Key Takeaway

The phishing site's form fields aren't a coincidence — asking for internal tools, security software, and roles is reconnaissance disguised as a "gift confirmation," setting up whatever comes next in the Wareville attack chain. Understanding HTML/CSS/JS isn't just web-dev trivia here: it's what lets you actually read a phishing page's source instead of just its rendered appearance, which is exactly how you'd spot a credential-harvesting form field hiding behind a festive UI.

*(Later tasks — investigating the URL itself and the next piece of the AoC mystery — to be picked up and added here next session.)*
