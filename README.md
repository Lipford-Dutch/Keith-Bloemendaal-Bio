# Keith Bloemendaal — Agentic Engineer & Construction Veteran

Professional bio and CV page for Keith Bloemendaal ([`ContractorKeith`](https://github.com/ContractorKeith)), a 37-year construction veteran in Central Florida who now builds self-hosted apps and agent tooling full time. The page is a static site with the same structure as the other GoC bio sites (for example `willyd61/Katie-Buck-Bio`).

**Status: demo / ready to customize.** Will Lipford set this up as a surprise. The content was curated only from public sources: Keith's GitHub profile and repositories, [contractorkeith.com](https://contractorkeith.com), and the public [Lipford-Dutch](https://github.com/Lipford-Dutch) repositories he builds. Anything that was not in those sources (employers, dates for the construction years and Ködade, licenses, education) is shown as a clearly marked **"add yours"** placeholder rather than invented.

**Repository:** https://github.com/Lipford-Dutch/Keith-Bloemendaal-Bio

**Live site:** https://lipford-dutch.github.io/Keith-Bloemendaal-Bio/

A plain-language walkthrough for editing the site and swapping in a real resume is in [docs/USER-GUIDE.md](docs/USER-GUIDE.md).

## Style options (branches)

`main` is the live site. Two alternate looks live on their own branches. They are **not merged** and have **no pull requests**; pick one (or neither) later.

| Branch | Look |
| --- | --- |
| `main` | Deep teal hero, cream sections, EB Garamond headings (same base style as the other bio sites) |
| [`style/cv-lite-clean`](https://github.com/Lipford-Dutch/Keith-Bloemendaal-Bio/tree/style/cv-lite-clean) | Single-column centered white card on a light gray canvas, circular avatar, icon links, blue accents, pill chips (Inter + Plus Jakarta Sans) |
| [`style/cv-lite-editorial`](https://github.com/Lipford-Dutch/Keith-Bloemendaal-Bio/tree/style/cv-lite-editorial) | Two-column split with a sticky dark sidebar, coral accents, timeline and cards (DM Sans + Sora) |

To preview a branch locally: `git checkout style/cv-lite-clean && python3 -m http.server 8080`.

## What the page covers

- Summary of the move from 37 years in the trades (electrician, plumber, GC, home builder, commercial estimator) to agentic engineering
- Featured Generals of Chaos projects he authored: techat, datum, Cairn, OnQ, and the planned rapport and penciled
- Independent work: Ködade, OpenContractorOS, SlowBooks Pro 2026 (Mac maintainer), Pioneer Trail, agent tooling, conmcp and contractor-bid
- Contact through GitHub, X, contractorkeith.com and kodade.com, plus a demo resume as PDF and Word

## Repository structure

```
.
├── .github/workflows/pages.yml          # GitHub Pages deploy
├── assets/
│   ├── Keith-Bloemendaal-Resume.docx    # Demo CV template (replace with the real resume)
│   ├── Keith-Bloemendaal-Resume.pdf     # Demo CV template, PDF
│   ├── apple-touch-icon.png
│   ├── favicon-32.png
│   └── og-image.png                     # Social card (text only)
├── css/styles.css
├── docs/USER-GUIDE.md                   # Owner guide for Keith
├── favicon.svg
├── index.html
├── robots.txt
├── sitemap.xml
├── LICENSE
└── README.md
```

No framework and no build step. The Pages workflow copies the site files into an artifact and deploys it.

## Local preview

```bash
python3 -m http.server 8080
```

Open http://127.0.0.1:8080/

## Deploy

GitHub Pages publishes from `.github/workflows/pages.yml` (source: GitHub Actions). It runs on every push to `main` and from **Actions → Deploy Keith Bloemendaal bio to GitHub Pages → Run workflow**. Permissions are limited to `contents: read`, `pages: write` and `id-token: write`.

## Privacy

This repository is public. It publishes only what Keith already publishes himself: his GitHub profile, X handle, contractorkeith.com, kodade.com and the region "Central Florida". There is no email address, phone number or street address on the page, in the resume files or in this README. Add an email only if Keith wants one public.

## Accessibility and SEO

Same baseline as the other bio sites: semantic landmarks, one `h1`, skip link, visible focus, WCAG AA contrast, reduced-motion support, canonical URL, Open Graph and Twitter cards, JSON-LD `Person` with `sameAs` links, `robots.txt` and `sitemap.xml`.

## Credits and license

- Biographical content: Keith Bloemendaal (curated from his public profiles)
- Site code originally published by [willyd61](https://github.com/willyd61) for Generals of Chaos
- Hosting: GitHub Pages

Site code (HTML, CSS, images and workflow) is under the [MIT License](LICENSE), copyright (c) 2026 willyd61. The biographical content and resume files are © Keith Bloemendaal, all rights reserved, and are not covered by the MIT License.
