# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo contains

Two parallel implementations of the same wedding photo album, plus a shared Python pipeline:

| Path | What it is |
|---|---|
| `index.html` + `style.css` | **HTML/CSS demo** — a learning-oriented, zero-build, single-file version with 30 placeholder photos (6 per phase). Open directly in any browser. |
| `site/` | **Production React site** — Vite + React 19 + Tailwind v4 + shadcn/ui. Fetches `metadata.json` from Cloudflare R2 at runtime. |
| `pipeline/` | **Python ETL** — one-shot pipeline: ingest → embed → cluster → resize → upload. Runs locally, outputs to R2. |

## HTML/CSS demo (`index.html` + `style.css`)

No build step. Open `index.html` in a browser. Placeholder images come from picsum.photos.

`style.css` is structured as a teaching document — each section is numbered and labeled with the CSS concept it demonstrates (custom properties, sticky positioning, CSS columns for masonry, transitions, media queries, etc.).

Filtering and lightbox are handled by ~60 lines of vanilla JS at the bottom of `index.html`. Each `.photo-card` carries `data-photographer` and `data-phase` attributes; the JS toggles `.hidden` on cards and entire sections.

## React site (`site/`)

```bash
cd site
npm install
npm run dev        # Vite dev server (uses site/public/metadata.json as fallback)
npm run build      # → site/dist/
npm run test       # vitest (jsdom)
npm run lint       # eslint
```

**Path alias:** `@/` resolves to `site/src/` (configured in `vite.config.js`).

**Data flow:** `App.jsx` → `usePhotos` (single fetch, empty dep array) → props down to `Filters` + `Gallery` + `Lightbox`. No state library. Filter state lives in `useFilters` which derives `filteredByPhase` (Map keyed by phase) and `flatFilteredPhotos` (flat array for the lightbox slide index).

**RTL contract:** The document is `dir="rtl"`. All directional CSS must use logical properties (`ps-`, `pe-`, `ms-`, `me-`, `start`, `end`) not physical (`pl-`, `pr-`, `left`, `right`). The `yet-another-react-lightbox` portal is explicitly given `dir="rtl"` because it mounts outside the HTML tree.

**Config:** All canonical values live in `site/src/config.js` — `PHASE_ORDER`, `PHASE_LABELS`, `PHOTOGRAPHER_NAMES`, `METADATA_URL`. The `VITE_METADATA_URL` env var overrides the metadata endpoint for production.

**Key non-obvious rule:** Empty gallery sections must be absent from the DOM entirely (not `display:none`). Same for the face filter — it is conditionally rendered only when `people.length > 0`, never hidden via CSS.

**Masonry:** Uses `react-masonry-css`. The CSS classes (`masonry-grid`, `masonry-grid_column`) are declared in `site/src/index.css` because the package ships no CSS.

## Python pipeline (`pipeline/`)

```bash
# Run stages in order
uv run python pipeline/ingest.py        # → pipeline/output/catalog.json
uv run python pipeline/embed.py         # → pipeline/output/embeddings.npy
uv run python pipeline/cluster.py       # → pipeline/output/catalog.json (adds cluster fields)
uv run python pipeline/resize.py        # → pipeline/output/photos/ + thumbs/
uv run python pipeline/upload.py        # → Cloudflare R2

# Review helpers (run after cluster, before upload)
uv run python pipeline/generate_order_review.py   # → pipeline/output/order_review.html
uv run python pipeline/apply_custom_order.py      # apply manual cluster corrections
uv run python pipeline/finalize_review.py

# Tests
uv run pytest pipeline/tests/
uv run pytest pipeline/tests/test_cluster.py      # single test file
```

**Pipeline intermediates:** Each stage reads/writes `pipeline/output/catalog.json` (cumulative). `embeddings.npy` is produced by `embed.py` and consumed by `cluster.py`. Stages are not idempotent by design — re-run from the beginning if source photos change.

**Config:** `pipeline/config.yaml` is the single source of truth for source folder labels, event time windows (in GMT+2), and R2 non-secret config. R2 credentials come from env vars `R2_ACCESS_KEY_ID` and `R2_SECRET_ACCESS_KEY`.

**Cluster assignment logic:**
- Photos with EXIF timestamps: assigned by time window lookup against `pipeline.events.time_windows` in config.yaml.
- Film scans (no EXIF, `has_exif: false` in config): CLIP ViT-B/32 embedding computed, then KNN against per-cluster centroids derived from EXIF-labeled photos.
- Low-confidence assignments (below `confidence_threshold: 0.7`) written to `pipeline/output/low_confidence.txt` for manual review.

**Abir Sultan split:** Two source folders (`sources/abir_sultan` digital + `sources/abir_sultan_film` film) both carry the label `abir_sultan` so they appear as one photographer in the UI.

## Deployment

```bash
# React site
cd site && npm run build
wrangler pages deploy dist/

# Update metadata only (no redeploy)
AWS_ACCESS_KEY_ID=... AWS_SECRET_ACCESS_KEY=... \
  aws s3 cp pipeline/output/metadata.json \
  s3://wedding-album-noa-omri/ \
  --endpoint-url https://9404ec444cc9fa8171c37f951412fb42.r2.cloudflarestorage.com
```

## Five wedding phases (in timeline order)

`prep` → `photoshooting` → `dining` → `hupa` → `dancing`

`PHASE_ORDER` in `site/src/config.js` defines this order. Do not reorder.
