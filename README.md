# Conway's Game of Life

A simple, single-file implementation of [Conway's Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life) in HTML, CSS, and JavaScript.

Open `game-of-life.html` in any web browser to play — no installation required.

## Features

- 40×40 grid by default (resizable up to 100×100 via dropdown)
- Toroidal (wrap-around) or closed borders
- Adjustable speed from 0.1s to 10s per generation
- Click cells to toggle them alive/dead
- Click-and-drag to paint cells (hold mouse down to fill with the clicked state)
- Reset, Randomize, Run/Pause controls
- Spacebar to toggle Run/Pause
- Generation counter

## Controls

| Control | Action |
|---------|--------|
| **Click a cell** | Toggle alive/dead |
| **Click + drag** | Paint cells with the state of the first clicked cell |
| **Run / Pause** | Start or stop the simulation |
| **Reset** | Clear the grid and pause |
| **Randomize** | Fill the grid with a random pattern |
| **Speed slider** | Change seconds per turn (0.1s – 10s) |
| **Grid size** | Change board dimensions |
| **Toroidal / Closed** | Toggle edge wrapping |
| **Spacebar** | Toggle Run / Pause |

## Rules

1. **Underpopulation:** Live cell with fewer than 2 neighbors dies.
2. **Survival:** Live cell with 2 or 3 neighbors lives.
3. **Overpopulation:** Live cell with more than 3 neighbors dies.
4. **Reproduction:** Dead cell with exactly 3 neighbors becomes alive.

## How to run

1. Download or clone this repository.
2. Open `game-of-life.html` in your web browser.

## Want to host it online?

Enable **GitHub Pages** in your repository settings, and your game will be live at:

