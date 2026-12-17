# How-to guides

## Run it locally

```bash
npm ci
npx expo start --web
```
Press `w` to open the browser. Edits reload live. To try the location button on a laptop, use your browser's dev tools sensor panel to set a Singapore location (for example 1.3009, 103.8395).

## Use it on your phone

1. Open [reachwhen.liewjiaen.com](https://reachwhen.liewjiaen.com).
2. Search a stop (`09047` or `orchard`), or tap the crosshair for stops near you.
3. Tap a result, then the bookmark to save it.
4. Tap the pencil on a saved stop and pick the buses you want; tap it again when done.
5. With two or more saved stops, **Edit layout** lets you drag tiles into order or bin them.
6. Add to home screen: Chrome's menu > *Install app*, or Safari's Share > *Add to Home Screen*.

## Plan an MRT trip

1. Tap the train button at the top right (or open `/#mrt`).
2. Type a start station (name or code, e.g. `NS24`) and pick it, then the end station. Or tap two stations on the map.
3. The arrow swaps direction; the cross clears both; tap a chosen station to change it.

## Build the Android APK

Needs the Android SDK and JDK 17+ (Android Studio's bundled JBR works).

```bash
npm ci
npx expo prebuild -p android      # generates android/ (git-ignored, never edit by hand)
cd android
./gradlew assembleRelease
# -> android/app/build/outputs/apk/release/app-release.apk
```
The Expo template signs release builds with the debug keystore, which is fine for sideloading. For a store build use `eas build -p android`.

On Android the "Stops near me" button reports that location isn't available (it uses the browser's geolocation API) and pinch zoom on the map is web-only; the zoom buttons work everywhere.

## Add or change an MRT station or line

1. Edit `data/mrt_travel_times.csv` (adjacent stations and minutes), and if it's a new station add a rough position to `POS` in `scripts/build_mrt.py`.
2. Stations listed but not open yet go in `NOT_OPEN`; the line is joined across them.
3. Run `python scripts/build_mrt.py`. It regenerates `mrt.js`.
4. Run `node route.test.mjs`.

## Re-align the map to a new LTA system map

The SVG is LTA's and is kept out of git.

1. Save the SVG as `data/system-map.svg`.
2. `node scripts/render_svg.mjs` renders `data/system-map-hi.png` with headless Chrome.
3. `python scripts/align_map.py` finds every station's code box, fits the stations onto them, traces each line, and writes `data/map_layout.json` plus `assets/system-map.png` and its grey copy.
4. `python scripts/build_mrt.py` to regenerate `mrt.js`.

## Deploy

It's a static site. `deploy/deployer.json` tells the Deployer host to run `npm ci && npm run build` and serve `dist/`, with `index.html` as the fallback. Any static host works the same way (Netlify, GitHub Pages, S3...): upload `dist/`.

After a deploy, bump `CACHE` in `public/sw.js` only if you change the caching logic itself; the app shell is network-first, so new builds show up on the next online load.
