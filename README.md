# Final Project — Responsive Portfolio Layout

Final web project for Module 1. The layout is built using Flexbox and CSS Grid with `gap`, and required component styles are organized into modular SCSS files.

**Live Demo (GitHub Pages):** [View Website](https://mailsvladimir7r-2.github.io/project12e-d/)

## Project Goal
Create a semantic, accessible, and fully responsive portfolio website based on a Figma design layout using modern styling approaches (modular SCSS, BEM methodology, CSS Custom Properties) and Git version control.

## Technologies Used
* **HTML5:** Semantic markup (`header`, `nav`, `main`, `section`, `footer`, `details`), logical heading hierarchy (`h1–h3`), and keyboard accessibility.
* **CSS3:** Flexbox, CSS Grid, `gap` property, CSS Custom Properties (`:root`), Mobile First responsiveness starting from `320px`, and support for `prefers-reduced-motion` and `:focus-visible`.
* **SCSS (Dart Sass):** Modular architecture (`@use` / `@forward`), design tokens, parameterized mixins, BEM methodology, and moderate selector nesting (up to 3 levels).
* **Node.js / npm:** Automated SCSS-to-CSS compilation using `sass`.
* **Git / GitHub Pages:** Version control with Conventional Commits and live website deployment.

## Project Structure
```text
project12e-d/
├── index.html              # Main page with semantic HTML5 markup
├── style.css               # Base styles, design tokens (:root), and grids
├── css/
│   └── main.css            # Compiled CSS generated from SCSS modules
├── scss/
│   ├── abstracts/
│   │   ├── _variables.scss # SCSS design tokens
│   │   ├── _mixins.scss    # Parameterized mixins
│   │   └── _index.scss     # Facade module using @forward
│   ├── sections/
│   │   ├── _header.scss    # Header and mobile navigation styles
│   │   └── _hero.scss      # Hero section and button styles
│   └── main.scss           # Main entry point importing partials via @use
├── images/                 # Icons and video poster preview
├── videoplayback.mp4       # Video for the "How I Work" section
├── .gitignore              # Excludes node_modules from version control
├── package.json            # Project configuration and compilation scripts
└── README.md               # Project documentation
```

## Build Instructions
**Node.js and Dart Sass CLI (`sass`)** are used to compile SCSS into CSS.

1. Install project dependencies:
   ```bash
   npm install
   ```
2. Compile styles once:
   ```bash
   npm run sass:build
   ```
3. Watch for file changes during development:
   ```bash
   npm run sass:watch
   ```

## Testing Results
* **Compilation Tool:** Dart Sass (`sass` v1.109.0 via `npm run sass:build`). Compiled cleanly with zero errors or warnings.
* **Tested Browsers & Viewports:** Google Chrome, Mozilla Firefox, Microsoft Edge; verified at `320px`, `375px`, `480px`, `768px`, `1200px`, and `1440px` in DevTools Device Mode.
* **Accessibility & Motion:** Verified keyboard navigation using the `Tab` key (visible `:focus-visible` outlines work across all links, buttons, and video controls) and tested `prefers-reduced-motion: reduce` emulation.
* **Post-Deployment Check:** Successfully deployed on GitHub Pages. After hard reload, all fonts, stylesheets (`style.css` and `css/main.css`), images, and video assets load with status `200`, with no horizontal scrolling from `320px` upward.
