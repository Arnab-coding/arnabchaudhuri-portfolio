# Dr. Arnab Chaudhuri — Professional Portfolio

A responsive, multi-page portfolio built with semantic HTML, CSS and vanilla JavaScript. Designed for GitHub Pages hosting.

## Pages
- `index.html` — Home
- `about.html` — Biography and career timeline
- `clinical.html` — Clinical practice and affiliations
- `ai-projects.html` — Healthcare AI and digital projects
- `books.html` — Published books and purchase links
- `education.html` — Qualifications, certificates and faculty activity
- `contact.html` — Enquiry form (requires secure email endpoint)

## Run locally
Open `index.html` in a browser, or serve this directory with any static HTTP server.

## GitHub Pages deployment
1. Create a public repository, e.g. `arnabchaudhuri-portfolio`.
2. Upload all files and folders in this directory to the repository root.
3. In repository Settings → Pages, select **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Save. GitHub Pages will publish the site at the URL shown in Settings → Pages.
5. Add `arnabchaudhuri.co.in` as the custom domain in Pages settings, then configure the DNS records at your domain registrar as GitHub instructs.

## Before public launch
- Replace the portrait placeholder with an approved professional photograph in `assets/images/` and update the hero in `index.html`.
- Replace the typographic book placeholders with the original book-cover images.
- Configure the contact form to POST to a secure server-side email endpoint. Do not put email API keys in browser JavaScript. The current form intentionally displays a setup message and does not transmit visitor data.
- Review every professional title, association, credential and date before publication.

## Design notes
Palette: midnight navy `#10243B`, medical teal `#167C80`, electric cyan `#54BDE0`, soft white `#F5F7FA`, muted gold `#C5A46D`.
The site includes responsive navigation, scroll reveal transitions, hover motion and reduced-motion support.
