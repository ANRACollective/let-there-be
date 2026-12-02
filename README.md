# Let There Be

A game that encourages Bible reading. Read a passage, choose how deep to go, earn light, and watch the days of creation appear on a world in space.

## What is in this folder

| File | What it is |
|---|---|
| `index.html` | The whole game: page, styling and code in one file |
| `design-note.md` | Every design decision so far, and what is next |
| `README.md` | This file |

## How to play

Double-click `index.html`. It opens in your browser and needs no installation. It loads its fonts from Google Fonts, so the lettering looks plainer without an internet connection.

Progress is saved in that browser on that computer only. "Start over" at the bottom clears it.

## How the code is organised

Open `index.html` in a text editor (Notepad works; VS Code is better). The script at the bottom has labelled sections:

1. **Data**: the readings, the word meanings, the stages of each world and the points rules.
2. **State**: what changes as you play (points, steps done, journal).
3. **Rules**: functions that change the state.
4. **Screen**: one function, `render`, that redraws everything from the state, plus the code that draws the world pixel by pixel.
5. **Wiring**: connects each button to a rule.

Easy first edits: change `UNLOCK_COST` or the numbers in `POINTS`, add a reading to `READINGS`, or reword a line in `STAGES`. Save the file and refresh the browser to see the result.

## Known gaps

- Verse text (Berean Standard Bible) and word meanings were typed from memory and must be checked before sharing.
- Only days one (light) and two (sky) are built.
- The gentle streak is not built yet.
