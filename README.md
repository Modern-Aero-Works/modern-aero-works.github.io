# Modern Aero Works Website

Official company and application website for Modern Aero Works.

https://modern-aero-works.github.io/

## Architecture

The website uses GitHub Pages, static HTML, shared CSS,
and locally hosted image assets. No external JavaScript
frameworks, analytics libraries, paid hosting services,
or application backends are required.

## Canonical URL Structure

| Page | Path |
| --- | --- |
| Company homepage | `/` |
| 3Data Weather | `/3data-weather/` |
| Customer support | `/3data-weather/support/` |
| Privacy policy | `/3data-weather/privacy/` |

## Repository Structure

- `index.html`: Company homepage.
- `3data-weather/`: Application, privacy, and support pages.
- `mavwx/`: Legacy URL compatibility pages.
- `assets/css/site.css`: Shared website styling.
- `assets/images/`: Locally hosted application imagery.
- `sitemap.xml`: Canonical search engine destinations.
- `robots.txt`: Crawler instructions and sitemap location.

## Legacy URL Compatibility

| Legacy path | Canonical destination |
| --- | --- |
| `/mavwx/` | `/3data-weather/` |
| `/mavwx/privacy/` | `/3data-weather/privacy/` |
| `/mavwx/support/` | `/3data-weather/support/` |

Legacy pages use immediate HTML meta refresh redirects,
canonical metadata, and clickable fallback links.

These are HTML redirects, not server-side HTTP 301 responses.
Retain these paths until application and external URL
dependencies have been reviewed.

## Maintenance

- Maintain shared styling in `assets/css/site.css`.
- Preserve responsive layouts and accessible navigation.
- Use canonical URLs for new references.
- Keep pricing and application information accurate.
- Preserve aviation advisory notices.
- Do not introduce unapproved external dependencies.

## Search Engine Discoverability

The sitemap lists canonical public webpages only.
Legacy redirects remain crawlable but are excluded from
the sitemap. Canonical, Open Graph, and Twitter metadata
are maintained within the primary HTML documents.

Search engine indexing and ranking are not guaranteed.

## Local Preview

Run `python3 -m http.server 8000` from the repository root.

Open http://localhost:8000/ in a browser.

Root-relative links require an HTTP server for representative
local navigation. Legacy redirects use absolute production
destinations and should be verified separately before deployment.

## Deployment

GitHub Pages serves the production website from the root
of the `main` branch.

Develop and verify changes on a separate branch before
authorized production integration.

Before deployment, verify internal links, metadata, redirects,
responsive rendering, pricing, and publication placeholders.

After deployment, verify public webpages, legacy URLs,
sitemap, robots.txt, and GitHub Pages deployment status.

## Customer Support

modernaeroworks@gmail.com

## Copyright

Copyright 2026 Modern Aero Works. All rights reserved.
