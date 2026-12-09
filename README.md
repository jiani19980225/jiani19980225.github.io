# Jiani (Elva) He — personal website

Research and professional portfolio for GitHub Pages, written so collaborators and recommendation-letter writers can find achievements, papers, and profile links quickly.

**Live website:** https://jiani19980225.github.io/

## Pages

- `index.html`: mission and positioning, profile links, credentials, achievement stats, three research directions, lead-author papers, a short "beyond the work" section, and a copyable bio for anyone writing about the work.
- `research.html`: a reverse-logistics study, contribution and evaluation boundaries, three research directions, implementation questions, and policy context.
- `notes.html`: accessible research writing and three companion code/benchmark projects, with reproduction guides and evaluation scope.
- `return-notes.html`: a plain-language SSADS explainer, clearly labeled hypothetical examples, and questions to ask before a real-workflow pilot.
- `philosophy.html`: life stories, two stories about acting and deciding ("In practice"), and a closing belief. First-person stories are limited to experiences Jiani He has confirmed.
- `publications.html`: all papers grouped by lead-author and other conference papers (an under-review group appears when needed), with DOIs, code, and BibTeX.
- `experience.html`: experience, education, service and mentoring, skills.
- `cv.html` and `assets/Jiani_He_CV.pdf`: web and PDF CV.

## Edit the website

The published site is plain HTML, CSS, and JavaScript. Nothing needs to be installed to serve it.

- `content.json`: all text content: profile links, stats, bio, highlights, research streams, importance and CET mapping, philosophy, publications, experience, education, skills. `photo` points to the portrait (`assets/headshot.jpg`); leave it empty to show the monogram instead.
- `scripts/build.py`: page layouts. Run `python3 scripts/build.py` after editing content or templates, and commit the generated HTML files.
- `scripts/build_cv.py`: regenerates the PDF CV from `content.json`. Requires `reportlab`.
- `scripts/build_images.js`: regenerates `assets/og-image.png` (link preview) and `assets/apple-touch-icon.png`. Requires Playwright.
- `assets/styles.css`: palette, typography, layout, dark theme, print styles.
- `assets/site.js`: mobile menu, theme toggle, BibTeX dialog, copy-bio button.

Preview locally with `python3 -m http.server 8000` and open http://localhost:8000.

## Design

Colors are applied by section: a warm cream page (`#FBF8F2`) with white cards; a sky-blue wash (`#E5F2FD` → `#EBF5FD`) at the top of each page and on alternating sections; a deep steel-navy band (`#17375C`) with champagne-gold figures (`#E4BB68`) for achievements and service; a champagne section (`#FBF6EE` → `#FDF2E2`) for selected papers; a cream header and footer (`#F2F1E7`); steel-blue actions (`#3375B1`); and charcoal headings (`#252829`). Gold (`#C8963E`, with `#8C6422` for small text) marks highlights and first-author work. Type is Newsreader for headings and Inter for text, from Google Fonts with system fallbacks. Page structure is inspired by https://yvonnexu442.github.io/research.html; the code is original.

## Deployment

GitHub Pages serves the repository root from `main`. Pushing the generated files republishes the site. `.nojekyll` enables plain static serving.

## Content sources

- Experience and education: the Jiani He Data Science Consultant resume. The phone number is intentionally left out.
- Portrait: supplied by Jiani He; cropped to a square with image metadata removed.
- Papers: public arXiv and SSRN records listed in `content.json` (checked December 2026, including the AICCC 2026 cloud-provisioning paper and the corrected DACRI author name), and the Google Scholar profile https://scholar.google.com/citations?user=QoV_NDIAAAAJ&hl=en.
- CET alignment: Appendix A of the August 2026 National Security Science and Technology Strategy (current list, 14 areas; area names supplied by Jiani He and consistent with public coverage), the February 2024 CET List Update for AI subfield names, and America's AI Action Plan (July 2025) for data center infrastructure. The mapping is the author's own.
- Data center supply-chain context of the Accenture role: supplied by Jiani He.
- Research-note examples are newly written hypothetical illustrations, not client records, benchmark observations, or model outputs. The SSADS explanation is based on the full paper and repository manifest. Pilot questions describe prospective evaluation rather than completed deployments.
- Code summaries and reproduction links are checked against the public SSADS, DACRI, and forecast-stability repositories. Authorship links lead to the full collaborative publication records.
- The IEOM late-delivery paper is confirmed by Jiani He; its SSRN preprint is pending, so the site links to its Google Scholar record (`scholar_url`) until an archive link exists. The Publications page opens with a "Find every paper" index linking each paper's public record.
- Conference details for shared papers (the IEOM late-delivery manuscript, ICOAI submission of the routing paper, ICECCME dates and location, AIBThings full name): co-author Yihua Xu's public website, last verified 2026-10-26.

The conferences have concluded; proceedings publication is pending, and the site does not claim final publication. Citation metrics are a dated snapshot of Google Scholar (`scholar_metrics` in `content.json`); update the date when refreshing them. The site has no analytics, cookies, or backend; the theme preference is stored only in the visitor's browser.
