# AI Engineer World's Fair 2026 — Side Event Navigator

An interactive map and timeline for AI Engineer World's Fair side events in San Francisco, June 27 to July 2, 2026. Filter by category, scrub a time-of-day clock to see what's live, click any event for details, and export any event to your calendar.

**Live:** https://yoheinakajima.github.io/aie-side-events/

## What it does

- **Map + list, synced.** A muted dark map (toggle to light) with category-colored pins. Click a pin to highlight the event in the list, or click the list to fly the map to it.
- **Day scrubber.** Jump to any day, Jun 27 through Jul 2, with live event counts.
- **Time-of-day clock.** Turn on the timeline and scrub, or hit play, to watch pins light up and the list filter to events live at that moment.
- **Category filters.** Social, Technical, Workshop, Dinner, General. Toggle any combination.
- **Search** across names, hosts, venues, and descriptions.
- **Per-event actions.** Add to calendar (.ics), open the event page, open in Maps, and walking directions from Moscone West.
- **Moscone West** is the anchor pin, with a ~10-minute walk ring so you can see what's nearby.

## Run locally

Open `index.html` in a browser. No build step, no backend, no keys.

## Deploy (GitHub Pages)

1. Commit `index.html` to the repo root on `main`.
2. Settings > Pages > Source: **Deploy from a branch** > `main` > `/ (root)`.
3. Wait about a minute, then open the live URL above.

The `.nojekyll` file tells Pages to serve the static file as-is without Jekyll processing.

## Stack

Single self-contained HTML file. Leaflet with OpenStreetMap tiles, Google Fonts. The dark map look is a CSS filter on the tile layer, so it can't break tile loading.

## Data notes

- Pins with an exact street address are placed precisely. Events listed only as a general area ("San Francisco", "SoMa") are clustered near Moscone and flagged with a `~` in the list and an "approx. location" note in the detail drawer.
- Times are parsed for the timeline filter. Events with only a start time get a 2-hour default window; untimed entries ("Evening", the all-days Moscone entry) are treated as always-on.
