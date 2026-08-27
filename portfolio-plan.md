# Personal Portfolio Website — Plan

## Overview
A single-page, minimal, responsive static portfolio site (HTML/CSS/JS, no build step) hosted on GitHub Pages. All sections in one scrollable page with a sticky navigation bar.

## Tech Stack
- **HTML5** — semantic structure
- **CSS3** — mobile-first, minimal design, CSS variables for theming
- **Vanilla JavaScript** — no frameworks, no dependencies
- **GitHub Pages** — hosting (push to `main`/`gh-pages` branch)

## File Structure
```
portfolio/
├── index.html
├── styles.css
├── script.js
└── README.md (optional, for GitHub repo)
```

## Sections (top to bottom)

### 1. Sticky Navigation Bar
- Logo/name on left
- Anchor links: Home, About, Projects, Skills, Experience, Contact
- Hamburger menu for mobile (toggle class)
- Dark/light theme toggle button

### 2. Hero Section
- Large name + headline ("Computer Science Student | Aspiring Developer")
- Short intro paragraph
- Call-to-action buttons: "View Projects" (scrolls down), "Contact Me" (scrolls to contact)
- Optional: subtle background gradient or animated accent

### 3. About Section
- Brief bio paragraph
- "Why I love coding" / interests
- Maybe a small photo (optional)

### 4. Projects Section
- Grid of project cards (3 columns on desktop, 1-2 on mobile, 1 on small phones)
- Each card: project title, short description, tech tags, links (GitHub + Live Demo)
- Filter buttons: All, Web, Frontend, Backend, etc. (JavaScript filters cards)
- Empty state message if no projects match filter

### 5. Skills Section
- Grouped by category: Languages, Frameworks, Tools
- Simple tag list or horizontal bar visualization

### 6. Experience / Education Section
- Timeline or simple list
- School, degree, expected graduation
- Relevant coursework, internships, or achievements

### 7. Contact Section
- Contact form (name, email, message) — can use a simple `mailto:` form or Formspree
- Social links: GitHub, LinkedIn, email
- "Let's work together" message

### 8. Footer
- Name, copyright year, "Built with HTML/CSS/JS"
- Back-to-top button (appears on scroll)

## JavaScript Features
- Mobile hamburger menu toggle
- Smooth scroll for anchor links
- Project filter buttons
- Dark/light theme toggle (persisted in `localStorage`)
- Back-to-top button visibility on scroll
- Active nav link highlighting on scroll (scrollspy)
- Contact form validation (basic)

## Design Principles
- Minimal: lots of whitespace, clean typography (system font stack)
- Color palette: 1-2 accent colors + neutral background
- Responsive: mobile-first media queries (600px, 900px, 1200px)
- Accessible: semantic tags, ARIA labels, keyboard navigation, focus states
- Fast: no external dependencies, no build step

## GitHub Pages Setup
1. Create repo on GitHub
2. Push `index.html`, `styles.css`, `script.js` to `main` branch
3. Settings → Pages → Source: `main` / `/` root
4. Site URL: `https://<username>.github.io`

## Next Step
Switch to **Code mode** to actually create the three files with real placeholder content (your name, projects, skills). I'll fill in the code once you confirm.