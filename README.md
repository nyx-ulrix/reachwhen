# Reach When?

**Live Singapore bus arrivals, plus MRT routes, times and fares, in one installable app.**
Live at **[reachwhen.liewjiaen.com](https://reachwhen.liewjiaen.com)** · Android APK on the [Releases page](https://github.com/nyx-ulrix/reachwhen/releases/latest)

<p align="center"><img src="docs/media/demo.gif" alt="Saving a stop, finding stops nearby, then planning an MRT trip" width="300"></p>

> **Skills demonstrated:** JavaScript, React Native, Expo (web export + Android), React Native Web, react-native-svg, PWA (manifest + service worker), Python (NumPy/SciPy image analysis), Dijkstra shortest paths over a state graph, responsive masonry layout, accessible custom controls, polling with in-flight de-duplication, bundle-size optimisation.

---

## Contents

- [What it does](#what-it-does)
- [Screenshots and video](#screenshots-and-video)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Project layout](#project-layout)
- [Further docs](#further-docs): [reference](docs/reference.md) · [how-to guides](docs/guides.md) · [troubleshooting & FAQ](docs/troubleshooting.md)
- [Deployment](#deployment)

## What it does

**Bus page**
- Search any of Singapore's ~5,000 bus stops by code or name, or tap the crosshair to list the nearest stops (your location never leaves the phone).
- Each stop is a tile of pill-shaped bars, one per bus service. The next three buses are stacked fills (coral, blue, green) that drain as the bus gets closer; a bus under a minute away flashes.
- Arrivals refresh every second, straight from the phone to a public arrivals API. Polling pauses while the tab is hidden, and a stop is never requested twice at once.
- Bookmark stops to keep them; tap the pencil to show only the buses you care about.
- Saved stops are laid out as a masonry bento grid that sizes each tile to its buses; **Edit layout** lets you drag tiles into a new order or remove them.

**MRT page**
- Pick two stations by typing (names or codes like `NS24`) or by tapping them on the system map.
- Get the journey time (including about 4 min per change), the adult card fare, the number of changes and the distance.
- The map greys out everything except your route, with a dot in the line's colour at every station you pass.
- Pinch or use the buttons to zoom; the map opens centred on your trip.

**Everywhere**
- Installs to a phone's home screen as a PWA and opens offline (network-first app shell).
- No account, no server, no tracking: saved stops live in the browser's storage.

## Screenshots and video

Full recording: [docs/media/demo.mp4](docs/media/demo.mp4) (about 45 s).

| Saved stops | Search | Stops near me |
|---|---|---|
| <img src="docs/media/01-bus-saved-stops.webp" width="230"> | <img src="docs/media/03-search.webp" width="230"> | <img src="docs/media/05-nearby.webp" width="230"> |
| **Searched stop** | **Edit layout** | **More saved stops** |
| <img src="docs/media/04-searched-stop.webp" width="230"> | <img src="docs/media/06-edit-layout.webp" width="230"> | <img src="docs/media/02-bus-more-stops.webp" width="230"> |
| **MRT map** | **MRT route** | **Route legs** |
| <img src="docs/media/07-mrt-map.webp" width="230"> | <img src="docs/media/08-mrt-route.webp" width="230"> | <img src="docs/media/09-mrt-legs.webp" width="230"> |

*The media was captured at night, when no buses run, so the bus bars show sample arrival times fed in by the capture script. The stop list, routes and every MRT screen are real.*

## Architecture

There is no backend. The phone talks to two public data services directly, and everything MRT-related is computed on the device from data bundled at build time.

```mermaid
flowchart LR
  subgraph Device["Phone / browser"]
    App["App.js<br/>bus page, layout, page switch"]
    Mrt["MrtPage.js<br/>map, route bar, results"]
    Route["route.js<br/>Dijkstra + fare table"]
    Data["mrt.js (generated)<br/>stations, edges, map paths"]
    Store[("AsyncStorage<br/>localStorage on web<br/>saved stops")]
    SW["sw.js<br/>offline app shell"]
    App --> Mrt --> Route --> Data
    Mrt --> Data
    App <--> Store
  end
  App -- "once per launch" --> Stops["data.busrouter.sg<br/>stops + services JSON"]
  App -- "every second, per visible stop" --> Arr["arrivelah2.busrouter.sg<br/>live arrivals"]

  subgraph Offline["Build-time pipeline (Python / Node, run by hand)"]
    CSV["data/mrt_travel_times.csv"] --> Build["scripts/build_mrt.py"]
    Geo["sgraildata geojson<br/>(station coordinates)"] --> Build
    SVG["LTA system map SVG<br/>(not in git)"] --> Render["scripts/render_svg.mjs"] --> Align["scripts/align_map.py<br/>NumPy + SciPy"]
    Align --> Layout["data/map_layout.json<br/>assets/system-map*.png"] --> Build
  end
  Build --> Data
```

Routing runs Dijkstra over **(station, line)** states, so staying on a line is free and changing lines costs a fixed `TRANSFER_MIN` (4 min). Fares come from the adult card distance bands, switching to the new fare table automatically on 26 Dec 2026. See [docs/reference.md](docs/reference.md) for the details.

## Tech stack

| Area | Choice |
|---|---|
| App | React 19, React Native 0.88, Expo SDK 58 (`output: single` web export) |
| Web | React Native Web, PWA manifest + service worker |
| Graphics | react-native-svg (map, masks, route dots), Phosphor icons |
| Fonts | Shrikhand (display), Space Grotesk (UI) via `@expo-google-fonts` |
| Storage | `@react-native-async-storage/async-storage` |
| Data pipeline | Python 3 (NumPy, SciPy, Pillow), headless Chrome via Node |
| Hosting | Self-hosted Deployer behind a Cloudflare Tunnel, static files |

## Getting started

Needs Node 20+ and npm.

```bash
git clone https://github.com/nyx-ulrix/reachwhen
cd reachwhen
npm ci
npx expo start --web     # dev server, press w to open the browser
node route.test.mjs      # MRT routing and fare self-check
npm run build            # static web build in dist/
```

Serve `dist/` with any static file server (for example `npx serve dist`). No environment variables or API keys are needed.

To run on Android, see [docs/guides.md](docs/guides.md#build-the-android-apk), or install the APK from [Releases](https://github.com/nyx-ulrix/reachwhen/releases/latest).

## Project layout

```
App.js              bus page, bento grid, edit-layout sheet, page switch (#mrt in the URL)
MrtPage.js          MRT page: system map, route bar, stats and legs
route.js            findRoute() and fareCents(), pure functions
route.test.mjs      assert-based self-check for route.js
mrt.js              GENERATED by scripts/build_mrt.py: LINES, STATIONS, EDGES, MAP_IMAGE
ui.js               colours, shared styles, Btn and IconBtn
public/             manifest.json, sw.js, PWA icons (copied into dist/)
assets/             app icons, system-map.png and its grey copy
data/               travel-time CSV and the measured map layout
scripts/            build_mrt.py, align_map.py, render_svg.mjs
deploy/deployer.json  how the Deployer host builds and serves the app
style.md            the neobrutalist style guide the UI follows
```

## Further docs

- **[Reference](docs/reference.md)**: data sources and their JSON shapes, storage format, `route.js` API, `mrt.js` format, layout maths.
- **[How-to guides](docs/guides.md)**: run it, add a new MRT station or line, re-align the map, build the APK, deploy.
- **[Troubleshooting & FAQ](docs/troubleshooting.md)**: empty bars, location errors, stale PWA, fare accuracy and more.

## Deployment

Live at [reachwhen.liewjiaen.com](https://reachwhen.liewjiaen.com) on a self-hosted [Deployer](deploy/deployer.json) instance: a static build (`npm ci && npm run build`, served from `dist/`). No keys, no server code.

## Credits

Bus data: [busrouter.sg](https://busrouter.sg) by Lim Chee Aun (stops, services and the arrivelah arrivals proxy over LTA DataMall). Station coordinates: [cheeaun/sgraildata](https://github.com/cheeaun/sgraildata). The system map artwork is LTA's. This is an unofficial hobby project, not affiliated with LTA, SBS Transit or SMRT.
