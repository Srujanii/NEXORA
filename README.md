# NEXORA — UI/UX Reverse Engineering

A static, interactive electronics storefront recreation. Final source: `index.html` (unchanged from NEXORA-icons.html).

## Run locally
Open index.html or use VS Code Live Server. Internet access is needed for external photographs. No npm dependencies.

## Deploy on GitHub Pages
1. Create a public repository named `nexora`.
2. Upload the contents of this folder to the root of the main branch.
3. Settings > Pages > Deploy from a branch > main > / (root) > Save.
4. Copy the published URL from Pages and test it.

Repository: https://github.com/USERNAME/nexora (replace USERNAME)
Live: https://USERNAME.github.io/nexora/ (not yet deployed)

## Features
Six-category CSS 3D hero, 47 sample products, brand/category/price/rating filters, 12-item pagination, wishlist, cart, coupons, SVG PC builder and demo login.

## Demo login
Email: arjun@example.com; password: User@123. Public demo credentials only.

## Routes
`#catalogue`, `#catalogue?new=1`, `#catalogue?brand=Apple`, `#pc-builder`, `#deals`, `#wishlist`, `#cart`, `#signin`, `#register`, `#forgot`.

## Limitations and verification
All five inline scripts passed Node syntax checks. Browser navigation was blocked in the test environment; manual runtime and visual testing remain pending. Product photos and data are illustrative. No real authentication, account creation, payment, stock service or newsletter backend. PC preview is SVG, not a real 3D model. Product detail pages and independent account dashboards are not implemented.

## Documentation
See `docs/NEXORA-project-report.pdf` for architecture, code explanations, testing and deployment.
