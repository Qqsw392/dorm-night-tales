# Dorm Night Tales 🌙

A pass-and-play campus mystery party game: **one phone, 2–4 friends**, ask only yes/no questions to crack what really happened in the dorm.

Built for **Cosmo Hacks 2026** (College/University, solo) — theme: Tech for Student & Community Life.

**Play it: https://dormnighttales.xyz** (mirror: https://dorm-night-tales.pages.dev/)

## How to play

1. Pick a case and a mode (Party 2–4 players, Solo, or Host).
2. Tap a question chip or type your own yes/no question (English or Chinese — mixed questions work too).
3. You only get **Yes / No / Irrelevant**. Golden answers are key clues.
4. Find all key clues, then reveal the truth and check the scoreboard.

## What's inside

- **16 cases**: 15 main English campus cases — including 3 Spooky cases (Washroom, Corridor, Empty Bunk) — plus 1 hidden Observatory case
- Cinematic night-campus scene artwork for every case, with subtle animated atmosphere (rain, snow, dust, starlight)
- Daily Case with streaks, case filters (Random / All / Unsolved / Spooky / difficulty), and case file labels (CASE 01 · 23:15 · Downpour)
- Fair judging guards: negated or opposite-meaning questions never inherit a wrong Yes/No
- Settlement debrief with key-clue review, red-herring count, Top Detective MVP, and best-star records
- Achievements (including 👻 After Midnight for the Spooky cases), host mode, English/Chinese toggle, share poster with QR code, and a `?demo=1` demo mode that never touches your save

## Run it

Open `index.html` in any browser. No build step, no dependencies, works offline after load.

## Tech

Single-file HTML/CSS/JavaScript. Keyword-matched free-text judging with synonym expansion and negation/direction guards, local progress with save migration, Canvas share poster, lightweight UI designed for one shared phone.

## Disclosure

This project is a new English party-game build created during Cosmo Hacks 2026 (from 2026-12-20). It is inspired by the author's earlier Chinese campus lateral-thinking game 《宿舍夜话：校园海龟汤》; the English cases, party turn-taking, scoring, and code in this repository were newly written for this hackathon. AI tools were used to help draft cases, code, and scene artwork, as allowed by the event rules.

## AI host (added 2026-12-21)
Free-text questions are judged by an AI host (`functions/api/judge.js`, Cloudflare Pages Function) that answers only Yes / No / Irrelevant against the hidden solution kept server-side. If the AI is unavailable, the game automatically falls back to the built-in keyword judging. Requires the `ANTDIGITAL_API_KEY` environment variable in Cloudflare Pages (optional `ANTDIGITAL_MODEL`, default `deepseek-v4.1-flash-1214` via AntDigital MaaS).
