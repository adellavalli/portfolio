# A.avalli — Official Portfolio

The official portfolio of **A.avalli — Independent Software & AI Product Builder**.

A static, dependency-free website built with semantic HTML5, modern CSS, and a small amount of vanilla JavaScript. No build step, no frameworks, no external fonts, icons, scripts, or trackers.

- **Live site:** https://adellavalli.github.io/portfolio/
- **Support page:** https://adellavalli.github.io/portfolio/support/
- **GitHub:** https://github.com/adellavalli

## Contents

| Path | Purpose |
| --- | --- |
| `index.html` | Homepage: Hero, Selected Work (RepoReady v1.0.0), What I Build, About, Working Principles, Contact, Support My Work |
| `support/index.html` | Crypto support page — self-contained, with five native-coin wallet cards, inline QR codes, and per-address copy buttons |
| `assets/css/styles.css` | All homepage styles (deep midnight navy, electric blue + cyan accents, responsive layout) |
| `assets/js/main.js` | Mobile navigation, header scroll state, and scroll-reveal animations (respects `prefers-reduced-motion`) |
| `assets/favicon.svg`, `assets/favicon.ico`, `assets/favicon-32.png`, `assets/apple-touch-icon.png` | Site icons (original A.avalli mark) |
| `assets/images/og-image.png` | Open Graph / Twitter card image (1200 × 630) |
| `robots.txt` | Crawler rules and sitemap location |
| `sitemap.xml` | Sitemap for the homepage and support page |

## Local preview

Any static file server works. From the repository root:

```bash
npx serve .
# or
python -m http.server 4173
```

Then open `http://localhost:4173/` for the homepage and `http://localhost:4173/support/` for the support page.

## Deployment

Hosted on **GitHub Pages** directly from the `main` branch, repository root (`/`).

All internal links and asset paths are relative (`assets/…`, `support/`, `../`), so the site works from the `/portfolio/` project path as well as from a domain root. The `.nojekyll` file disables Jekyll processing; no build pipeline is required.

## Homepage sections

1. **Hero** — name, title, positioning statement, primary CTAs (`Explore My Work`, `GitHub Profile`), and a custom SVG "signal core" centrepiece.
2. **Selected Work** — RepoReady v1.0.0, a local-first project auditing CLI (TypeScript, Node.js, CLI, Security), with links to the repository and source.
3. **What I Build** — AI-Powered Applications, Software Products, Developer Tools.
4. **About** — positioning, focus areas, and a quick-facts panel.
5. **Working Principles** — practical problem solving, clean engineering, security and quality, thoughtful user experience, continuous improvement.
6. **Contact** — GitHub profile CTA.
7. **Support My Work** — links to the dedicated support page (no wallet addresses are shown on the homepage).

## Support page

`support/index.html` is the standalone crypto support page, copied from its canonical source with a single navigation addition — a **Back to portfolio** link (`../`). It is fully self-contained: inline CSS, inline JS, inline QR SVGs, a strict Content Security Policy (`default-src 'none'`), and no network requests.

It lists five native-coin wallets (Bitcoin, Ethereum Mainnet, BNB Smart Chain, TRON, Solana) with network labels, per-address copy buttons, and safety guidance. Native coins only — Ethereum and BNB share one address, and each address belongs to one specific coin and network.

## Accessibility

- WCAG 2.2 AA target: semantic landmarks, a single `h1` per page, logical heading order, visible focus styles, skip links, keyboard-operable navigation and copy buttons, and reduced-motion support.
- Colour contrast is tuned for the dark theme.

## Performance

- Zero external requests on both pages: system font stacks only, inline SVG icons, no analytics or tracking.
- One small stylesheet and one small deferred script on the homepage; the support page ships everything inline.

## License

No license is granted at this time. All content and code are © A.avalli. All rights reserved.

## Contact

- GitHub: https://github.com/adellavalli
- Support: https://adellavalli.github.io/portfolio/support/
