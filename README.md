# verbhop.com

The website for Verb Hop, served by GitHub Pages from `main` at the root.

- `index.html`: home page (to be replaced by the Claude Design export; keep its links to the two pages below)
- `privacy.html`: the privacy policy, linked from Google Play
- `terms.html`: the terms of use
- `site.css`, `assets/`, icons: shared by the pages
- `CNAME`: the custom domain

Plain HTML that reads without JavaScript, so Google Play's reviewers and search engines can read the policy.

## Verb Monsters' pages (2026-11-26)

- `monsters-privacy.html` and `monsters-terms.html`: Verb Monsters' own privacy policy and terms (Play's privacy URL is `https://verbhop.com/monsters-privacy.html`). Plain HTML, no JavaScript, in the look of the other pages.
- They are built, never edited by hand, from `verb_hop/assets/legal/monsters/privacy.txt` and `terms.txt` in the app repo with `python tools/build_site_legal.py SRC.txt OUT.html --app "Verb Monsters"`. Rebuild both whenever the text changes.
- `index.html`, `privacy.html`, `terms.html`, `spanish.html` and `support.html` are Claude Design's bundled exports (they need JavaScript).
