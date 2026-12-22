# Blaack Corporation website prototype

Seven responsive HTML pages, navigation, SEO page descriptions and six original editorial visuals. To preview, open `index.html` or start any local static server.

## Important: before launch
- This package was produced **without** access to the existing website backup or live GitHub/Cloudflare configuration. It has **not** changed the live website. Compare and merge carefully using a preview branch first, protecting existing DNS and build settings.
- The vision statement on `vision.html` is a **draft**, not the previously approved text. Replace it with approved copy.
- Add real, verified business email and telephone details to `contact.html`.
- The contact form is **not yet operational**. It is disabled by default. To enable, create a secure, properly validated server-side HTTPS endpoint that stores enquiries in Google Sheets, protects credentials, is spam-resistant, returns JSON `{ "success": true }` after successful storage, and supports appropriate CORS or same-origin delivery. Then set `enquiryEndpoint` in `assets/config.js` and TEST successful, failed and invalid submissions with real Sheets verification.
- Review privacy and data handling, legal claims, domain-specific SEO, responsiveness and accessibility before publishing.
- Transport photographs are illustrative and do not represent company-owned equipment or facilities.

## Image sources
Visual in this file was generated with Microsoft Copilot. All six photographs were generated for this website. Fonts load from Google Fonts when online.
