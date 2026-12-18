# K&B Cabinets – Website

Static website for K&B Cabinets (Peachtree Corners, GA): home page with Catalog & MSRP, service-area pages, showroom page and blog.

- `index.html` – home page (menu, colors, two-tone, collections, catalog & MSRP, contact)
- `service-areas/` – county and city pages
- `showroom/peachtree-corners-ga/` – showroom page
- `blog/` – blog index and posts
- `catalog/` – redirects to `/#catalog`

Every page is a self-contained HTML file (images inlined). Deploy by publishing this folder as-is (Cloudflare Pages Direct Upload or Netlify with base `knb-website`).
