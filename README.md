# Wizard Hacker

A browser game for iPhone, built for ages 5 to 99. You play a wizard in cool sunglasses who hacks a neon city, one building at a time, by solving number and pattern puzzles. Each right answer casts a spell. Get too many wrong and the alarm goes off.

It is a single HTML file with no build step, no dependencies and no network requests.

## How to play

1. Pick Easy, Normal or Hard on the start screen, then tap **START**.
2. Choose a building from the city map. Buildings unlock in order.
3. The wizard starts on the roof and climbs down a ladder, one floor per puzzle, to reach the vault at the bottom.
4. Solve each puzzle. A correct answer casts a spell and moves the wizard down a floor.
5. A wrong answer adds a strike on the alarm bar (three strikes in total). After each miss the game shows the rule behind the pattern.
6. On the third strike the police arrive. Tap **RUN** as fast as you can to slide down the rope and escape in the getaway car before the timer runs out.
7. If the police catch you, you restart from the floor you were on, not from the roof.

## Features

- **14 buildings** with their own colour schemes and 4 to 10 puzzles each. The last puzzle in every building is a harder "vault code".
- **7 puzzle types**, never repeated back to back:
  - What number comes next
  - Which number is missing
  - Colour and shape patterns
  - Fill the gap in a sum (add, subtract, then times tables)
  - Number machine (work out the rule, then apply it)
  - Odd one out
  - Growing jumps (+1, +2, +3 and so on)
- **Three difficulty levels.** Easy has shorter buildings and gentler puzzles, Hard ramps up fastest.
- **Hints.** Three per building. The first removes one wrong answer, later ones show the rule.
- **Stars.** Up to three per building (three for no mistakes, two for one or two mistakes, one otherwise). Stars unlock wizard hats, sunglasses colours and staff glows in the **Dress your wizard** screen.
- **Adaptive chase.** After each failed chase the next one needs fewer taps and allows more time. A success resets it.
- **Read aloud.** Puzzles are spoken using the browser's built-in voice. Tap the puzzle numbers to hear them again.
- **Original music and sound.** A synthesised chiptune soundtrack with a pulsing bass, arpeggios and drums, which speeds up as you near the hack. All audio is generated in the browser. It pauses when the page is hidden.
- **Settings** (from the start screen): reduce flashing, foam mode (cartoon foam instead of bullets) and read aloud on or off.
- **Map button** during play to leave a building. Tap twice to confirm.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole game: HTML, CSS and JavaScript |
| `apple-touch-icon.png` | 180 x 180 icon used when saved to the iPhone Home Screen |
| `icon-1024.png` | Full-size icon artwork (optional, not used by the game) |

Keep `index.html` and `apple-touch-icon.png` in the root of the repository with those exact names.

## Hosting on GitHub Pages

1. Create a repository and upload the files above to the root.
2. Go to **Settings, then Pages**.
3. Set the source to the `main` branch and the `/ (root)` folder, then save.
4. After a minute or so the game is live at `https://<username>.github.io/<repository>/`.

## Adding it to the iPhone Home Screen

1. Open the game URL in Safari.
2. Tap **Share**, then **Add to Home Screen**.
3. Launch it from the new icon.

## Saved progress

Progress is stored in the browser's `localStorage` on the device. Nothing is sent to a server.

| Key | Contents |
| --- | --- |
| `wh` | Number of buildings unlocked |
| `whs` | Difficulty, settings, stars per building and wizard colours |

Things to know:

- Progress is per device and per browser. The Home Screen app and a Safari tab can keep separate saves.
- Clearing Safari website data, or Private Browsing, loses the save.
- Only completed buildings are saved. Leaving a building part way restarts it.
- The save belongs to the site address. If the game moves to a different URL it starts fresh.

## Audio notes for iOS

- Safari only starts audio after a tap, so music begins when you press START.
- The game asks iOS to treat its sound as media playback so the ring/silent switch should not mute it. If you hear nothing, check that switch and the volume.
- Music, the spoken voice and the silent keep-alive audio stop when the page is hidden or minimised, and resume when you return.

## Customising

Everything is in `index.html`. Useful places to start:

- `B` lists the buildings (name and emoji). Add entries to lengthen the game.
- `gen`, `gen0` and the `G` object inside `gen` control puzzle types and the level at which each appears.
- `pl()` and the `total=` line in `startLevel` set how difficulty and building length scale.
- `need`, `limit` and `cf` in `wrong()` set how many taps and how much time a chase takes.
- `HATS`, `GL` and `OR` hold the wizard colours and the number of stars needed to unlock each.
- `MUS` area (`ROOT`, `CH`, `LEAD`, `ARP`) holds the chords and melody of the music.
- `WALL` and `LIT` set the building and window colours per level.

## Compatibility

Designed for iPhone Safari and tested only lightly beyond that. It should work in current desktop and Android browsers, but audio, speech and Home Screen behaviour vary by browser.

## Credits

Game design, art and music are original and generated in the browser with canvas drawing and the Web Audio API. The police and city styling is inspired by neon-sunset game aesthetics but uses no third-party assets. The code was written with Claude, built and refined from the author's and his son's feedback.
