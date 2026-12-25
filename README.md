# Dorm Night Tales 🌙

A pass-and-play campus mystery party game: **one phone, 2–4 friends**, ask only yes/no questions to crack what really happened in the dorm.

Built for **Cosmo Hacks 2026** (College/University, solo) — theme: Tech for Student & Community Life.

**Play it: https://dormnighttales.xyz** (mirror: https://dorm-night-tales.pages.dev/)

## How to play

1. Pick a case and a mode (Party 2–4 players, Solo, or Host).
2. Tap a question chip or type your own yes/no question (English or Chinese — mixed questions work too).
3. You only get **Yes / No / Irrelevant**. Golden answers are key clues.
4. Find all key clues, then reveal the truth and check the scoreboard. Each hint adds +2 counted questions; the counted total (actual questions + hint penalties) determines your stars.

## What's inside

- **20 cases**: 19 main English campus cases — including 3 Spooky cases (Washroom, Corridor, Empty Bunk) — plus 1 hidden Observatory case
- Cinematic night-campus scene artwork for every case, with subtle animated atmosphere (rain, snow, dust, starlight)
- 3D lighting pass: extruded foil hero title, pointer-tracked spotlight and aurora, floating glass case dossiers with depth tilt, rim-lit scene frames and screen-blended light sweeps
- Start-screen v13: oversized extruded title, a 20-case dossier badge, unified navy surfaces, and deeper cover lift on tilt
- Interaction v14: pointer-down feedback on every button, a painted first-load case-grid skeleton, per-cover skeletons that retire only after decode, and caption rails below every cover so artwork never carries text
- Mobile-first controls: utility bar keeps only language/sound, tagline and responsive kicker live in the hero, and the moon stays fully visible on small screens
- Touch depth: scroll-driven scene parallax plus a light press-tilt/glow on case cards, disabled under `prefers-reduced-motion`
- Embedded display typography: a compact Fraunces subset (SIL OFL; see `Fraunces-OFL.txt`) keeps English headings consistent across Android/iOS, with Chinese falling back to Songti/Noto Serif
- Daily Case with streaks, case filters (Random / All / Unsolved / Spooky / difficulty), and case file labels (CASE 01 · 23:15 · Downpour)
- Fair judging guards: negated or opposite-meaning questions never inherit a wrong Yes/No
- Settlement debrief with key-clue review, red-herring count, Top Detective MVP, best-star records, and a CASE CLOSED stamp
- Per-location Web Audio ambience (rain, library hum, piano room, corridor pipe, observatory wind, and more) with crossfades; all SFX are synthesized in-browser, no audio assets
- Installable app icons + web app manifest for Add to Home Screen
- Condensed case previews, a foldable trophy shelf, and in-game tools that stay pinned while the case scrolls
- Achievements (including 👻 After Midnight for the Spooky cases), host mode, English/Chinese toggle, share poster with QR code, and a `?demo=1` demo mode that never touches your save
- Free-text judge hardening: typed questions are always logged verbatim, AI/keyword mappings are guarded against wrong key credit, equivalent paraphrases count the same key clue, and a local evidence layer answers field-note details (for example the single pair of wet footprints) without changing the `/api/judge` Bailian interface
- Hint accounting: each hint adds +2 counted questions, and the HUD, hint toast, star labels, debrief and best record separate actual questions from the counted total (which still drives stars)

## Run it

Open `index.html` in any browser. No build step, no dependencies, works offline after load.

## Tech

Single-file HTML/CSS/JavaScript (plus PWA icon/manifest assets and the OFL font license). The display font is a ~23KB Fraunces subset embedded as WOFF2. Keyword-matched free-text judging with synonym expansion, negation/direction/agent guards, guarded AI key mapping, and an inline local evidence layer for case details, local progress with save migration, Canvas share poster, lightweight UI designed for one shared phone. Sound is on by default; browsers start the Web Audio ambience after the first tap, and the speaker button mutes it.

## Disclosure

This project is a new English party-game build created during Cosmo Hacks 2026 (from 2026-12-20). It is inspired by the author's earlier Chinese campus lateral-thinking game 《宿舍夜话：校园海龟汤》; the English cases, party turn-taking, scoring, and code in this repository were newly written for this hackathon. AI tools were used to help draft cases, code, and scene artwork, as allowed by the event rules.

## AI host (added 2026-12-21)
Free-text questions are judged by an AI host (`functions/api/judge.js`, Cloudflare Pages Function) that answers only Yes / No / Irrelevant against the hidden solution and maps paraphrased questions to the case's key clues when they match. Repeated questions do not consume another question. If the AI is unavailable, the game automatically falls back to the built-in keyword judging. Requires the `DASHSCOPE_API_KEY` environment variable in Cloudflare Pages (optional `DASHSCOPE_MODEL`, default `deepseek-v4.1-flash` via Alibaba Bailian).
