# Utility4evething

A lightweight, static collection of free browser-based everyday tools.

## Stack
- Static HTML, CSS and vanilla JavaScript
- Cloudflare Pages compatible
- No build step, database, account system or runtime dependencies
- Tool inputs are processed in the browser
- DM Sans and Manrope are loaded from Google Fonts; see the Privacy Policy for the third-party resource disclosure

## Local preview
Open `index.html` in a browser or serve the repository root with any static file server.

## Deployment
Deploy the repository root as a Cloudflare Pages project. No build command is required; set the build output directory to `/` or use the static deployment flow supported by the provider.

## SEO
The repository includes page-specific titles and descriptions, canonical URLs, Open Graph metadata, WebApplication structured data on tool pages, `robots.txt`, `sitemap.xml` and `llms.txt`.

## Launch notes
- The current canonical host is `https://utility4evething.pages.dev/`.
- Add a custom domain only after choosing and connecting one in Cloudflare Pages, then update canonical URLs, sitemap and robots.txt together.
- Add the exact publisher record to `ads.txt` only after an AdSense account provides the publisher ID and seller details.
- The Contact page currently uses the repository's public GitHub issue tracker; configure a private support inbox if private customer support is needed.

Automatic Pages deployments watch all repository paths so tool, asset and SEO updates can publish from the main branch.

First implementation committed on 2026-12-16.
