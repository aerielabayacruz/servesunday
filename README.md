# Serve Sunday 2027 — Volunteer Page (static)

A single-file static page for **Serve Sunday 2027 — Favor Church Manila** (Serve Day: **Sunday, February 28, 2027**).

- **Design:** based on the Serve Sunday volunteer portal prototype (`serve_sunday_volunteer_prototype-5.html`, brand system: cobalt blue / orange-red / black / warm cream).
- **Data:** from the Serve Sunday masterfile Google Sheet (locations, activities, clusters, stats) — extracted read-only as of **Nov 24, 2026**. Re-extract and update the `sunday` array in `index.html` when the sheet changes.
- **Content policy:** public information only. No internal planning data (volunteer slot targets, captain rosters, budget) and no personal contact details. Sign-up actions link out to the registration site (servesunday.favor.church) instead of submitting anything here.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The complete page (HTML + CSS + JS inline, no build step). |

## Run it

No build required — it's one HTML file:

```bash
# any static server works
python3 -m http.server 8000
# → http://localhost:8000
```

Or open `index.html` directly in a browser.

## Updating the data

All page data lives in one `sunday` array near the bottom of `index.html` (33 activity entries across the six clusters: East, West, South, North, Central Schools, Central Communities). Edit that array — the page renders from it.

## Placeholders to replace before launch

1. **Hero artwork** — the full-screen hero is a typographic placeholder; swap in the approved Serve Sunday 2027 campaign art (marked with a TODO comment in `index.html`).
2. **Recap video** — the black "LOOK BACK" panel holds a slot for last year's recap video.
3. **Partner photos & stories** — cards and the story collage use stock photos labeled "ILLUSTRATIVE STOCK PHOTO"; replace with approved photos and stories.
