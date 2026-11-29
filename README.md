# RIVS Business Solutions — Website

Static marketing site for RIVS Business Solutions (Reliable Integrated Value Systems), a managed IT services provider.

## Structure

- `index.html` — Homepage
- `services.html` — Services overview (links to each dedicated service page below)
- `about.html` — About the company
- `contact.html` — Contact / quote request form
- `poc-package.html` — Proof of Concept Package service page
- `login.html` / `dashboard.html` — Client sign-in area
- `css/styles.css` — Site-wide styles
- `js/script.js` — Scroll reveal animations, nav toggle, etc.
- `js/auth.js` — Login/dashboard auth handling
- `assets/` — Logo, brand lockup, hero/footer background video
- `assets/services/` — Service ad creatives (see below)

### Dedicated service pages

Each core service has its own page with a hero image generated via Higgsfield Ads Studio, a feature list, and a quote CTA. These are linked from the service cards on both `index.html` and `services.html`, and from the footer "Services" column on every page.

| Page | Image |
| --- | --- |
| `managed-it-support.html` | `assets/services/managed-it-support.jpg` |
| `cloud-solutions.html` | `assets/services/cloud-solutions.jpg` |
| `cybersecurity.html` | `assets/services/cybersecurity.jpg` |
| `network-infrastructure.html` | `assets/services/network-infrastructure.jpg` |
| `backup-disaster-recovery.html` | `assets/services/backup-disaster-recovery.jpg` |
| `it-consulting-strategy.html` | `assets/services/it-consulting-strategy.jpg` |

Quote links append `?service=<Service+Name>` to `contact.html` so the contact form can pre-fill the requested service.

## Adding a new service page

1. Copy an existing service page (e.g. `managed-it-support.html`) as a starting template.
2. Update the `<title>`, meta description/OG tags, hero copy, feature list, and image path.
3. Drop the matching image into `assets/services/`.
4. Link the new page from the relevant service card in `index.html` and `services.html`, and from the "Services" column in the footer of every page.

## Local preview

This is a static site with no build step — open any `.html` file directly, or serve the folder with any static file server.
