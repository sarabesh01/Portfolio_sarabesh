# Sarabeshwaran S — portfolio

A static, responsive portfolio for Sarabeshwaran S, positioned as an Automation & Software Engineer. It uses plain HTML, CSS, and JavaScript; there is no build step or third-party runtime dependency.

## Preview locally

Open `index.html` in a current browser. For local server preview, run from this folder:

```sh
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy

Upload `index.html` and the `assets/` directory to any static web host (for example, GitHub Pages, Netlify, Cloudflare Pages, or an existing web server). Keep the relative `assets/favicon.svg` path intact. Configure the host to serve `index.html` as the root page. Connect a custom domain through the chosen host's domain settings if needed.

## Before publishing

- Verify the employers, titles, dates, degree, CGPA, email address, and relocation statement against the current resume.
- Add only sanitized, public-safe project artifacts and links that you have permission to share.
- Fill the evidence prompts in each case study with your personal contribution, implementation details, validation approach, and substantiated outcomes. The source's 25% and 40% runtime reductions were omitted because workload and measurement conditions were not documented.
- Confirm the MSX Technologiees name and describe your exact role in the independent web and e-business-card work.
- Add a canonical URL and social preview image after the final domain is known, if desired.

## Accessibility and responsive behavior

The page includes a skip link, semantic landmarks and headings, labeled navigation, visible keyboard focus, expandable native `details` sections, responsive breakpoints, and a reduced-motion preference. The hero workflow illustration animates a data marker through input, processing, and validation steps. A low contrast animated grid and orbiting nodes sit behind the content, sections reveal as they enter view, and a thin bar tracks reading progress. Reduced motion preferences disable animated effects and keep content visible. The mobile menu updates `aria-expanded` and closes when a navigation link is selected.


