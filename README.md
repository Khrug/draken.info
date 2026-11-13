# draken.info

**Status:** current · **Last reviewed:** 2026-11-13 · **Owner:** Khrug

Source of [draken.info](https://draken.info): the numbered DRK posts of the Draken framework, a sheaf-theoretic coherence framework by Khrug Engineering. The site is static, built with `node build.js` (gray-matter + marked), and Cloudflare Pages deploys it on every push to `main`.

- Theory: [Thesis 5.0](https://draken.info/thesis/), DOI [10.5281/zenodo.23121197](https://doi.org/10.5281/zenodo.23121197) (all versions: [10.5281/zenodo.19273482](https://doi.org/10.5281/zenodo.19273482))
- Author: Kai Roininen (Khrug), ORCID [0009-0003-8049-7167](https://orcid.org/0009-0003-8049-7167)
- Content licence: CC BY-SA 4.0

## Start here

| File | What it governs |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | Repository layout, computed data, commands and the rules for agents working here |
| [`docs/POST_STANDARD.md`](docs/POST_STANDARD.md) | The format every DRK post follows (published as `/data/post-standard.md`) |
| [`docs/W-VERSIONS.md`](docs/W-VERSIONS.md) | Watertightness W: current version and history (W is never labelled Γ) |
| [`docs/KO-W-DECISIONS.md`](docs/KO-W-DECISIONS.md) | Decisions on KnowledgeObjects (KO) and W |

## Build

```bash
npm ci
npm run validate      # post checks; errors abort the build
node build.js         # full build to dist/; must exit 0 before any commit
npm run check-links   # checks the built HTML, including #anchors
```

`dist/` is build output. Never edit it by hand.

## Live data

Every build computes these files. Front-page numbers come only from them.

- [`/data/drk-index.json`](https://draken.info/data/drk-index.json): every DRK number, slug, title and date, plus `next_free`
- [`/data/corpus-map.json`](https://draken.info/data/corpus-map.json): the corpus map
- [`/data/ko.json`](https://draken.info/data/ko.json): the KO registry and its usage
- [`/data/watertightness.json`](https://draken.info/data/watertightness.json): W, its components and leaks
- [`/data/post-standard.md`](https://draken.info/data/post-standard.md), [`/llms.txt`](https://draken.info/llms.txt), [`/feed.xml`](https://draken.info/feed.xml)

## Adding a post

1. Take the next number from `next_free` in `/data/drk-index.json`. DRK-134 is reserved.
2. Write `posts/YYYY-MM-DD-slug.md` to `docs/POST_STANDARD.md`.
3. Run `npm run validate` and `node build.js`, then push to `main`.
