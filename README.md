# verbhop.com

The website for Verb Hop, served by GitHub Pages from `main` at the root.

- `index.html`: home page, plain HTML since 2026-12-16 (was a 4.3 MB Claude Design bundle). Its pictures, sounds and fonts are in `assets/home/` (fonts subset to Latin; `symbols.woff2` holds only the icons used, written as code points such as `&#xe050;`). A small script at the end runs the Try a round demo and the speaker buttons; the page reads without it.
- `schools.html`: For schools (both apps, privacy for schools, classroom codes by email), plain HTML.
- `privacy.html`: the privacy policy, linked from Google Play
- `terms.html`: the terms of use
- `site.css`, `assets/`, icons: shared by the pages
- `CNAME`: the custom domain

Plain HTML that reads without JavaScript, so Google Play's reviewers and search engines can read the policy.

## Verb Monsters' pages (2026-11-26)

- `monsters-privacy.html` and `monsters-terms.html`: Verb Monsters' own privacy policy and terms (Play's privacy URL is `https://verbhop.com/monsters-privacy.html`). Plain HTML, no JavaScript, in the look of the other pages.
- They are built, never edited by hand, from `verb_hop/assets/legal/monsters/privacy.txt` and `terms.txt` in the app repo with `python tools/build_site_legal.py SRC.txt OUT.html --app "Verb Monsters"`. Rebuild both whenever the text changes.
- `monsters.html` and `assets/monsters/`: Verb Monsters' page (hand-written plain HTML, Verb Monsters' colours inside the site's frame; spec `docs/superpowers/specs/2026-11-26-verbhop-site-monsters-design.md` in the app repo). The home page's "Also: Verb Monsters" band and its menu and footer links were inserted into the bundle's `__bundler/template` (JSON, `</` written as `/`; round-trip it exactly before editing).
- `privacy.html` and `terms.html` are built the same way with `--app "Verb Hop"` (plain HTML since 2026-12-23). The live terms are the text effective 25 October 2026 (app repo commit b211834c); the app repo's newer `terms.txt`, with verb packs, has no date yet and is not published.
- `spanish.html` and `support.html` are plain HTML since 2026-12-23, edited by hand. In `support.html` a changed question is changed twice: in the page and in its FAQPage data block.

## For search engines and AI agents

- `llms.txt`: a plain-text summary of the three apps. Update it with the pages when a price, a verb count, a language or a store changes; the same facts are in the data blocks (`application/ld+json`) of `index.html`, `monsters.html` and `schools.html`.
- `sitemap.xml` lists every page; `robots.txt` lets every crawler in.
