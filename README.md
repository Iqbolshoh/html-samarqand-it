# 🌄 Samarqand & IT — Developer Landing Page

A one-page, dark-themed landing page for a full-stack developer from Samarkand, Uzbekistan. 🇺🇿 Its motto: **"Code that connects cultures & creativity."** It has a hero with quick stats, a services section, animated counters and a contact call to action.

Everything lives in a single `index.html` file (HTML, CSS and vanilla JavaScript). No build step, no dependencies, no frameworks. ⚡

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Dependencies-none-success.svg?style=for-the-badge" alt="No dependencies">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🧭 Page Sections](#-page-sections)
- [🚀 Getting Started](#-getting-started)
- [🎨 Customizing](#-customizing)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 🌌 **Dark gradient theme** with blue-to-purple gradient text, glassy cards and a custom scrollbar.
- 🦸 **Hero section** with a badge, headline, call-to-action button, three quick stats and an inline SVG illustration.
- 🔁 **Badge that changes** from "From Samarkand to the world" to "Code. Culture. Creativity." three seconds after the page loads.
- 🧩 **Three service cards** (Frontend, Backend, UI/UX) that lift and glow on hover.
- 🔢 **Animated counters** (years of code, languages spoken, projects shipped, coffees per month) that count up once, when the section scrolls into view.
- 🧭 **Smooth scrolling** from the navigation links and buttons to each section.
- 📱 **Responsive layout:** below 780 px the navbar and hero stack and the cards go to one column.
- 🪶 **One file, zero dependencies:** open `index.html` and it works.

## 📸 Screenshots

### 🖥 Desktop

| Full page |
| :---: |
| ![Full page on desktop](./screenshots/desktop-full.webp) |

| Hero on load | Hero after the badge change |
| :---: | :---: |
| ![Hero](./screenshots/desktop-hero.webp) | ![Hero with the changed badge](./screenshots/desktop-hero-badge.webp) |

| Services | Service card on hover |
| :---: | :---: |
| ![Services](./screenshots/desktop-services.webp) | ![Service card hover](./screenshots/desktop-services-hover.webp) |

| Animated counters (finished) | Contact call to action |
| :---: | :---: |
| ![Counters](./screenshots/desktop-stats.webp) | ![Contact](./screenshots/desktop-contact.webp) |

### 📱 Mobile (390 px)

| Hero | Hero after the badge change | Services |
| :---: | :---: | :---: |
| ![Mobile hero](./screenshots/mobile-hero.webp) | ![Mobile hero badge](./screenshots/mobile-hero-badge.webp) | ![Mobile services](./screenshots/mobile-services.webp) |

| Counters | Contact | Full page (top) | Full page (bottom) |
| :---: | :---: | :---: | :---: |
| ![Mobile counters](./screenshots/mobile-stats.webp) | ![Mobile contact](./screenshots/mobile-contact.webp) | ![Mobile full page, top](./screenshots/mobile-full-1.webp) | ![Mobile full page, bottom](./screenshots/mobile-full-2.webp) |

## 🧭 Page Sections

| Section | Anchor | What it shows |
| --- | --- | --- |
| 🏠 Navbar | — | "SAMIT" logo, links to every section and a "Let's Talk" button |
| 🦸 Hero | — | Headline, pitch, "Start a project" button, 3 stats, SVG star |
| 🧩 Services | `#services` | "What I Deliver": Frontend Magic, Backend Power, UI/UX Soul |
| 🔢 Facts | `#stats` | Four counters that animate on scroll |
| 📩 Connect | `#contact` | "Let's create something legendary": email (mailto) and portfolio buttons, plus Instagram, GitHub, Telegram and LinkedIn links |
| 🦶 Footer | — | Copyright line |

## 🚀 Getting Started

```bash
git clone https://github.com/Iqbolshoh/html-samarqand-it.git
cd html-samarqand-it
```

Then either:

- 📂 open `index.html` straight in your browser, or
- 🌐 serve the folder locally, for example:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## 🎨 Customizing

Everything is in `index.html`:

- ✏️ **Texts:** edit the hero, service cards and call to action directly in the HTML.
- 🔢 **Counter targets:** change `targetExp`, `targetLang`, `targetProj` and `targetCoffee` in `animateNumbers()`.
- 🎨 **Colors:** the main palette is `#0a0f2c` (background), `#3b82f6` (blue), `#c084fc` (purple) and `#facc15` (counter yellow), set in the `<style>` block.
- ⏱ **Badge delay:** the `setTimeout(..., 3000)` at the end of the script.

## 🗂 Structure

```text
html-samarqand-it/
├── index.html     # the whole page: markup, styles and script
├── screenshots/   # README screenshots (WebP)
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

- 🧱 **HTML5** — single-page markup with an inline SVG
- 🎨 **CSS3** — Flexbox, gradients, `backdrop-filter`, transitions and a media query
- ⚙️ **Vanilla JavaScript** — scroll-triggered counters, smooth scrolling and a timed badge swap

## 🤝 Contributing

Contributions are welcome! 🎉

1. 🍴 Fork the repository
2. 🌿 Create a branch: `git checkout -b feature/my-idea`
3. 💾 Commit your changes: `git commit -m "feat: add my idea"`
4. 🚀 Push and open a pull request

Ideas: a mobile hamburger menu, a light theme toggle, or a real contact form.

## 📄 License

This project is licensed under the [MIT License](./LICENSE).

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
