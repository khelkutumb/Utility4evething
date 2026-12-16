# Utility4evething

A lightweight, static collection of free browser-based everyday tools.

## Stack
- Static HTML, CSS and vanilla JavaScript
- Cloudflare Pages compatible
- No build step, database, account system, external fonts or runtime dependencies
- User inputs are processed in the browser

## Local preview
Open `index.html` in a browser or serve the repository root with any static file server.

## Deployment
Deploy the repository root as a Cloudflare Pages project. No build command is required; set the build output directory to `/` or use the static deployment flow supported by the provider.

## SEO
The repository includes page-specific titles and descriptions, canonical URLs, WebSite/WebApplication structured data, `robots.txt`, `sitemap.xml`, and `llms.txt`.

## Important before launch
Replace the temporary `utility4evething.pages.dev` canonical URLs with the final production domain in HTML, sitemap and robots.txt once the domain is assigned. Add a real support email to contact page and add the publisher's exact AdSense line to `ads.txt` only after the AdSense account provides it.

First implementation committed on 2026-12-16.

Deployment path filter updated for all site files.

Automatic Pages deployment path filters are disabled so every main-branch update can deploy.
