# Abhyāsa (अभ्यास)

**Live:** https://pranayvasani.github.io/llm_apps/abhyasa/

A private, offline habit tracker. It's one HTML file plus a service worker, with no build step and no backend. Your data lives in the browser's IndexedDB on your phone.

## Put it on your phone

1. Open https://pranayvasani.github.io/llm_apps/abhyasa/ in Chrome on your phone.
2. Open the ⋮ menu and tap **Add to Home screen**.
3. Open it once while online so it caches. After that it works offline.

## What's in it

- **Habit types:** yes/no, count (8 glasses; each tap adds a step), and timer (start and stop; minutes are logged).
- **Schedules:** every day, chosen weekdays, or N times a week.
- **Heatmaps with partial credit:** a half-done day shows as a smaller square, and rest days are hatched.
- **Rest days:** they don't break a streak.
- **Notes:** add one on any day of any habit, plus a daily mood and a one-line journal entry.
- **Edit past days:** use the week strip or tap any cell in the year heatmap.
- **Routines:** ordered chains you run in a full-screen focus mode.
- **Insights:** 30-day consistency score with its change, perfect days, strongest and weakest weekday, slipping habits, weekday dips, best runs, and which habits go with your better moods.
- **Backup:** JSON backup and restore, CSV export, archive, and undo on every quick action.

## Updating

Edit `index.html`, then bump `V` in `sw.js` (e.g. `abhyasa-v2`) so installed copies pick up the change.

## Native Android

See `NATIVE_PORT.md`.
