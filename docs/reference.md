# Reference

## External data

The app calls two public services directly from the phone. Neither needs a key.

| What | URL | When |
|---|---|---|
| All bus stops | `https://data.busrouter.sg/v1/stops.min.json` | once per launch |
| All bus services and their routes | `https://data.busrouter.sg/v1/services.min.json` | once per launch |
| Live arrivals for one stop | `https://arrivelah2.busrouter.sg/?id=<stopCode>` | every second, per visible stop |

### `stops.min.json`

```json
{ "09047": [103.8326, 1.30489, "Orchard Stn/Tang Plaza", "Orchard Rd"], ... }
```
`code: [lng, lat, name, road]`. `useStops()` turns it into `[{ code, name, road, lng, lat }]`.

### `services.min.json`

```json
{ "36": { "name": "...", "routes": [["10009", "10011", ...], [...]] }, ... }
```
`useStopServices()` flattens the routes into `{ stopCode: [serviceNo] }`, so a stop shows every service that calls there, even ones with no live timing right now (they get an empty bar).

### Arrivals

```json
{ "services": [
  { "no": "36", "next": { "time": "2026-12-18T08:01:12+08:00", ... }, "next2": { ... }, "next3": { ... } }
] }
```
Only `no` and `next*.time` are used. The API sometimes lists a later bus first, so `BusBar` sorts the three by time.

## Saved stops (storage)

Key `buswhen.saved` in AsyncStorage (that's `localStorage` on the web):

```json
[{ "code": "09047", "name": "Orchard Stn/Tang Plaza", "road": "Orchard Rd", "services": ["36", "77"] }]
```
The array order is the tile order. An empty `services` array means "show every bus". The very first version stored an object keyed by stop code; `useSaved()` still reads that and migrates it.

## `route.js`

```js
import { findRoute, fareCents, TRANSFER_MIN } from './route.js';
```

### `findRoute(from, to) -> Route | null`

`from` and `to` are station names as in `STATIONS` (e.g. `'Jurong East'`). Returns `null` for a missing, unknown or identical pair.

```ts
type Route = {
  mins: number;        // ride time + TRANSFER_MIN per change, rounded
  km: number;          // sum of straight-line distances between stations
  legs: { line, from, to, stops, mins }[];   // one per line ridden
  hops: { from, to, line, mins, km }[];      // one per station-to-station hop
  stations: string[];  // every station passed, from first to last
};
```

Dijkstra runs over `(station, line)` states: moving along an edge on the same line costs the edge's minutes; switching lines at an interchange adds `TRANSFER_MIN` (4). The next node is found by a linear scan, which is fine for about 150 stations.

### `fareCents(km, when = new Date()) -> number`

Adult card fare in cents: one band up to 3.2 km, then one band per extra km, flat from 40.2 km. Uses the 2025 table before 26 Dec 2026 00:00 SGT and the 2026 table after. Distances are straight lines, slightly under the track distance LTA charges by, so a fare can be a band or two low.

### Self-check

`node route.test.mjs` asserts same-line trips, joining across unopened stations, the Changi Airport branch, transfer counting, and that both directions take the same time.

## `mrt.js` (generated)

Written by `scripts/build_mrt.py`. Do not edit by hand.

| Export | Shape |
|---|---|
| `LINES` | `{ NS: { colour, name }, EW: ..., NE, CC, DT, TE }` (the Changi branch `CG` draws in EW green) |
| `STATIONS` | `{ "Jurong East": { codes: ["EW24", "NS1"], x, y } }`, `x/y` in map units |
| `EDGES` | `[from, to, line, mins, km, svgPath]` per adjacent pair; the path traces the line on the map |
| `MAP_IMAGE` | `{ x, y, w, h }`: where `assets/system-map.png` sits in map units |

## Layout maths (bus page)

- Bars scale with the screen: `k = clamp(inner / 328, 1, 1.6)`, so a 360 px phone is 1x.
- Columns: as many as fit three bars each. A stop with more buses than one column fits gets its own full-width row (bars shrink to 80% at most to fit one row).
- Each tile goes in the shortest column so far (masonry), using an estimated height.
- Fill heights: `minutes / 30 * barHeight`, each later bus at least 32 px above the one in front so its label stays readable, pushed back down if it would overflow.

## Accessibility

- Every icon button has an accessible label; bars read as "Bus 36: arriving, 9 min, 21 min".
- Tiles in Edit layout expose "Move earlier / Move later" accessibility actions.
- The flashing "arriving" fill stops flashing when the system asks for reduced motion.
- Esc closes the Edit layout sheet.

## Page state

The page lives in the URL hash on the web (`#mrt`), so Back and bookmarks work. On Android it's plain state.
