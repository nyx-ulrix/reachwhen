# Troubleshooting & FAQ

**Every bar is empty / "No buses right now".**
Buses don't run from roughly 00:30 to 05:30. During the day, an empty bar means that service has no live timing at the moment (it still serves the stop, so it's listed).

**"Can't reach bus times. Retrying every second."**
The phone couldn't reach `arrivelah2.busrouter.sg`. Check your connection; the tile recovers by itself.

**"Couldn't load the stop list."**
The stop list loads once at launch from `data.busrouter.sg`. Reconnect and reopen the app.

**"Location is blocked."**
The site was denied location. Allow it in the browser's site settings, then tap the crosshair again. On the Android APK the button says location isn't available: it only works in the browser for now.

**"Couldn't find your location."**
GPS timed out (10 s). Try again outdoors or with Wi-Fi on.

**The installed app shows an old version.**
The service worker is network-first, so one online launch updates it. If not, close every tab/window of the app and reopen it.

**Is the fare exact?**
Not quite. Fares use straight-line distances between stations, which are a little shorter than the track distance LTA charges, so a fare can be a band or two low. Fares switch to the new table on 26 Dec 2026 automatically.

**Why isn't my LRT station there?**
MRT lines only; the LRT isn't routed (codes like BP or STC still appear in grey on station chips).

**Why does the trip time differ from Google Maps?**
Times are ride times plus 4 min per change. Waiting for the first train and walking to the platform aren't included.

**Where are my saved stops stored? Can I move them to another phone?**
Only in this browser's storage (`buswhen.saved` in localStorage). There's no account or sync. Clearing site data removes them.

**Does the app need an API key?**
No. Both data sources are public and keyless, and there are no AI features.

**`npm run build` fails with `EBUSY ... dist`.**
Something (a static server, an Explorer window) is holding `dist/` open. Stop it and build again.

**Node warns `MODULE_TYPELESS_PACKAGE_JSON` when running `route.test.mjs`.**
Harmless: `route.js` uses ES module syntax in a package without `"type": "module"` (Metro needs it that way).

**Android build on Windows fails with `ninja: error: mkdir(...): No such file or directory`.**
The native build paths go past Windows' 260-character limit when the repo sits deep in your folders. Copy or clone the project to a short path such as `C:\rw` and build there. A `subst` drive doesn't work, because Gradle's settings script resolves Node packages to their real paths.

**The APK crashes at once on an emulator with `couldn't find DSO to load: libreactnative.so`.**
It was built for arm64 only and the emulator is x86_64. Build with `-PreactNativeArchitectures=arm64-v8a,armeabi-v7a,x86_64` (the release APK already includes all three).
