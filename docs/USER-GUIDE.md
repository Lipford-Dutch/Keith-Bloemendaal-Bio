# Your website guide

Keith, this is for you. Will put this bio site together as a surprise from what you already share publicly: your GitHub profile and repos, contractorkeith.com, and the Generals of Chaos (Lipford-Dutch) apps you've been shipping. It's a starting point, so change anything you like.

- Project on GitHub: https://github.com/Lipford-Dutch/Keith-Bloemendaal-Bio
- Public website: https://lipford-dutch.github.io/Keith-Bloemendaal-Bio/

## What's real and what's a placeholder

Real (from your public profiles and repos):

- 37 years in the trades: electrician, plumber, GC, home builder, commercial estimator
- techat, datum, Cairn and OnQ (you authored them in the org, November 2026), plus the planned rapport and penciled
- Ködade, OpenContractorOS, SlowBooks Pro 2026 (Mac releases), Pioneer Trail, and your agent tooling repos
- Links: GitHub, X, contractorkeith.com, kodade.com, and "Central Florida"

Placeholders, shown with a dashed **add yours** tag on the page:

- Employers and dates for your construction career
- Start date for Ködade
- Trade licenses, certifications and education
- The resume files in `assets/` are a **demo CV template**. Replace them with your own resume.

Nothing was invented: no employers, dates, degrees or licenses were made up. No email, phone number or street address is published.

## How publishing works

The workflow in `.github/workflows/pages.yml` runs every time something is saved on `main`. In the **Actions** tab it's called **Deploy Keith Bloemendaal bio to GitHub Pages**. When it finishes with a green check the public page updates, usually within a minute or two. You can also start it from **Actions → Deploy Keith Bloemendaal bio to GitHub Pages → Run workflow**.

## Common edits

All the page text is in `index.html`.

1. **Fill in placeholders.** Search `index.html` for `placeholder-tag` and `is-placeholder`. Replace the text, then delete the tag (and the `is-placeholder` class) once it's real.
2. **Replace the resume.** Put your files in `assets/` with the same names, `Keith-Bloemendaal-Resume.pdf` and `Keith-Bloemendaal-Resume.docx`. Update the file sizes in the download button text, and change "Download demo resume" to "Download resume".
3. **Remove the demo note.** Delete the `<p class="demo-note">…</p>` paragraph near the top once the page is yours.
4. **Add an email (optional).** Only if you want it public: add a `mailto:` link in the Contact list.
5. **Projects.** Each project card is an `<article class="cert-group project">` block. Copy one to add a project, or delete one to drop it.

## Choosing a style

`main` is the live look. Two other looks are on branches, not merged and with no pull requests:

- `style/cv-lite-clean`: centered white card, blue accents, Inter + Plus Jakarta Sans
- `style/cv-lite-editorial`: dark sticky sidebar, coral accents, DM Sans + Sora

To make one live, open a pull request from that branch into `main` and merge it, or just tell Will which one you like. Preview locally with `git checkout <branch>` and `python3 -m http.server 8080`.

## Where it lives

The repository is hosted on the Lipford-Dutch (Generals of Chaos) organization, where you already have access. If you'd rather own it on your own account later, an org admin can transfer it to `ContractorKeith`. The Pages address will change to `https://contractorkeith.github.io/Keith-Bloemendaal-Bio/` after that.
