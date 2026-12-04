# Matter of Biz Web Release

Public website and static product showcases for [Matter of Biz](https://matterof.biz/), operated by **Business Research & Applications Limited**.

The repository contains the main local-first productivity ecosystem landing page plus standalone microsites for EdgeDraft, spheRate, Folio, and CrochetPulse.

## Ecosystem

| Product | Description | Preview |
| --- | --- | --- |
| [spheRate](spherate/landing.html) | A local-first 360° feedback and Personal NPS vault across professional, educational, personal, and civic spheres. | [`spherate/`](spherate/) |
| [EdgeDraft](edgedraft/landing.html) | A private, on-device AI meeting assistant for recording, transcription, summaries, and notes. | [`edgedraft/`](edgedraft/) |
| [Folio](folio/index.html) | A browser-based, private CV and cover-letter studio with local parsing and AI-assisted tailoring. | [`folio/`](folio/) |
| [CrochetPulse](crochetpulse/index.html) | A hands-free crochet pattern companion with voice commands, counters, stitch diagrams, and yarn management. | [`crochetpulse/`](crochetpulse/) |

## Homepage workflow

The main [`index.html`](index.html) page presents a continuous privacy-first workflow:

1. **Reflect and align** with spheRate.
2. **Draft and execute** meetings and ideas with EdgeDraft.
3. **Tailor and present** career documents with Folio.
4. **Review and elevate** progress across the ecosystem.

## Repository structure

```text
.
├── index.html                 # Main Matter of Biz ecosystem homepage
├── styles.css                 # Homepage and shared layout styles
├── CNAME                      # Custom domain: matterof.biz
├── robots.txt                 # Search-engine crawling rules
├── sitemap.xml                # Published-site URL map
├── assets/                    # Shared images, icons, and media
├── edgedraft/
│   ├── landing.html           # EdgeDraft product page
│   ├── privacy-policy.html    # EdgeDraft privacy policy
│   └── user-guide.html        # EdgeDraft usage guide
├── crochetpulse/
│   ├── index.html             # Built CrochetPulse application
│   └── assets/                # Bundled JavaScript and CSS
├── folio/
│   ├── index.html             # Built Folio application
│   ├── asset-manifest.json    # Built asset manifest
│   ├── sw.js                  # Service worker
│   └── assets/                # Bundled application assets
├── spherate/
│   ├── landing.html           # spheRate product and feature page
│   ├── privacy.html           # spheRate privacy policy
│   ├── styles.css             # spheRate landing-page styles
│   └── rater/                 # Feedback/rating experience
└── README.md                  # Repository overview
```

## Local preview

This is a static website; no build step is required for the root site or the microsites.

```bash
cd web-release
python3 -m http.server 8000
```

Open the following locally:

- `http://localhost:8000/` — Ecosystem homepage
- `http://localhost:8000/spherate/landing.html` — spheRate
- `http://localhost:8000/edgedraft/landing.html` — EdgeDraft
- `http://localhost:8000/folio/` — Folio
- `http://localhost:8000/crochetpulse/` — CrochetPulse

## Deployment

The repository uses GitHub Pages with the custom domain configured in [`CNAME`](CNAME):

```text
matterof.biz
```

Several directories contain prebuilt static applications. Their JavaScript and stylesheet references are relative to the corresponding microsite, so deploy the repository contents without stripping or renaming these directories.

## Technology

- HTML
- CSS
- Vanilla JavaScript
- Prebuilt JavaScript and WebAssembly applications
- GitHub Pages

The repository is primarily static and does not include a package manifest or a top-level application build configuration.

## Privacy

The ecosystem emphasizes local-first or on-device processing. Privacy and data-handling details vary by product and are documented in the relevant microsite:

- EdgeDraft: [`edgedraft/privacy-policy.html`](edgedraft/privacy-policy.html)
- spheRate: [`spherate/privacy.html`](spherate/privacy.html)

## License

No repository-wide license is currently declared. Third-party product or application terms may be presented within each microsite.
