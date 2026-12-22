# Blaack Corporation: static website correction package

Seven existing page categories retained: Home, About Us, Our Services, How It Works, Industries, Our Vision, Contact Us. This is a correction-oriented rendition using the established content, navigation and business details, not a new sitemap.

## Audit scope and limitation
The provided live Cloudflare Workers URL could not be fetched in the audit environment. A request was blocked with HTTP 403 by the sandbox policy. Therefore, live DOM, computed CSS, real console logs and actual Cloudflare worker configuration could **not** be inspected. These files correct the implementation available from our earlier website work; they are **not** verified to match the currently deployed Worker. The original server-side Worker source code was not provided.

## Corrections made
- Brand colours: #101B2B, #0B1726, #FFFFFF, #D9DEE5, #202B38. Deep navy navigation and homepage hero. Alternating dark and light sections, responsive CSS and contrast-aware colours.
- All images bundled locally as assets/*.webp. Nine image files. CSS `url(ship.webp)` is relative to assets/styles.css; internal page `url(assets/*.webp)` is relative to HTML. No image-hotlink dependency.
- Fixed static link relationships for seven pages; Javascript in assets/site.js; mobile menu; responsive grids.
- Exact approved two-paragraph vision preserved; contact email info@blaackcorporation.com and telephone +27 69 326 2589 preserved.
- No invented partnerships, shipping assets, achievements or testimonials.

## Deploying to Cloudflare
**This is a static HTML/CSS/JS project and needs no paid services.** Deploy the *contents* of this directory as the static root of Cloudflare Pages or Cloudflare Workers Static Assets, making sure `index.html` and `assets/` are at the published root. For Workers Static Assets, configure an assets directory and appropriate asset handling in your existing Worker configuration; do not replace routing, secrets, DNS or domain settings blindly. Create a preview deployment first and compare against the live site. Never deploy just the ZIP itself as the runtime asset.

## Contact form
The interface is present but submission stays disabled until a secure, validated server-side endpoint with tested Google Sheets persistence is configured. Do not embed Google credentials in browser JS. The clickable email and telephone work independently.

## Quality checks
Use a local static server (`python3 -m http.server 8000`), check all seven page navigations and desktop/mobile widths, and verify images load. Check browser console and Network tab on preview Cloudflare deployment. Verify every page returns HTTP 200 and CSS/JS/WebP assets return correct content types.

## Sources
Visual in this file was generated with Microsoft Copilot. All photography is illustrative and does not imply company-owned ships, vehicles, warehouses or facilities.
