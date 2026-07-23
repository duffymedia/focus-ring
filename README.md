# Focus Ring

A minimalist Pomodoro timer with an animated progress ring, a gentle chime, and
local streak tracking. No build step, no backend, no account — one HTML file.

## What it does

- **Focus / Break modes** — 25-minute focus sessions and 5-minute breaks, toggled at the top.
- **Animated ring** — the SVG ring drains smoothly as time counts down (green for focus, blue for break).
- **Auto-switching** — a completed focus session rolls into a break automatically, and vice-versa.
- **Chime** — a soft two-note tone plays when a session ends (Web Audio, no files).
- **Stats** — sessions today, an all-time count, and a **day streak** that increments once per
  day you complete at least one focus session (resets if you skip a day). Stored in
  `localStorage` under the key `focusRingStats`, so it stays on your machine.
- **Light & dark** — follows your system color scheme.

## Run it

Just open the file in a browser:

```bash
open ~/projects/focus-ring/index.html
```

Or serve it locally (needed if a browser blocks `file://` audio/JS):

```bash
cd ~/projects/focus-ring && python3 -m http.server 8934
```

Then visit http://localhost:8934/index.html

## Files

- `index.html` — the whole app (HTML + CSS + JS inline).

## Ideas to extend

- Adjustable durations (custom focus/break lengths).
- A row of dots showing sessions completed in the current cycle.
- Desktop notifications when a session ends.
- A weekly heatmap built from the stored `dayCounts`.
