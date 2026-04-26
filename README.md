# Gugan Ravi — Digital Resume

A personal resume website built with pure HTML and CSS. No frameworks, no dependencies — just clean, semantic code with a polished design.

## Live Site



---

## Features

- Light / Dark theme toggle with localStorage persistence
- Fully responsive — mobile, tablet, and desktop
- Smooth scroll-reveal animations on page load and scroll
- Animated skill proficiency bars
- Interactive project cards with hover effects
- Semantic HTML5 structure (header, main, aside, article, footer)
- CSS Variables for easy theming and customization

---

## Project Structure
---

## Sections

- **Hero** — Name, title, summary, and contact links
- **Skills** — Languages, frameworks, tools, and proficiency bars
- **Experience** — Timeline of work history with achievements
- **Projects** — Card grid of selected personal and open source work
- **Education** — Degrees and courses

---

## How to Customize

**Change your name and details**
Open `index.html` and update the name, job title, location, email, phone, and social links in the hero section.

**Change the accent color**
Open `style.css` and update these two variables at the top:
```css
:root {
  --accent: #B85C2A;        /* light theme color */
}
[data-theme="dark"] {
  --accent: #D4784A;        /* dark theme color */
}
```

**Replace the profile picture**
Swap the `src` in the `<img class="hero-avatar">` tag in `index.html` with your own photo filename.

**Add or remove experience / projects**
Copy an existing `<article class="timeline-item">` or `<article class="project-card">` block in `index.html` and update the text content.

---

## Running Locally

No build step needed. Just open `index.html` directly in any browser:

```bash
# Option 1 — open directly
open index.html

# Option 2 — serve with Python
python3 -m http.server 8000
# then visit http://localhost:8000
```

---

## Deployment

Hosted on **GitHub Pages**.

To deploy your own copy:
1. Fork or clone this repository
2. Go to Settings → Pages
3. Set source to `main` branch, `/ (root)` folder
4. Your site will be live at `https://yourusername.github.io`

---

## Built With

- HTML5
- CSS3 (Custom Properties, Grid, Flexbox, Animations)
- Vanilla JavaScript (IntersectionObserver, localStorage)
- [Google Fonts](https://fonts.google.com) — Cormorant Garamond, DM Sans, DM Mono

---

## License

This project is open source and available under the [MIT License](LICENSE).  
Feel free to use it as a template for your own resume.
