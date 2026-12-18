# Study tracker

A personal tracker for my winter break (19 Dec 2026 – 3 Jan 2027) and, later, 6th semester. Backend + AI learning, DSA, gym and contests in one page that works on phone and laptop.

## What it does
- **Today**: the day's timeline drawn as a metro line (internship, gym morning/evening, study blocks, family time), with the current block highlighted. Toggles for full/minimum day, gym and internship rebuild the timeline.
- **Tasks**: the planned tasks for each day, plus your own.
- **Hours**: log backend/AI, DSA and SQL/notes time with buttons or a focus timer, against the day's targets.
- **Counters**: DSA problems solved, gym done, contest given.
- **Daily log**: what I learned, where I'm stuck, tomorrow's first task.
- **Plan**: every day of the break as a station on one route, with progress.
- **Stats**: hours per day, streak (days with 2 h+), tasks done, gym sessions, contests.
- **To-do**: a general list.

## How it runs
One self-contained `index.html` (no build step). Hosted as a Claude artifact, where it syncs data through the artifact's database, so phone and laptop see the same data.

Opened anywhere else (e.g. GitHub Pages or a local file), it falls back to `localStorage`, so data stays in that browser.

## Editing the plan
The plan lives in the `PLAN` array near the top of the script. The daily timeline comes from the `blocks()` function.
