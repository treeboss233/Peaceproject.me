# Peace Project

**peaceproject.me** — the public site of the Peace Project, a research pilot
in development, based in Oregon, USA.

> What societies forbid openly, they study endlessly. What they permit but
> punish quietly, they study almost never.

## The idea

The Peace Project measures the human costs that arise in the space between
formal permission and social punishment — what we call the
**Permitted-but-Shamed Gap** — and tests whether closing that gap makes
people, and societies, measurably more peaceful.

Two working concepts anchor the framework:

- **The Permitted-but-Shamed Gap** — the distance between what is formally
  allowed and what is socially survivable. Law and doctrine often say one
  thing; families, communities, and reputation economies say another.
- **The Privacy Tax** — the price people pay to live inside that gap: money
  spent securing privacy, economic dependence, fear of exposure, family
  surveillance, and concealment stress — and the unequal share of that bill
  paid by women and vulnerable households.

The planned research is staged so each study earns the right to the next:
first, build and validate measurement instruments (a Privacy Tax Scale and a
Gap Index), piloted with Middle Eastern and North African communities in the
United States; then measure effects at the individual level over time; then
compare how different enforcement channels convert the same gap into
different harms across societies.

## Status

This is an early-stage research pilot in development — not yet an
incorporated organization, and not currently accepting donations. All
research described is pending independent ethics approval. **Hypotheses are
not findings:** nothing on the site should be read as a result. A short
introduction video is in production and will be added to the site, with
captions, when it is finished.

Our commitments, in brief: falsifiability first (null and contradictory
results get published), independent ethics review for all human-subjects
research, no causal leaps, conditions rather than cultures as the subject of
study, unequal burdens reported as a primary outcome, and open methods.

## Following along

This repository is the public home of the project for now; updates to the
site land here first. Direct contact details will be posted on
[peaceproject.me](https://peaceproject.me/) with the pilot launch.
Researchers working on stigma, minority stress, gender-based violence,
sexual health, or conflict, and community partners, are especially welcome.

## This site

Static pages — no build step, no trackers, no cookies, no web fonts,
no external requests. For a project whose subject is privacy, that seemed
worth keeping true.

```
index.html            the main page (CSS inline)
quadrant-map.html     quadrant hypothesis map (not findings)
404.html              not-found page
CNAME                 peaceproject.me (GitHub Pages custom domain)
robots.txt            search-engine basics
sitemap.xml           search-engine basics
assets/favicon.svg    favicon
assets/og-image.svg   social-sharing card
assets/video-poster.svg  title card for the introduction video (in production)
```

Preview locally: `python3 -m http.server 8765` in this folder, then open
<http://127.0.0.1:8765/>.
