# Zensical Migration TODO

Flagged during the MkDocs → Zensical migration. Not fabricated or fixed —
left for the author's own content decision. This file is excluded from the
built site via `exclude_docs:` in `mkdocs.yml`.

## Missing social-preview image: `img/cover-preview.png`

Four pages carry `image:`/`og:image:`/`twitter:image:` frontmatter pointing
at `img/cover-preview.png` (fixed from a leading-`/` bug during migration),
but that file does not exist anywhere in the repo:

- `docs/sims/tla-vis/index.md`
- `docs/sims/graph-ila/index.md`
- `docs/sims/sample-arch/index.md`
- `docs/sims/templates/index-social-override.md`

Once a real `img/cover-preview.png` is added, these pages' social preview
cards will start working with no further template changes needed.

## Pre-existing dead links in `concepts/adaptive-assessments.md`

A "Further Reading" list at the end of the page links to three pages that
were never written (pre-existing, unrelated to this migration —
`mkdocs build --strict` already flagged these before any migration changes):

- `adaptive-items-tutorial.md`
- `branching-examples.md`
- `design-principles.md`

This is the one remaining item keeping `mkdocs build --strict` from passing
fully clean. Not fabricated — either write these three pages or remove the
links, as a content decision for the author.

## No cover image for `docs/index.md`

The site has no `image:` frontmatter on `docs/index.md` at all, and no
`cover.png`/`cover.jpg` file anywhere in `docs/img/`. `docs/img/banner.png`
exists and is used inline in the page body, but not as a social-preview
cover image. `bk-check-social-cover` requires the cover image's basename to
be exactly `cover.png` — adding one is a content decision for the author,
not something this migration should fabricate.
