# Task 1: DevPulse Cloud — Interactive Onboarding Form

A responsive developer account signup interface built with semantic HTML5, mobile-first CSS Grid/Flexbox, and vanilla JavaScript as part of my **Front-End Development Internship** at **Codveda Technologies**.

## Live Demo & Repository
- **Live Site:** [Add GitHub Pages / Vercel URL here]
- **Main Internship Repository:** [Codveda Front-End Internship](../../README.md)

---

## Preview
![DevPulse Cloud Onboarding Form Preview]images/Screenshot_14-12-2026_132858_.jpeg

---

## Key Features
- **Mobile-First Responsive Layout:** Stacks cleanly in a single-column layout on mobile viewports and transitions into a balanced two-column CSS Grid layout (`1fr 1fr`) on desktop screens (`60em` / `960px+`), using fluid `clamp()` typography.
- **Custom Client-Side Validation (`script.js`):**
  - Intercepts form submission (`e.preventDefault()`) and validates `First Name`, `Last Name`, `Email Address`, and `Password` against empty or whitespace-only inputs.
  - Dynamically injects field-specific error messages, inline error icons (`images/icon-error.svg`), and red border highlights when validation fails, and automatically cleans them up once resolved.
- **Accessible Focus & Visual Hierarchy:** Uses `:focus-visible` outlines, high-contrast trial banner callouts, and clear interactive button hover states.

---

## Tech Stack
- **Markup:** HTML5 (`<main>`, semantic form groups)
- **Styling:** CSS3 (CSS Grid, Flexbox, `clamp()`, responsive media queries)
- **Interactivity:** Vanilla JavaScript (DOM selection, `insertAdjacentHTML`, form reset flow)

---

