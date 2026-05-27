# 🌐 Kiran Siddique — Personal Portfolio

> A fully handcrafted personal portfolio website built with pure HTML, CSS, and Vanilla JavaScript — no frameworks, no build tools, just clean code and creative engineering.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20Portfolio-0055ee?style=for-the-badge&logo=googlechrome&logoColor=white)](https://kiransiddique.github.io/FinalPortfolioself/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

---

## ✨ Features

- 🎨 **Dark / Light Mode** — smooth theme toggle with persistent CSS variables
- 🖱️ **Custom Cursor** — animated dual-ring cursor with blend mode effects
- 🌌 **3D Hero Canvas** — Three.js WebGL animated background in the hero section
- ✨ **Particle System** — floating canvas-based particles across the entire page
- 🎬 **GSAP Animations** — scroll-triggered reveal animations and hero entrance sequences
- 📊 **Radar Skill Chart** — animated Canvas 2D radar chart for skill visualization
- 🗂️ **Project Filter** — live category filtering (AI, Web, Data, Distributed, Algo)
- 📱 **Fully Responsive** — mobile-first layout using CSS Grid and Flexbox
- 🔤 **Glassmorphism UI** — frosted glass cards with `backdrop-filter` and subtle shadows
- 🔠 **Typography System** — three-font hierarchy (Display · Body · Mono)
- 🏆 **Dynamic Sections** — Experience, Projects, Skills, Certifications, Awards, Workshops

---

## 🛠️ Built With

### Core
| Technology | Purpose |
|------------|---------|
| **HTML5** | Semantic structure, Canvas elements |
| **CSS3** | Custom properties, Grid, Flexbox, Animations, Glassmorphism |
| **Vanilla JavaScript** | All interactivity — zero dependencies in logic |

### Libraries (CDN)
| Library | Version | Purpose |
|---------|---------|---------|
| [GSAP](https://greensock.com/gsap/) | 3.12.5 | Hero entrance animations, scroll-triggered reveals |
| [ScrollTrigger](https://greensock.com/scrolltrigger/) | 3.12.5 | Animate elements as they enter the viewport |
| [Three.js](https://threejs.org/) | r128 | WebGL 3D animated canvas in hero section |

### Fonts (Google Fonts)
| Font | Style | Used For |
|------|-------|----------|
| **Bebas Neue** | Display | Hero title, section headings |
| **Space Grotesk** | Body | Paragraphs, descriptions, cards |
| **JetBrains Mono** | Monospace | Labels, tags, metadata, badges |

---

## 🎨 Design System

### Color Palette
```css
/* Light Mode */
--electric:     #0055ee;   /* Primary accent — blue */
--electric-light: #4d8eff; /* Hover states */
--electric-pale:  #eaf0ff; /* Tag backgrounds */
--gold:         #c9a84c;   /* Awards & highlights */
--ink:          #111110;   /* Primary text */
--charcoal:     #2a2825;   /* Dark surfaces */
--dark-gray:    #5a5652;   /* Secondary text */
--off-white:    #f8f8f6;   /* Section backgrounds */

/* Dark Mode overrides applied via body.dark class */
```

### Key CSS Techniques
- **CSS Custom Properties** — entire theme controlled via `:root` variables
- **`clamp()`** — fluid responsive typography without media queries
- **`backdrop-filter: blur()`** — glassmorphism card effect
- **`mix-blend-mode: multiply`** — custom cursor blending
- **CSS Grid + Flexbox** — two-column layouts, project grids, info cards
- **`@keyframes`** — pulse dot, scroll line, fade-in animations

---

## 📁 Project Structure

```
portfolio/
│
├── index.html          # Single-file portfolio — all HTML, CSS & JS in one file
│
└── README.md           # This file
```

> The entire portfolio is a **single HTML file** — all CSS is in `<style>` tags and all JavaScript is in `<script>` tags. No build step, no npm install, no bundler needed.

---

## 🚀 Sections

| # | Section | Description |
|---|---------|-------------|
| 1 | **Hero** | Animated name reveal, stats counter, floating badges, 3D canvas background |
| 2 | **About** | Bio, personal info cards, glassmorphism layout |
| 3 | **Experience** | Timeline of internships and roles with hover accent line |
| 4 | **Projects** | Filterable project grid — 15+ projects with category tags and live links |
| 5 | **Skills** | Animated radar chart + categorized skill badges |
| 6 | **Certifications** | 17+ Coursera certifications from Google, IBM, Stanford, AWS, DeepLearning.AI |
| 7 | **Awards** | Honours, scholarships, competition wins |
| 8 | **Workshops** | Seminars, webinars, leadership programs with certificate details |

---

## ⚙️ How to Run Locally

No setup required — just open the file:

```bash
# Clone the repo
git clone https://github.com/KiranSiddique/KiranSiddique.git

# Open directly in browser
open portfolio.html
# OR just double-click the file
```

No Node.js, no npm, no build tools needed. It just works. ✅

---

## 📸 Preview

| Hero Section | Projects Grid | Skills Radar |
|:---:|:---:|:---:|
| 3D animated canvas + GSAP title reveal | Live category filter — 5 tabs | Animated Canvas 2D radar chart |

---

## 🤝 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kiran%20Siddique-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/kiran-siddique-a09514355)
[![GitHub](https://img.shields.io/badge/GitHub-KiranSiddique-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/KiranSiddique)
[![Email](https://img.shields.io/badge/Email-kiransiddique406@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:kiransiddique406@gmail.com)

---

<div align="center">

**Built with 🖤 by Kiran Siddique · Rawalpindi, Pakistan**

*"Design is intelligence made visible."*

</div>
