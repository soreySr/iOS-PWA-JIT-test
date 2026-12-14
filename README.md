# JIT Permission Test

A minimal, installable offline PWA for checking PWA display mode and observing JavaScript warm-up performance.

## Deploy

Enable **GitHub Pages** for this repository, using the `main` branch and `/(root)`. Open the resulting **HTTPS** URL on the iPhone or iPad. Service workers require a secure context (HTTPS, or localhost for development).

## Install on iOS

Open the HTTPS site in Safari, choose **Share → Add to Home Screen**, then launch it from the Home Screen. The PWA indicator checks the browser's standalone/fullscreen display mode and the iOS `navigator.standalone` property.

## Offline

Open the site once while online and wait for **Offline support: Ready**. The service worker caches the app shell. Then enable Airplane Mode and reload the installed app to check offline launch.

## JIT test limitations

Web pages do not have a standard API that reports whether JavaScriptCore's JIT is enabled or currently executing compiled code. The JavaScript test compares an initial run with warmed-up runs and reports a performance signal. WebAssembly is separately compiled and executed as a capability check. Neither result proves JIT access or identifies the exact execution tier.

Timing can be affected by device temperature, battery state, background activity, browser version, and system load. Repeat tests under comparable conditions. Use HTTPS; do not treat an HTTP result as comparable to an HTTPS result.

## Files

- `index.html` — minimal interface and tests
- `manifest.json` — PWA metadata
- `sw.js` — offline cache
- `icon.svg` — app icon