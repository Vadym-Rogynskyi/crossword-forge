# Crossword Forge

Build a symmetrical crossword grid, let the word engine fill it, write the clues and print or solve the result.

**Live site:** https://vadym-rogynskyi.github.io/crossword-forge/

![Screenshot of Crossword Forge](cover.jpg)

## What it does

- Rotational symmetry and automatic numbering
- Backtracking fill engine with an 11,000-word list that runs in your browser
- Live word suggestions for the slot you are on
- Clue editor with checks for short words and unlinked areas
- Solve mode and print layout

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
