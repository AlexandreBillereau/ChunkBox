# ChunkBox

Desktop flashcard app that schedules reviews with the **Leitner system** (spaced repetition): a card you answer correctly moves up a level and comes back later; a card you miss goes back to level 1.

Built with **Tauri (Rust)** for a small native binary, **React + Tailwind** for the UI and a local **SQLite** database, so everything works offline and stays on your machine.

## Features

- Create boxes (one per subject) and add question / answer cards
- Daily review session with only the cards that are due
- Level-based scheduling: correct → next level, wrong → back to level 1
- Local storage in SQLite through `tauri-plugin-sql`

## Stack

| Layer | Tech |
|---|---|
| Shell | Tauri 1.5 (Rust) |
| UI | React 18, Tailwind CSS, Vite |
| Data | SQLite (`boxs`, `levels`, `questions` tables) |

```
src/
├── backend/      SQLite access (db.ts), review-date logic
├── components/   start, create card, review screens
└── leitnerBox.jsx
src-tauri/        Rust entry point and Tauri config
```

## Run it

Requirements: Node.js 18+, Rust and the [Tauri prerequisites](https://tauri.app/v1/guides/getting-started/prerequisites).

```bash
npm install
npm run tauri dev     # development
npm run tauri build   # native installer for the current OS
```

Status: prototype (2024).
