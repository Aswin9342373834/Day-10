# M Aswin Muthaiya — Personal Portfolio Website

A single-file, responsive personal portfolio website built with HTML, Tailwind CSS, and vanilla JavaScript.

🔗 **Live file:** `aswin-portfolio.html`

---

## 📌 Overview

This portfolio showcases my background as a B.Tech Information Technology student, including my education, technical skills, projects, certifications, achievements, and contact details. The design uses a code-editor/terminal theme to reflect a developer identity — JSON-style profile cards, monospace labels, and terminal-style section markers.

---

## ✨ Features

- **Hero section** with animated typing effect and social links (GitHub, LinkedIn, Email)
- **About Me** section with education timeline
- **Skills** section with animated progress bars (technical skills) + tag clouds (tools & soft skills)
- **Projects** section with 3 project cards, tech stack tags, and GitHub links
- **Achievements & Certifications** section
- **Contact** section with a working front-end form and direct contact links
- **Dark/Light mode toggle** (saved across visits)
- **Fully responsive** — works on mobile, tablet, and desktop
- **Smooth scroll animations** (scroll-reveal effects)
- **Active navigation highlighting** as you scroll
- **SEO meta tags** included (title, description, keywords, Open Graph)
- **Single HTML file** — no build step, no dependencies to install

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | Tailwind CSS (via CDN) |
| Fonts | Space Grotesk, Inter, JetBrains Mono (Google Fonts) |
| Interactivity | Vanilla JavaScript (no frameworks) |
| Icons | Inline SVG |

---

## 📂 File Structure

```
├── aswin-portfolio.html   # Complete portfolio website (single file)
└── README.md              # This file
```

---

## 🚀 How to Run

1. Download `aswin-portfolio.html`.
2. Double-click it to open in any modern browser (Chrome, Edge, Firefox, Safari).
3. No installation, server, or build step required.

---

## 🌐 How to Deploy (Optional)

### Netlify (drag-and-drop, easiest)
1. Go to [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop `aswin-portfolio.html` (rename it to `index.html` first)
3. Get a live public URL instantly

### Vercel
1. Create a new GitHub repo and push this file (renamed to `index.html`)
2. Go to [vercel.com](https://vercel.com), import the repo
3. Deploy — Vercel auto-detects static HTML

---

## 🧩 Customization Guide

| What to change | Where |
|---|---|
| Name, title, bio | `<section id="home">` and `<section id="about">` |
| Skills & proficiency % | `<section id="skills">` → `data-level` attributes |
| Projects | `<section id="projects">` → each `.project-card` block |
| Certifications/Achievements | `<section id="achievements">` |
| Contact links | `<section id="contact">` |
| Colors | `tailwind.config` script block (`signal`, `amber`, `ink` color tokens) |
| Fonts | `<link>` tag in `<head>` + `fontFamily` in `tailwind.config` |

---

## 📋 Sections Included

1. Hero (intro + typing animation + social links)
2. About Me
3. Skills (technical bars + tools + soft skills)
4. Projects
5. Achievements & Certifications
6. Contact (form + direct links)

---

## 👤 Author

**M Aswin Muthaiya**
B.Tech Information Technology Student, Prathyusha Engineering College

- 📧 aswinmuthaiya43@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/m-aswin-muthaiya)
- 💻 [GitHub](https://github.com/Aswin9342373834)

---

## 📝 Notes / Learnings (Day 10)

_Add your personal reflections here for the `day10.md` writeup — e.g., what you learned about prompting Claude for full-stack generation, what you customized manually, and any challenges faced._
