# 3D-Nav — RMZ Nexity Wayfinder Panel

Interactive 3D kiosk panel for RMZ Nexity, HITEC City, Hyderabad: navigation to 7 gates, 2 marketplaces and the towers, with QR code scan navigation.

## Features
- 3D campus model (Three.js): drag to rotate, scroll or pinch to zoom, shift-drag / right-drag to pan
- Shortest walking route, distance, walk time and turn-by-turn directions
- "Go to" / "I'm at" modes to set destination or start point
- QR code for every route; printable poster sheet for all gates and marketplaces
- QR scanning from a photo or the live camera (camera needs HTTPS, e.g. GitHub Pages)
- Deep links: `#to-gate-3`, `#to-market-1`, `#at-gate-7`

## Run
Open `index.html` in a browser — no build step.

## Host on GitHub Pages
Settings → Pages → Source: *Deploy from a branch* → `main` / root. Then open the panel, expand **Print QR posters**, set the link base to your Pages URL (e.g. `https://pavan-bot14.github.io/3D-Nav/`) and build the poster sheet.

## Edit the layout
The campus layout is a sample plan. Update the `PLACES` (gates, markets, towers) and `NODES` / `EDGES` (walkways) tables at the top of the script in `index.html`. Routes recalculate automatically. 1 unit ≈ 2 m (`M_PER_U`).
