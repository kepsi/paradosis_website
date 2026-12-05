# Paradosis · Findaphage — slide deck

The slide deck for **Paradosis / Findaphage**, published as a static website at
**[paradosis.net](http://paradosis.net/)** via GitHub Pages.

The deck explains why a searchable, shared catalogue of bacteriophages is needed:

- **Antimicrobial resistance:** antibiotics are failing, and resistant infections already kill more than a million people a year.
- **Nature's answer:** phages, viruses that kill only their target bacteria, which the West set aside about 80 years ago.
- **How phage therapy works:** match, attach and inject, multiply, burst and repeat.
- **Where phages are kept:** labs around the world isolate and store them.
- **The problem behind the problem:** the phages can't reach the patients who need them. They aren't searchable, no record travels with them, there's no credit or payment, and every patient use needs its own approval.
- …and the proposed solution, with sources (38 slides in all).

## Repository layout

| File         | Purpose                                                                 |
|--------------|-------------------------------------------------------------------------|
| `index.html` | The whole deck in one self-contained HTML file (styles, scripts and images are inlined; only Google Fonts load from outside). |
| `CNAME`      | The custom domain (`paradosis.net`) for GitHub Pages.                   |

## Viewing locally

Open `index.html` in a browser. No build step or server is needed.

## Updating the deck

1. Export the new version of the deck as a single HTML file.
2. Replace `index.html` with it (keep the file name).
3. Commit and push to `main`. GitHub Pages redeploys automatically within a minute or two.

## Deployment

GitHub Pages serves the root of the `main` branch. The custom domain is set in `CNAME`.
Don't delete or rename that file, or the site will stop answering on `paradosis.net`.
