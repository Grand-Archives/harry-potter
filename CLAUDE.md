# CLAUDE.md

**Always respond to the user in Brazilian Portuguese (pt-BR)**, regardless of the language of the conversation, an issue/PR or any file being discussed.

Shared GrandArchives rules (layout, i18n core, how a page works, adding a language) live in the org-level `../CLAUDE.md` and the `add-language` skill.

## What this is

Static guide to the Harry Potter wizarding world, published on GitHub Pages at `https://grand-archives.github.io/harry-potter/` (GrandArchives org), on every push to `master`.

Specific files: `site/assets/img/` holds the crest and house shields (.webp), language-independent; `site/i18n/<code>/data.js` exports `{ E, ERAS, QITEMS, QTABS, OBRAS, SRC, START }`.

Conventions in `app.js`: house ids (`grifinoria`, `sonserina`, `lufalufa`, `corvinal`), profile types (`criatura`, `magia`, `figura`, `lugar`, `mundo`), pitch item ids (`aros`, `goleiro`, ...) and source keys (`lt`, `site`, `ent`, `peca`, `af`) are fixed, language-independent keys, because they are tied to image polygons and pitch geometry. Every `data.js` must reuse the same ids. Content ids, years, relations and source links belong in `data.js`; non-text presentation constants (colors, geometry, layout) stay in `app.js`.

The images contain baked-in text (the four house shields carry the house name in Portuguese on the banner: Grifinória, Sonserina, Lufa-Lufa, Corvinal; the Hogwarts crest carries the Latin motto). They are shared by all languages, so the English page still shows the Portuguese house names on the shields; localized shields would need a per-language image set (not done yet).

The English `data.js` uses Rowling's original UK English names and terms and has the same structure as pt-BR with two documented differences: the four creature profiles whose only fact was the original-name note (`pelucio`, `tronquilho`, `seminviso`, `pomorim`) have no `f` array, and the book entries in `OBRAS` leave the "original title" field empty because the title already is the original. The Quidditch player marker letters (`QITEMS[...].k`) are K, C, B, S in English. Keep both files in sync when content changes.

## Rules

- Credits (sources, licences such as the font's SIL OFL, image provenance) are mandatory in every language, in `ui.json`.
- Branch `master`. Never add AI-attribution trailers (`Co-Authored-By`, `Claude-Session`, "Generated with ...") to commits or PRs.
