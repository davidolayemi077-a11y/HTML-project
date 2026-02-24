# Copilot instructions — amike-portfolio

Purpose
- Help an AI editing this small static portfolio site (single-page HTML + assets).

Big picture
- This is a static, single-page site: the canonical content lives in [index.html](index.html).
- Styles are in a single stylesheet: [style/style.css](style/style.css).
- Images live in the `images/` folder (filenames include spaces in some cases).
- The `pages/` folder contains placeholder files (`pages/about.html`, `pages/contact.html`, `pages/services.html`) but the live site uses inline sections inside `index.html`.

Key patterns and where to change things
- Content: edit sections inside `index.html`. Sections use IDs: `Home` (note case), `services`, `about`, `skills`, `portfolio`, `blog`, `contact`.
- Navigation: header links in `index.html` use anchor hrefs like `#home` — confirm ID/anchor casing matches (common mismatch: `#home` vs `id="Home"`).
- Styles: single-file CSS. Use [style/style.css](style/style.css) for layout, reset and global rules (the file starts with a global reset).
- Icons: Font Awesome loaded via CDN in `index.html`; keep that script tag when adding icons.
- Images: references use relative paths `./images/<name>`. Filenames contain spaces (e.g., `images/man smiling.png`) — preserve exact names or update all references if renaming.

Conventions & discovered quirks (do not assume changes)
- `pages/` files are unused by default — adding content there won't change the site unless you update `index.html` or the header links to point to the new file.
- HTML has a few small markup issues (extra `</button>`; inconsistent ID casing). After edits, validate in-browser.
- No JS or build tooling present; changes are served directly by opening the HTML or using a simple static server.

Local workflow (how to preview and verify)
- No build step: preview by opening [index.html](index.html) in a browser or use VS Code Live Server.
- Quick smoke checks: confirm nav anchors scroll to sections, icons render (Font Awesome), and all image paths load.

How to add a page or update routing
- Option A (fast): add a new section in `index.html` with a matching `id` and a header link to `#your-id`.
- Option B (new file): create `pages/yourpage.html` and update header nav `<a>` to point to `pages/yourpage.html` (remember this switches from single-page anchors to separate pages).

Examples (actionable edits)
- Fix nav anchor mismatch: change `<section id="Home">` to `<section id="home">` in [index.html](index.html).
- Update styles: change layout rules in [style/style.css](style/style.css) — this file contains the global reset at the top.

If you are unsure
- Preview locally and report the failing selector or broken asset path with the file and line number.
- Avoid renaming image files with spaces unless you update every reference and confirm in-browser.

Next steps / feedback
- If you'd like, I can (a) normalize section IDs to lowercase, (b) remove unused placeholder files in `pages/`, or (c) add a README describing the developer workflow. Tell me which you'd prefer.
