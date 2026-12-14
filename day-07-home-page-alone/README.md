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

### Task 2 — Meet the GET Bandits

Introduces this arc's antagonists: **the GET Bandits** — Echo (green) and Techo (red), a duo specializing in web application attacks, apparently behind the phishing email, the fake portal, and the wider operation. McSkidy recognizes the name and has even spoken to Echo before. Their current goal is still unclear, and the investigation continues via the site itself.

**Locating the website — DNS:** before a browser can request anything, it needs the site's actual location. **DNS (Domain Name System)** translates human-readable domain names (`tbfc-holiday-2026.thm`) into machine-usable IP addresses (`10.10.87.42`) — this resolution happens on every single page load, for every website.

**The full request flow:**
1. Open `https://tbfc-holiday-2026.thm/confirm`
2. Browser resolves the domain to an IP address
3. Browser connects to that IP
4. Browser requests the specific page/path (`/confirm`)
5. The request follows **HTTP** (HyperText Transfer Protocol) rules
6. The server responds with the page content (HTML/CSS/JS)

**HTTPS** is the same protocol with the connection encrypted — requests/responses work identically, but nobody can intercept and read the traffic in transit.

**HTTP methods** tell the server what you're asking it to *do*:

| Method | Used for |
|---|---|
| `GET` | Simply opening/loading a page |
| `POST` | Logging in, submitting a form, posting a comment |
| `DELETE` | Removing a comment, user, etc. |

In this case: opening the phishing page was a `GET /confirm`; clicking "Claim My Gift" fired a `POST` sending the victim's entered data to the same server.

**Headers and status codes:** every request/response carries headers — metadata lines like `User-Agent`, which identifies the requester's browser/OS. The server's response includes a **status code** — `200` means OK, `404` means Not Found — which matters both functionally (did a login succeed?) and for monitoring (spotting attack patterns in logs, a theme the room flags as coming up again later in the event).

## Answers

| # | Question | Answer |
|---|---|---|
| 1 | What language defines the structure of web pages and uses tags like `<p>`? | **HTML** |
| 2 | In the demo site's Code tab, what is the hex value of the page's background? | `#fdf6e3` |
| 3 | What language can be used for web page animation and interactivity? | **JavaScript** |
| 4 | What is the IP address of the malicious `tbfc-holiday-2026.thm` domain? | `10.10.87.42` |
| 5 | What `User-Agent` header did the browser provide? | `Mozilla/5.0` |
| 6 | What status code did the web server return? | `200` |

## Key Takeaway

The phishing site's form fields aren't a coincidence — asking for internal tools, security software, and roles is reconnaissance disguised as a "gift confirmation," setting up whatever comes next in the Wareville attack chain. Understanding HTML/CSS/JS, plus the DNS → connect → request → response flow underneath it, is what lets you actually read what a phishing page is doing instead of just its rendered appearance — the GET request that loaded the trap and the POST that sprang it are both visible in the raw traffic, which is exactly the skill that later rooms (network/log monitoring) will build on.
