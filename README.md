# Guitar circle of fifths

An interactive circle of fifths for guitar. Major keys sit on the outer ring and their relative minors on the inner ring. Tap any key to make it the root: the wheel turns it to the top and every chord is relabelled with its Roman numeral for that key.

For the chosen root the page shows the key signature, the scale, a chord diagram for each of the seven chords in the key, four progressions you can play back, and the scale across the first twelve frets.

## Files

- `index.html` is the whole app: markup, styles and script in one file, no build step.
- `manifest.webmanifest`, `apple-touch-icon.png`, `icon-192.png` and `icon-512.png` let it install to a phone's Home Screen with its own icon.
- `sw.js` keeps it working offline after the first visit.

## Run it

Open `index.html` in a browser. Offline support and Home Screen install need the files served over HTTPS (or `localhost`):

```
python3 -m http.server 8000
```

## Put it on a phone

1. Host the folder on any static HTTPS host. With GitHub Pages: Settings, Pages, deploy from the `main` branch, root folder.
2. Open the URL in Safari on the iPhone, tap Share, then "Add to Home Screen".

After changing any file, bump the `CACHE` name in `sw.js` so installed copies pick up the new version.
