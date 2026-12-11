# Paradosis · Findaphage — reading deck

The reading deck for **findaphage.com**, the phage-search service being built by
**Paradosis Ltd**. It is published as a static website at **[paradosis.net](http://paradosis.net/)**
via GitHub Pages. It is written to be read on its own, without a presenter.

The deck explains why a searchable, shared catalogue of bacteriophages is needed:

- **Antimicrobial resistance:** antibiotics are failing, and resistant infections already kill more than a million people a year.
- **Nature's answer:** phages, viruses that kill only their target bacteria, which the West set aside about 80 years ago.
- **How phage therapy works:** match, attach and inject, multiply, burst and repeat.
- **Where phages are kept:** labs around the world isolate and store them.
- **The problem behind the problem:** the phages can't reach the patients who need them.
- **What we build:** findaphage.com, its phage passport, the market, the business model, the investment round and the team.
- **Appendix:** roadmap, the lab view, and sources.

## Two versions

| Who opens it            | What they get                                                    |
|-------------------------|------------------------------------------------------------------|
| Computer or tablet      | `index.html`: the original 19 slides at 1920 × 1080, scaled to fit. |
| Phone                   | `mobile.html`: a gold cover and 36 slides redesigned for a phone held upright. Crowded slides are split, some items appear one by one, the text fills the screen width, and readers swipe sideways (or tap the screen edges) to turn the pages. |

A phone held upright gets `mobile.html`; turned sideways it gets the full-size slides
(`index.html`), and it switches back and forth as the phone turns, staying on the matching
slide. A phone is a touch screen whose short side is 540 px or less. To keep the full-size
slides on a phone even when upright, open `index.html?full` (`mobile.html` links to it on
its last slide).

Both pages have `<meta name="robots" content="noindex">`, which keeps them out of search
results. Anyone with the link can still open them.

## Repository layout

| File                              | Purpose |
|-----------------------------------|---------|
| `index.html`                      | The full deck, exported as one self-contained HTML file. |
| `mobile.html`                     | Phone (portrait) version, hand-built. Each slide's content is a 400 px column zoomed to the screen width (and shrunk only if it would not fit the height); the footer sits at the bottom of the screen. |
| `assets/world-map.svg`            | Map used by `mobile.html` (taken from `index.html`). |
| `assets/phage-animation-still.png`| Still frame of the "how a phage kills a bacterium" animation, shown when the phone asks for reduced motion. The animation itself is inlined in `mobile.html`. |
| `assets/qr-*.svg`                 | The QR codes for paradosis.net and for emailing the founder. |
| `CNAME`                           | The custom domain (`paradosis.net`) for GitHub Pages. |

## Viewing locally

Open `index.html` or `mobile.html` in a browser. To try the phone version in a desktop
browser, open `mobile.html` directly, or use the browser's device toolbar.

## Updating the deck

1. Export the new version of the deck as a single HTML file and save it as `index.html`.
2. **Re-add the two lines under `<meta charset="utf-8">`.** A fresh export drops them.
   Copy them from the previous `index.html` in git (`git show HEAD:index.html | head -6`):
   - `<meta name="robots" content="noindex">`
   - the short `<script>` that sends phones held upright to `mobile.html`
3. **Remove the speaker notes.** The export hides them in `data-speaker-notes="…"` attributes,
   which anyone can read in the page source. Delete those attributes from `index.html`.
4. **Update `mobile.html` to match.** The phone version is written by hand, so text changes in
   the deck have to be made there too. Each phone slide has a `data-d="N"` attribute that marks
   where desktop slide N starts.
5. Commit and push to `main`. GitHub Pages redeploys automatically within a minute or two.

## Deployment

GitHub Pages serves the root of the `main` branch. The custom domain is set in `CNAME`.
Don't delete or rename that file, or the site will stop answering on `paradosis.net`.
