# Music practice

Browser-based practice apps for guitar and piano. Each app is a single HTML file with no dependencies, no build step and no server: open it and play.

| File | What it is |
|---|---|
| `index.html` | Home page linking both apps |
| `guitar-practice.html` | Guitar practice app |
| `piano-practice.html` | Piano practice app |

## Features

**Both apps**
- Practice routines with a session length and timed exercises, rests and auto-advance
- Metronome that speeds up every few bars, every few seconds, evenly over the exercise, or only when you choose
- Count-in, accents, subdivisions, tap tempo and "drop back"
- How-to guide for every built-in exercise
- Progress log with streaks, tempo history and export/import backups
- Keyboard shortcuts (press `?`), full-screen mode and page-turn pedal support

**Guitar**
- Chord shapes and scale diagrams, with the five scale positions boxed
- Fretboard drills: note names (levels 1–6, adding one string at a time) and triad inversions, with a tone played as each prompt appears
- Random key and chord prompts

**Piano**
- Five-finger patterns, scales, chords and inversions, arpeggios, progressions and left-hand patterns in all 12 keys
- Keyboard diagram with standard fingering, and treble and bass staff notation
- Listen mode plays the pattern in time with the metronome
- Optional MIDI keyboard input (Chrome and Edge): "Wait for me" mode, or accuracy and timing scores

## Publishing with GitHub Pages

1. Create a repository and upload these files to it, keeping them all at the top level.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and the `/ (root)` folder, then **Save**.
4. After a minute or two the site appears at `https://<your-username>.github.io/<repository-name>/`.

The empty `.nojekyll` file tells GitHub Pages to serve the files as they are.

## Data and privacy

Routines and logs are saved in the browser's local storage on each device. Nothing is sent anywhere. The two apps keep their data separately. To move data between devices, use **Export** and **Import** on the Progress screen.

## Browser support

Recent Chrome, Edge, Firefox and Safari on a computer. MIDI keyboards work in Chrome and Edge only.
