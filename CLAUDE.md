# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Single-file vanilla web app — no build step, no dependencies, no package manager. Everything lives in `index.html`: HTML structure, CSS (`<style>`), and JavaScript (`<script>`), all inline.

To run: open `index.html` in a browser. To deploy: push to GitHub; the file is self-contained.

## Architecture

The file is divided into clearly commented sections inside `<script>`:

- **DATA** — `PLATES` array (~175 entries). Each entry: `{ code, name, region }`. `region` is kept for source-level context but intentionally hidden from the UI.
- **STATE** — `state` object reset on each game. Holds score, timer, current question, lifeline flag, used-codes set.
- **SCREENS** — `showScreen(id)` swaps active screen by toggling `.active` class on `.screen` divs. Three screens: `screen-home`, `screen-quiz`, `screen-gameover`.
- **LEADERBOARD** — persisted in `localStorage` under key `plQuizScores`. Top 5 scores, sorted descending.
- **QUESTION GENERATOR** — `generateQuestion()` picks a random unseen `PLATES` entry, randomly chooses question type (`city_to_plate` or `plate_to_city`), picks 3 wrong options, shuffles all 4.
- **RENDER QUESTION** — `renderQuestion()` builds HTML for the question card and four answer buttons. `makePlate(code, large)` renders the SVG-free plate component as HTML.
- **TIMER** — dual display: circular SVG (`t-circle`) + linear bar (`t-bar-linear`). 15 seconds per question. Color shifts: green → orange (≤7s) → red (≤3s).
- **LIFELINE** — 50/50: eliminates 2 of 3 wrong answers, usable once per game.
- **GAME FLOW** — sudden death: one wrong answer or timeout ends the game immediately.

## Key conventions

- `region` field in `PLATES` must stay in the data but must **not** appear anywhere in rendered HTML (question card, answer buttons, game-over message).
- Answer buttons use `.eliminated` class (not `display:none`) for the 50/50 lifeline — they stay in layout but are visually faded and disabled.

## Git workflow

After every change, commit and push to `https://github.com/oscargrzywa/quiz-tablice-rejestracyjne`.

Commit messages must be detailed and precise — not just a one-liner subject, but a full description of **what changed and why**. Use the following format:

```
<Krótki tytuł zmiany (imperatyw, po polsku)>

- <Konkretna zmiana 1 — co dokładnie zostało zmodyfikowane i dlaczego>
- <Konkretna zmiana 2>
- ...
```

Example of a good commit message:
```
Ukryj informację o województwie w UI

- Usunięto div.q-region z karty pytania (typ city_to_plate) — województwo
  nie powinno być widoczne dla gracza, zostaje tylko w danych źródłowych
- Usunięto tag <small> z przycisków odpowiedzi (typ plate_to_city)
- Usunięto "(woj. X)" z komunikatu na ekranie końca gry
```
