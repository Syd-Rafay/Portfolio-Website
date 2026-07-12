<!-- Copilot instructions for repository-specific AI coding agents -->
# Repo overview
- Purpose: a single-page static portfolio site built with plain HTML and CSS only.
- Key files: `index.html` (single-page content, semantic sections and anchors) and `style.css` (the entire visual system, organized top-to-bottom to mirror the HTML order).

# Big picture for an agent
- This is not a multi-service app — there is no backend, build system, or JS runtime. Treat edits as static site changes.
- Navigation is anchor-based: section ids in `index.html` (e.g. `#projects`) map directly to layout sections. Do not add JS to change this behavior.
- Styling is componentized via CSS variables in `:root` and BEM-like class names (examples: `navbar__inner`, `hero__content`, `project-card`). Prefer updating variables over sprinkling new colors.
- Interactive patterns are implemented purely with CSS (e.g. mobile nav toggle uses a hidden checkbox `#nav-toggle` and the label; hero circuit background is composed with CSS gradients). Preserve these CSS-only implementations unless the user asks to add JS.

# Workflows & commands
- No build step. Preview by opening `index.html` in a browser or serving the directory:
  - Quick test (Python): `python -m http.server 8000` and open `http://localhost:8000`
  - Node quick-serve: `npx http-server . -p 8000` (if Node available)
- Debugging: use browser DevTools (Elements, Styles, Responsive mode). To change global colors, edit `:root` variables in `style.css` (example: `--color-accent`).

# Project-specific conventions
- CSS file ordering mirrors the HTML document — add new component styles where the corresponding section appears in `style.css`.
- Reusable primitives exist: `.card`, `.badge`, `.btn`. Use those instead of creating duplicate styles.
- Typography: headings use `--font-heading` and body uses `--font-body`. Preserve these variables for consistent typography.
- Accessibility: focus-visible styles exist. Keep `aria-label` and semantic tags (`<main>`, `<section>`, `<nav>`, `<header>`) when adding content.

# Examples
- Add a new project: copy an existing `<article class="card project-card">` block in `index.html` and update the title/description/tags. Styles will pick up automatically via `.project-card` and `.badge` classes.
- Change primary accent color: update `--color-accent` in `style.css`'s `:root`.
- Make mobile nav changes: edit the checkbox `#nav-toggle` markup in `index.html` and adjust `.navbar__toggle-label` or `.navbar__toggle-input` rules in `style.css`.

# What not to do
- Do not introduce JavaScript to solve layout or navigation problems — the site intentionally avoids JS.
- Do not add image assets unless necessary; the current design favors CSS-driven visuals.

# Edit & PR guidance for agents
- Keep changes minimal and localized: update `index.html` and `style.css` together when they relate to the same visual change.
- If adding a new section, add its styles in `style.css` near the other section rules to follow the file's organization.
- Include a short PR description mentioning which section (`#id`) was changed and why.

# Feedback request
If anything in these instructions is unclear or you want additional examples (e.g., adding a new card type, accessibility checks, or sample PR templates), tell me what you'd like to see next.
