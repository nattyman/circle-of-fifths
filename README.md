# Guitar circle of fifths

An interactive circle of fifths for guitar. Major keys sit on the outer ring and their relative minors on the inner ring. Tap any key to make it the root: the wheel turns it to the top and every chord is relabelled with its Roman numeral for that key.

For the chosen root the page shows the key signature, the scale, a chord diagram for each of the seven chords in the key, twenty progressions you can play back, and the scale across the first twelve frets.

The Voicings tab takes any of those progressions and shows a chord shape for each step in one part of the neck (open position, around the 5th fret or around the 9th), as triads, seventh chords or colour chords (sus, add9, sixths, ninths). Tapping a chord also offers other colours for it, limited to notes from the key, and chord substitutions with the reason for each. Each chord gets the shape closest to the one before it, notes held over from the previous chord are marked, and tapping a chord lists all its shapes so you can swap one in. The shapes are generated from a small table of movable templates in `index.html`.

You can also build your own progressions on the Voicings tab: name one, tap chords from the key (or common ones from outside it) in playing order, and save. A progression is stored by chord number, so it follows you to any key of the same kind, major or minor. Your progressions are kept in the browser's local storage on that device only; they are not synced anywhere, and clearing site data removes them.

The Modes tab covers the seven modes plus the major and minor pentatonic scales, either as the modes of the chosen key or all on the same root. For each it shows the formula, home chord and character note, the notes across the whole neck, and fingering patterns (the five pentatonic boxes, or three notes per string for the modes), with playback.

The CAGED tab shows the five places the chosen chord can be played, using the open C, A, G, E and D shapes moved up the neck (and their minor versions in a minor key). Each shape can be seen close up with its arpeggio, pentatonic or full scale around it, or all five together on the whole neck.

The Tuner tab is a guitar tuner for standard tuning (E A D G B E). It listens through the microphone, works out which string you plucked and shows how many cents flat or sharp it is. It also plays a reference note for each string, for tuning by ear. The microphone needs HTTPS (or `localhost`) and the browser's permission; nothing is recorded or sent anywhere.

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

## Version 2

`v2/` holds a ground-up redesign of the same app. It has four tabs at the bottom (Key, Progressions, Neck, Tuner), a key
picker that is one tap away on every screen, and all of version 1's features. On GitHub Pages it is served from the
`v2/` path of this site, next to version 1, and can be added to an iPhone Home Screen as its own app.

Both versions run on the same site, so they share the chosen key, the sound setting and your own saved progressions.
Each keeps its own offline copy.
