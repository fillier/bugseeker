# BugSeeker 🐛

A Minesweeper clone where bugs replace mines. Built with vanilla HTML, CSS, and JavaScript — no dependencies, single file.

**[Play it](https://fillier.github.io/bugseeker)**

## How to play

Reveal every safe cell without clicking a bug. Numbers show how many bugs are hidden in the 8 surrounding cells.

| Control | Action |
|---|---|
| Click | Reveal cell |
| Right-click / Two-finger tap / Ctrl+click | Flag 🚩 → Question ❓ → Clear |
| Shift+click | Flag cycle (single-button / stylus alternative) |
| Both mouse buttons on a number | Chord reveal — auto-reveals neighbours when flags match |
| Middle-click on a number | Chord reveal |

> **Mac trackpad:** two-finger tap flags, and pressing a second finger while one is held triggers chord reveal — same as the two-button shortcut.

## Difficulty

| Level | Grid | Bugs |
|---|---|---|
| Easy | 9 × 9 | 10 |
| Medium | 16 × 16 | 40 |
| Hard | 16 × 30 | 99 |

## Features

- First click is always safe — bugs are placed after the first reveal
- Chord preview: neighbouring cells visually depress while both buttons are held
- Dark theme with colour-coded adjacency numbers
- Timer and live bug counter

## Running locally

Just open `index.html` in any browser — no build step, no server required.
