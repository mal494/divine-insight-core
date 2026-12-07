# Card artwork

The Rider-Waite-Smith deck (Pamela Colman Smith, 1909) is public domain and is
the platform's artwork source. The images themselves are not committed here yet;
they live in Drive under `rider-waite/` in three sizes:

```text
full/    high-res JPG, ~3 MB per card - print and Shop products
720px/   ~300 KB per card - web and app faces
gif/     animated variants
```

Plus two deck backs: `Cover` and `Cover_Rare`.

## manifest.json

The art filenames do not match Core slugs: majors are `00_Fool`, minors are
`Wands01` through `Pents14`, and Pentacles is abbreviated `Pents`. `manifest.json`
maps every Core slug to its artwork basename, so a branch never hardcodes that
naming:

```json
"the-fool": "00_Fool",
"ace-of-pentacles": "Pents01",
"king-of-swords": "Swords14"
```

`cards` has 78 slugs, and the basenames in this file are unique. The images are
not stored in this repository.

`scripts/validate_tarot_datasets.py` checks `cards` only. It requires 78
kebab-case slug keys, a non-empty basename for each, and an exact slug-set
match with every dataset under `data/`. It does not read `core_schema_version`
(still `"1.5"` here), `sizes`, or `extras`, and it does not require the
basenames to be unique.

## Using it

Web faces are already shipped in `divine-insight-web` as
`public/cards/<slug>.webp`, one file per Core slug. `artUrlFor` points every
generated deck id at `/cards/<id>.webp`, so a present file covers the glyph.
The glyph (`symbol` in `scripts/deck-presentation.json`) is underneath the
image and is what shows if that URL is missing or the image fails.

The back the site paints is `public/card-back/card-back.webp`
(`/card-back/card-back.webp` in CSS). `public/cards/card-back.webp` and
`public/cards/card-back-rare.webp` are not referenced by a component or by
CSS. Manifest `extras` (`Cover`, `Cover_Rare`) are source basenames for those
backs. They are not slug keys.

A new face is still `720px/<basename>.jpg` from `cards[slug]`, converted to
WebP and named with the slug. Shop print files should come from `full/`.

## Attribution

Artist: Pamela Colman Smith (1878-1951). Designer: Arthur Edward Waite.
Publisher: Rider & Company, 1909. Public domain; source Wikimedia Commons.
Credit Smith by name wherever the art is shown or sold - she was uncredited
and underpaid in her lifetime, and it costs nothing to do right by her.
