# KOTHASHUR

**An Original Creative Universe by RAAJEEB**  
**© 2026 Raajeeb. All rights reserved.**  
**Grow Together.**

- Official GitHub profile: https://github.com/Puroh33t
- Source repository: https://github.com/Puroh33t/lovable-raa/tree/kothashur-launch
- Live production site: https://kothashur-puroheet-6889s-projects.vercel.app

A responsive static brand/project landing page for KOTHASHUR, a Bangladeshi creative audio universe in development.

## Run locally

No build step or package manager is required.

```bash
python -m http.server 4173
```

Open http://localhost:4173.

## Deployment

The production site is hosted on Vercel. The current production deployment is uploaded from source files. Git-based automatic deployment is not yet connected to this Vercel project.

## Performance and discoverability

- Critical hero image uses explicit dimensions and high fetch priority to reduce layout shift and improve first paint.
- Font and image CDNs use connection hints.
- Search metadata includes canonical URL, Open Graph, Twitter card and WebSite structured data.
- Includes a crawler policy, XML sitemap, SVG favicon and branded 404 page.
- Responsive CSS and reduced-motion preference support.
- No client-side JavaScript framework, analytics, tracking scripts, or third-party runtime bundles.

## Current product status

This repository contains the KOTHASHUR landing page only. It does **not** yet contain the VoiceStudio application, a working voice/music generation backend, voice cloning, authentication, upload processing, or an installer. Those remain roadmap items and are not presented as live features.

## Upstream project and licensing

The planned audio-studio foundation is [VoiceStudio](https://github.com/debpalash/VoiceStudio). Its application code is licensed under AGPL-3.0; individual model weights and third-party assets may have separate terms. Before redistributing a modified application or bundling models, preserve upstream notices and verify each model/asset license independently. This landing-page repository does not claim ownership of upstream code.

## Asset note

The current hero artwork is a generated OpenArt preview image served from its CDN. Replace it with a properly licensed, unwatermarked production export before commercial promotion.

## Accessibility

Semantic page sections, descriptive hero image alternative text, keyboard-accessible anchor navigation, responsive layout and reduced-motion support are included.
