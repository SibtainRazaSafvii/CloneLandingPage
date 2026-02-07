# Cursor Landing Page Clone

A desktop-only landing page that visually and structurally clones the [Cursor.com](https://cursor.com) homepage. Built with plain HTML and CSS—no JavaScript, no frameworks—suitable for learning and customizing.

## What's inside

- **HTML5** semantic structure (`header`, `nav`, `main`, `section`, `footer`)
- **CSS** in a single file with a dark theme and simple layout (flexbox and grid)
- **No JavaScript**, Tailwind, or other frameworks
- **Desktop-first** layout (no responsive breakpoints)

## Project structure

```
CloneLandingPage/
├── index.html          # Main page markup
├── styles.css          # All styles
├── README.md           # This file
└── assets/             # Images and logos
    ├── Cursor_Logo_0.svg
    ├── Cursor_Logo_1.png
    ├── Cursor_Logo_2.svg
    ├── Cursor_Logo_3.png
    ├── Cursor_Icon_4.jpeg
    ├── Cursor_Banner_5.jpeg
    ├── landingpagebg.webp
    └── homepage-team-photo-1.webp
```

## Page sections

| Section | Description |
|--------|-------------|
| **1 – Navbar** | Logo, nav links (Product, Enterprise, Pricing, Resources), Sign in + Download buttons |
| **2 – Hero** | Headline and “Download for Windows” CTA with product screenshot |
| **3 – Trusted by** | Row of logo placeholders |
| **4–6 – Features** | Three two-column blocks (text + image), alternating layout |
| **7 – Feature cards** | Grid of four feature cards |
| **8 – Testimonials** | Three quote cards |
| **9 – Use cases** | Three cards with image, title, and short description |
| **10 – Changelog** | List of dated updates |
| **11 – Team** | Team image and short “Join the team” block |
| **Final CTA** | Centered headline and primary button |
| **Footer** | Logo, copyright, and link columns (Product, Company, Resources) |

## How to run

### Option 1: Live Server (recommended)

1. Install the **Live Server** extension in Cursor/VS Code.
2. Right-click `index.html` in the file explorer.
3. Choose **Open with Live Server**.
4. The page opens in your browser and reloads when you save files.

### Option 2: Python

If you have Python installed:

```bash
# From the project folder
python -m http.server 8080
```

Then open **http://localhost:8080** in your browser.

### Option 3: Node (npx serve)

```bash
npx serve
```

Open the URL shown in the terminal (e.g. http://localhost:3000).

## Assets

All images live in the `assets/` folder. The HTML references them by path (e.g. `./assets/Cursor_Banner_5.jpeg`). If you rename or replace files, update the `src` attributes in `index.html` to match.

## Customization

- **Colors:** Edit the color values in `styles.css` (e.g. `#020617`, `#2563eb`, `#f9fafb`).
- **Content:** Change headings, links, and button text directly in `index.html`.
- **Layout:** Adjust `.container` `max-width` and section padding in `styles.css`.

## License

This is a learning/portfolio project. Cursor and related branding belong to their respective owners.
