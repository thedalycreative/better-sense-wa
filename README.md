<div align="center">

# 🤟 Better Sense WA

### *Your mental health matters. Full stop.*

**A concept website for accessible mental health and wellbeing guidance, designed around the deaf, blind and deafblind community in Western Australia.**

[![Live demo](https://img.shields.io/website?url=https%3A%2F%2Fbetter-sense-wa.vercel.app&up_message=online&down_message=having%20a%20lie%20down&label=demo&style=for-the-badge&color=6c5ce7)](https://better-sense-wa.vercel.app)
[![Deployed on Vercel](https://img.shields.io/badge/deployed%20on-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://better-sense-wa.vercel.app)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Bootstrap 5](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![Font Awesome](https://img.shields.io/badge/Font%20Awesome-6.4-528DD7?style=flat-square&logo=fontawesome&logoColor=white)
![Last commit](https://img.shields.io/github/last-commit/thedalycreative/better-sense-wa?style=flat-square&color=27ae60)

![Status: portfolio demo](https://img.shields.io/badge/status-portfolio%20demo-e67e22?style=flat-square)
![Quiz answers stored: zero](https://img.shields.io/badge/quiz%20answers%20stored-zero-2e7d32?style=flat-square)
![Build step: what build step](https://img.shields.io/badge/build%20step-what%20build%20step%3F-2e86de?style=flat-square)

**[🤟 Open the demo](https://better-sense-wa.vercel.app)** · **[📋 Try the quiz](https://better-sense-wa.vercel.app/questionnaire.html)** · **[📚 Browse the guides](https://better-sense-wa.vercel.app/#articles)**

<img src="docs/tour.gif" width="760" alt="Scrolling tour of the Better Sense WA homepage: the hero, reasons to use the site, the cost guide and the resource cards">

</div>

---

> [!IMPORTANT]
> **This is a portfolio demo, not a live service.** The content is general information, not medical advice, and hasn't been clinically reviewed. Please check details with the provider before relying on them.
>
> **If you need help now in Australia:** call **000** in an emergency, or Lifeline on **13 11 14** (24/7). You can also text Lifeline on **0477 13 11 14**.

## 📖 Contents

- [About the project](#-about-the-project)
- [Features](#-features)
- [Screenshots](#-screenshots)
- [Accessibility](#-accessibility)
- [Built with](#-built-with)
- [Run it locally](#-run-it-locally)
- [Project structure](#-project-structure)
- [Ideas for later](#-ideas-for-later)
- [FAQ](#-faq)

---

## 💡 About the project

Finding mental health support can feel like a part-time job with terrible paperwork. It gets harder when the first step is "just give us a call" and a phone call is the one thing that doesn't work for you.

Better Sense WA explores a calmer way in: plain language, clear costs, and contact options shown up front.

The topic is serious, so the jokes in this README are strictly about web development.

## ✨ Features

| | Feature | What it does |
|:---:|---|---|
| 📋 | **[Support quiz](questionnaire.html)** | Six questions, then a list of services based on the answers |
| 💸 | **[Cost guide](index.html)** | Labels support as free, subsidised or paid, because surprise bills help nobody |
| 📚 | **[19 guides](articles)** | Housing, relationships, pets, NDIS funding, braille tech, AI tools and more |
| 🚨 | **Crisis contacts** | At the top of the homepage and every article |
| 🔒 | **Private by design** | The quiz runs in the browser and doesn't save or send answers |

## 📸 Screenshots

### The support quiz

One question at a time, with a progress bar, so it never feels like a tax return.

<img src="docs/quiz.gif" width="760" alt="Working through the quiz one question at a time, ending on a personalised list of support services">

### Around the site

| Home | Cost guide |
|:---:|:---:|
| <img src="docs/home.jpg" alt="Homepage with crisis numbers, the demo notice and the heading Your mental health matters, full stop"> | <img src="docs/costs.jpg" alt="Cost guide with cards labelled free, gap fee and private"> |
| **Resources** | **An article** |
| <img src="docs/resources.jpg" alt="Grid of resource cards covering roommates, relationships and pets"> | <img src="docs/article.jpg" alt="Article page about braille keyboards and displays"> |

<details>
<summary>📱 <b>On a phone</b></summary>
<br>
<img src="docs/mobile.jpg" width="300" alt="Homepage on a phone, with crisis numbers at the top and large buttons">
</details>

## ♿ Accessibility

**What's in place**

- Crisis numbers sit first in the reading order on the homepage and articles
- Animations are toned down for people who prefer reduced motion
- Quiz options get stronger borders when high contrast is requested
- Text labels sit beside the emoji on quiz answers
- Phone numbers in the crisis bar are tappable links

**What still needs doing**

- A full test with screen readers and braille displays
- A formal WCAG audit
- Feedback from deafblind people, who are the experts here

An accessibility badge is easy to add. Earning it takes testing, so there isn't one yet.

## 🛠️ Built with

| Tool | Job |
|---|---|
| **HTML** | 21 pages, no framework |
| **[Bootstrap 5.3](https://getbootstrap.com/)** | Layout, navigation and responsive grid |
| **Custom CSS** | Colours, cards, quiz styling and motion preferences |
| **Vanilla JavaScript** | The whole quiz, with no `node_modules` folder the size of WA |
| **[Font Awesome 6.4](https://fontawesome.com/)** | Icons |
| **[Vercel](https://vercel.com/)** | Hosting, with a new deploy on every push to `main` |

## 🚀 Run it locally

There's no build step, no package manager and no 40-minute setup guide.

```bash
git clone https://github.com/thedalycreative/better-sense-wa.git
cd better-sense-wa
open index.html        # macOS
# start index.html     # Windows
# xdg-open index.html  # Linux
```

You can also download the ZIP and double-click `index.html`. You'll need to be online for Bootstrap and the icons to load.

## 📁 Project structure

```text
better-sense-wa/
├── index.html            # Homepage, cost guide and crisis contacts
├── questionnaire.html    # The support quiz and its logic
├── articles/             # 19 guides
├── css/
│   └── styles.css        # One stylesheet to rule them all
└── docs/                 # Screenshots and GIFs for this README
```

## 🗺️ Ideas for later

- [ ] Test with screen readers and braille displays
- [ ] Add a "skip to content" link
- [ ] Have the content reviewed by people with lived experience and clinicians
- [ ] Add sources and "last checked" dates to each guide
- [ ] Add Auslan video summaries

## ❓ FAQ

<details>
<summary><b>Is this a real organisation?</b></summary>
<br>
No. It's a concept project. The services it links to are separate organisations and aren't affiliated with this site.
</details>

<details>
<summary><b>Does the quiz save my answers?</b></summary>
<br>
No. Refresh the page and they're gone, which is more than most websites can say.
</details>

<details>
<summary><b>Why no React?</b></summary>
<br>
It's 21 pages of text and a quiz. React would have been like hiring a crane to hang a picture frame.
</details>

<details>
<summary><b>I spotted a mistake. What should I do?</b></summary>
<br>
Please <a href="https://github.com/thedalycreative/better-sense-wa/issues">open an issue</a>. Corrections are very welcome, especially from the community this was designed around.
</details>

---

<div align="center">

### 👨🏻‍💻 Made by [The Daly Creative](https://thedalycreative.com/)

Web development and coding training in Perth, WA.

**[🤟 Open the demo](https://better-sense-wa.vercel.app)**

*Built with care, caffeine and a healthy suspicion of carousels.*

</div>
