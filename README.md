<div align="center">

<img src="logo.webp" alt="RiverEye" height="72">

# RiverEye v1.0 — River Intelligence System

**One Platform. Three Rivers. Infinite Intelligence.**

A single-screen landing page that places three Indian rivers on a live satellite map and links each one to its 3D digital twin.

`Hydrology` · `GIS` · `Digital Twin` · `River Monitoring`

</div>

![RiverEye landing page at 1920×1080](docs/screenshots/overview-1920.png)

---

## Contents

- [Rivers covered](#rivers-covered)
- [Features](#features)
- [Screenshots](#screenshots)
- [Running locally](#running-locally)
- [Project structure](#project-structure)
- [How it works](#how-it-works)
- [Editing river data](#editing-river-data)
- [Single-screen layout rules](#single-screen-layout-rules)
- [Browser support and accessibility](#browser-support-and-accessibility)
- [Credits](#credits)

---

## Rivers covered

| | River | Location | River length | Catchment area | River course | Digital twin |
|---|---|---|---|---|---|---|
| <img src="images/mula.webp" width="96" alt="Mula–Mutha"> | **Mula–Mutha** | Pune, Maharashtra<br><sub>18.57° N, 73.83° E · Sangamwadi confluence</sub> | **16.796 km** | 2,039 km² | Mula and Mutha to the Bhima | [Open twin](https://mula-mutha-3d-production.up.railway.app/) |
| <img src="images/mandovi.webp" width="96" alt="Mandovi"> | **Mandovi** | Goa · Mahadayi<br><sub>15.49° N, 73.81° E · Mouth at Panaji</sub> | **12.715 km** | 2,032 km² | Bhimgad to the Arabian Sea | [Open twin](https://mandavi-river-3-d.vercel.app/) |
| <img src="images/mithi.webp" width="96" alt="Mithi"> | **Mithi** | Mumbai, Maharashtra<br><sub>19.04° N, 72.84° E · Mahim Creek</sub> | **8.23 km** | 73 km² (7,295 ha) | Vihar Lake to Mahim Creek | [Open twin](https://mithi-3d-river.onrender.com/) |

> **River length** (km) and **catchment area** (km²) are separate fields on purpose. The lengths are shown exactly as given (16.796 km, 12.715 km, 8.23 km) and are never rounded.

Each river has its own accent colour, used for its marker, label, card border and buttons:

| River | Accent | Hex |
|---|---|---|
| Mula–Mutha | Emerald / aqua teal | `#2ee6c7` |
| Mandovi | Electric blue | `#3aa0ff` |
| Mithi | Violet | `#b06bff` |

---

## Features

### Intro video (landing)
The site opens with a 10-second full-screen RiverEye 3D digital-twin film (`media/rivereye-landing.mp4`). It starts muted, because browsers block autoplay with sound, and offers **Sound on/off** and **Skip intro** buttons. **Enter**, **Space** or **Esc** also skips. When the film ends the dashboard fades in and its entrance animation starts. If the video can't play (blocked autoplay, slow network, missing file), visitors get a **Play intro** button or go straight to the dashboard after 8 seconds. Visitors with reduced motion turned on skip the intro.

### Visitor's live location
Next to **Live System** in the header, the visitor's own latitude and longitude are shown and updated as they move. Hover over it to see the accuracy and the last update time. The browser asks for permission the first time, after the intro has finished. If permission is blocked, the header shows **Enable location** instead, and clicking it tries again. Location needs **https** or **localhost**, so Vercel works but opening `index.html` directly as a file does not.

### Cinematic entrance (about 2.4 s)
1. The dark navy background fades in.
2. The logo scales in, then the navigation items enter one by one.
3. The satellite map reveals itself from a soft blur.
4. The hero heading enters word by word, followed by the tagline and description.
5. The statistics rise in and the **03 Monitored Rivers** counter counts up once.
6. The three geographic markers pop in one after another, each with its label and dotted connector.
7. The river cards rise in turn, each with a masked photo reveal.
8. The footer fades in last.

Navigation stays clickable throughout the sequence.

### Living India map
- Esri World Imagery satellite tiles through Leaflet, framed on the western coast of India.
- Markers at the real coordinates of each river, with pulse rings in the river's colour and a gentle breathing motion.
- Floating photo labels joined to their markers by animated dotted connector lines.
- A subtle continuous drift, a small mouse-follow parallax and a slow light sweep. The geography itself never moves.
- A live coordinate readout in the header that updates as the map pans.

### Selecting a river
Click a marker, a map label, a card or an entry in the **Rivers** menu, and the page:
- flies the map to that river,
- highlights its marker, label, connector and card,
- opens a panel on the map with the river's photograph, coordinates, length, an **Open Digital Twin** button and an **India view** button.

Press **Esc** or click **India view** to return to the full map.

### Card ↔ map sync
Hovering a card lifts it, zooms its photo to 1.05 and runs a light reflection across it. At the same time the matching marker brightens, its pulse ring expands, its label grows and its connector line speeds up.

### Navigation
- A sliding underline follows the hovered item and settles on the active section.
- The **Rivers** and **Intelligence** dropdowns open on hover or click, animate smoothly, and close on Esc or a click outside.
- Each dropdown item shows a small arrow on hover.

---

## Screenshots

<table>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/river-selected.png" alt="Mithi selected: map zoomed to Mumbai, panel with photo, card highlighted">
      <p align="center"><b>River selected.</b> The map flies to Mithi, the panel shows its photo and the card is highlighted.</p>
    </td>
    <td width="50%">
      <img src="docs/screenshots/card-hover.png" alt="Hovering the Mandovi card highlights its marker and label">
      <p align="center"><b>Card hover.</b> The Mandovi card lifts and its marker, label and connector light up.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/rivers-menu.png" alt="Rivers dropdown menu open">
      <p align="center"><b>Rivers menu.</b> Animated dropdown with arrow hover.</p>
    </td>
    <td width="50%">
      <img src="docs/screenshots/overview-1366.png" alt="Full page at 1366×768">
      <p align="center"><b>1366 × 768.</b> Everything still fits on one screen.</p>
    </td>
  </tr>
</table>

<details>
<summary><b>1600 × 900</b></summary>

![RiverEye at 1600×900](docs/screenshots/overview-1600.png)

</details>

---

## Running locally

RiverEye is a single static HTML file. There is no build step and nothing to install.

**Option 1: open the file.** Double-click `index.html`.

**Option 2: serve the folder** (recommended, so every browser loads the images the same way):

```bash
# Python
python -m http.server 8080

# or Node
npx serve .
```

Then open <http://localhost:8080>.

An internet connection is needed for the satellite tiles (Esri), Leaflet (unpkg) and the Outfit font (Google Fonts).

### Deploying
Upload the folder to any static host, such as Vercel, Netlify, GitHub Pages, S3 or nginx. Only these files are needed:

```
index.html  logo.webp  favicon.webp  images/  media/
```

---

## Project structure

```
RiverEye_All/
├── index.html          # The whole app: markup, styles and script
├── logo.webp           # RiverEye logo (header and footer)
├── favicon.webp        # Browser tab icon
├── media/
│   ├── rivereye-landing.mp4       # Landing intro video (10 s, H.264 + AAC)
│   └── rivereye-landing-poster.webp # First frame, shown while the video loads
├── images/
│   ├── mula.webp       # Mula–Mutha photograph
│   ├── mandovi.webp    # Mandovi photograph
│   └── mithi.webp      # Mithi photograph
└── docs/
    └── screenshots/    # Images used in this README
```

---

## How it works

| Layer | Technology |
|---|---|
| Map | [Leaflet 1.9.4](https://leafletjs.com/) with Esri World Imagery tiles |
| Layout | CSS Grid: 4 rows (header, map, cards, footer) sized to `100dvh` |
| Animation | CSS keyframes and transitions only (no animation library, no JavaScript animation loops) |
| Connectors | One persistent SVG `<path>` per river, updated in place on map move or zoom |
| Font | Outfit (Google Fonts) |

The main pieces of the script in `index.html`:

- **`RIVERS`**: the data array that drives the cards, markers, labels and panel.
- **`TIMELINE`**: entrance timing for markers, cards and stats.
- **`layoutCallouts()`**: positions the labels and connector lines from map coordinates, and hides those whose river is off screen.
- **`setHot(id, on)`**: hover sync between card, marker, label and connector.
- **`focusRiver(id)` / `resetView()`**: select a river or return to the India view.
- **`moveInk(el)` / `setActiveNav(el)`**: the sliding navigation indicator.

---

## Editing river data

All river content lives in the `RIVERS` array near the top of the `<script>` in `index.html`:

```js
{
  id: "mula",
  name: "Mula–Mutha",
  place: "Pune, Maharashtra",
  lat: 18.57306, lng: 73.83167,       // marker position (keep geographically accurate)
  coord: "18.57° N, 73.83° E",
  point: "Sangamwadi confluence",
  length: "16.796 km",                // river length, never rounded
  area: "2,039 km²",                  // catchment area (a separate field from length)
  areaNote: "Catchment",
  course: "Mula and Mutha to the Bhima",
  color: "#2ee6c7",                   // river accent colour
  url: "https://mula-mutha-3d-production.up.railway.app/",
  photo: "images/mula.webp",
  credit: "Alexey Komarov, CC BY-SA 4.0",
  dx: 128, dy: -36                    // label offset from the marker, in pixels
}
```

Change the values there and the cards, markers, labels and selection panel all update together.

---

## Single-screen layout rules

The whole page fits in one browser viewport with no vertical scrolling. It has been checked at:

| Resolution | Page height | Card overflow | Console errors |
|---|---|---|---|
| 1920 × 1080 | 1080 px | none | none |
| 1600 × 900 | 900 px | none | none |
| 1366 × 768 | 768 px | none | none |

When changing the page:
- Don't add rows to the `body` grid or grow the header or footer heights.
- Keep the card fact grid at two columns, and add spacing only inside the card body.
- Animate only `transform`, `opacity`, `filter` and `clip-path`, so animations never shift layout.
- Below 900 px wide, the layout switches to a scrollable stacked version for tablets and phones.

---

## Browser support and accessibility

- Works in current Chrome, Edge, Firefox and Safari. It uses `dvh`, `color-mix()` and the CSS `translate` and `scale` properties.
- With **prefers-reduced-motion** turned on, all animation is skipped and the page shows in its final state immediately.
- Keyboard: every control is a real `<button>` or `<a>` with a visible focus ring. **Esc** closes menus or returns to the India view.
- Dropdowns set `aria-expanded`. The selection panel is `inert` and `aria-hidden` while closed.

---

## Credits

- **Satellite imagery**: Esri, Maxar, Earthstar Geographics and the GIS User Community
- **Map library**: [Leaflet](https://leafletjs.com/)
- **River photographs** (CC BY-SA 4.0):
  - Mula–Mutha: Alexey Komarov
  - Mandovi: C. V. Achary
  - Mithi: Trinidade

---

<div align="center">

**River Intelligence Platform**

Coverage: Pune | Goa | Mumbai · System Status: Operational · **v1.0**

<sub>© 2026 planeteyefarm.ai</sub>

</div>
