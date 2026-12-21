# Divine Insight Core

The canonical 78-card tarot dataset and schema notes shared by every Divine Insight branch.

Core is the trunk of the platform. Web, Mobile and Studio all consume a versioned
release of this repo rather than keeping their own copy of the card data. This
repo is public so those branches can fetch a release at build time without a token.
Core ships the datasets, schema conventions, planning docs, and
`scripts/validate_tarot_datasets.py`. GitHub Actions runs that script on every
pull request and on every push to `main`.

## What's here

```text
data/
  tarot_data_v1.6.1.json # current dataset (deck 4.6.1, schema 1.6.1)
  tarot_data_v1.6.json   # previous dataset, kept as a backward-compatibility fixture
  tarot_data_v1.5.json   # older dataset, kept as a backward-compatibility fixture
  tarot_data_v1.4.json   # older dataset, kept as a backward-compatibility fixture
explorer/                # static dataset browser (index.html + app.js + styles.css)
art/
  manifest.json          # slug -> artwork basename map for all 78 cards
scripts/
  validate_tarot_datasets.py  # schema, 78-card, and manifest checks for every release
academy/
  CURRICULUM.md          # Academy lesson plan
shop/
  CATALOG.md             # Shop product plan
CHANGELOG.md             # dataset and schema release notes
```

Academy and Shop live here as plans until either has running code of its own.

### Serving the explorer locally

The explorer reads `../data/tarot_data_v1.6.1.json`, so serve the repo root over HTTP:

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173/explorer/`.

`explorer/app.js` fetches the hardcoded path `../data/tarot_data_v1.6.1.json`. It does not read a version file. Opening `explorer/index.html` as a local file fails that fetch, and the page asks you to serve it over http(s).

Search waits 160 ms after typing. The query is a case-insensitive substring of the card name, arcana, suit, element, astrology, `short_description`, and both orientations' keywords and descriptions. Tags, life domains, and positional text are not searched.

Filter chips are All, Major Arcana, Wands, Cups, Swords, and Pentacles. Sort is deck order (the order in the JSON) or A–Z by name. Reset clears the search, the filter, and the sort.

Each tile shows the first three upright keywords. The detail dialog shows `short_description`, astrology, and the full upright and reversed keywords and descriptions. It does not show tags, life domains, elemental weight, or positional text. Previous and next walk the current filtered list. **Draw a random card** picks from that filtered list. `prefers-reduced-motion` stops the starfield animation.

## Validating a change

```bash
python3 scripts/validate_tarot_datasets.py
```

Exit `0` prints the versions it checked. Exit `1` lists every problem. `.github/workflows/validate-datasets.yml` runs this on pull requests and on pushes to `main` with Python 3.12.

The script requires `data/tarot_data_v1.4.json`, `v1.5`, `v1.6`, and `v1.6.1`. Each file must have `deck_metadata`, `taxonomy`, and `cards`, `total_cards` of 78, and a `schema_version` equal to the version in the filename. Any other `data/tarot_data_v*.json` is checked the same way. A missing expected version is an error.

Each card needs `key`, `card_type`, `id`, `number`, `slug`, `name`, `arcana`, `suit`, `element`, `elemental_weight`, `astrology`, `tags`, `life_domains`, `meanings`, `positional_weights`, and `positional_text`. `short_description` is required and non-empty on 1.6 and 1.6.1 only. `id` must equal `key`. Slugs must be unique kebab-case and must match `art/manifest.json` `cards` exactly. Major cards are numbered 0–21 with a null suit and `card_type` `Major Arcana`. Minor cards are numbered 1–14 in Wands, Cups, Swords, or Pentacles; 1–10 are `Pip Card` and 11–14 are `Court Card`. Both orientations need at least one non-empty keyword and a non-empty description. The six positional keys must be present.

The script does not require unique `key` or `id` values, does not range-check `elemental_weight` (any number passes), and does not require `tags` or `life_domains` to be non-empty. It reads `art/manifest.json` `cards` only.

## Schema

Schema 1.6.1 is a data-only patch on 1.6: no card fields change. It swaps the Queen and
King of Wands astrology to the Golden Dawn attributions.

Schema 1.6 adds one card field, `short_description`, and fixes astrology on the court
cards and Aces. Readers that ignore unknown fields load 1.6 unchanged, and v1.5 and
v1.4 files still load against a 1.6 reader (they just lack `short_description`).

Each card carries: key, number, slug, name, `short_description`, arcana, suit, element,
`astrology`, keywords,
upright and reversed meanings, `elemental_weight`, `positional_weights`,
`positional_text`, `tags`, and `life_domains`.

## How branches consume Core

1. Core publishes a tagged release (currently `v1.6.1`) containing the dataset files.
2. Each branch pins a Core version in a `core.version` file and documents the
   dependency in its own `CORE.md`.
3. When Core ships a new version, each branch upgrades deliberately.

No branch edits card data locally. Changes land here first.

## Updating the dataset

1. Add the new `tarot_data_vX.Y.json` under `data/`.
2. Keep the previous version in place as a backward-compatibility fixture.
3. Record the change in CHANGELOG.md.
4. Tag a release so downstream branches can pin it.

## Branches of the platform

| Branch | Repo | What it is |
| --- | --- | --- |
| Core | mal494/divine-insight-core | this repo: dataset, schema, platform plans |
| Web | mal494/divine-insight-web | browser reading site with Stripe readings and tips |
| Mobile | mal494/divine-insight-mobile | Android app |
| Landing | mal494/divine-insight-landing | public marketing/landing site |
| Studio | mal494/divine-insight-studio | Unity app, data model and scoring engine |
| Academy | `academy/` here | learn to read tarot: lessons, practice, journal |
| Shop | `shop/` here | decks, merch, digital goods |

Arcana Path (mal494/tarot_game) is a sister brand, not a branch.

## License

- Code, scripts, and non-content documentation are under the MIT License
  (`LICENSE`).
- Original card text and dataset content — the files in `data/`, including
  meanings, descriptions, and similar fields — are under CC BY-NC 4.0
  (`LICENSE-CONTENT`). That license is a grant to other people. The copyright
  holder can keep using this text in the paid Web, Mobile, and Studio products.
- Rider-Waite-Smith images (Pamela Colman Smith, 1909) are public-domain source
  material. They are not stored in this repository, and neither MIT nor
  CC BY-NC is a copyright claim on them. `art/manifest.json` only maps a Core
  slug to a filename.

Copyright (c) 2026 Michael Lind.
