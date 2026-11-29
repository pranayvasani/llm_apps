# Abhyāsa: native Android port plan

Hand this file to Claude Code in a fresh repo. The web app (`index.html`) is the reference implementation: behaviour, maths and copy should match it unless this plan says otherwise.

## Why go native

The PWA covers tracking, routines and insights. Three things need native Android:

1. **Reminders that fire with the app closed.** Use `AlarmManager.setExactAndAllowWhileIdle` (Water Log already explored this). Allow one or more reminder times per habit, plus an optional "evening sweep" for anything still undone.
2. **Home-screen widgets.** Add a Glance widget showing today's rings, with one-tap check-off, and a second widget with one habit's heatmap.
3. **Guaranteed storage.** Room on device, so the browser can never clear your data.

## Stack

- Kotlin, Jetpack Compose with Material 3. Restyle it to the Abhyāsa palette; don't use the default Material look.
- Room for storage, DataStore for settings, Hilt for dependency injection.
- Glance for widgets, WorkManager for the daily backup, AlarmManager for reminders.
- minSdk 26, targetSdk latest.

## Data model (mirror the PWA's backup JSON so you can import from it)

```
Habit(id, name, icon, color, type[check|count|timer], target, unit, step,
      schedKind[daily|days|weekly], schedDays:Set<DayOfWeek>, perWeek, start:LocalDate, archived, sortOrder,
      reminders: List<LocalTime>)            // new in native
Entry(habitId, date:LocalDate, value:Double, skip:Boolean, note:String?)   // PK (habitId, date)
Day(date, mood:Int?, note:String?)
Routine(id, name, habitIds:List<String>)
RunningTimer(habitId, date, startedAt:Instant)   // single row
```

**Import compatibility.** The PWA backup has this shape: `{v, habits[], log{habitId:{ 'YYYY-MM-DD': {v, skip?, note?}}}, days{date:{mood,note}}, routines[{id,name,ids[]}], timer}`. Build "Import from Abhyāsa web" first, so your history comes across on day one.

## Maths to port exactly (see `streaks`, `rate`, `byWeekday` and `dayFrac` in index.html)

- `frac` = 1 for a ticked check habit; for count and timer habits, `min(1, value/target)`. A day is done when `frac >= 1`.
- **Daily and some-days streaks** skip days that aren't scheduled. A rest day neither adds to nor breaks the streak. If today is still unfinished, counting starts from yesterday.
- **Weekly (N times a week) streaks** count Monday-start weeks where done plus rest days ≥ N. The current week counts once its quota is met, and never breaks the streak while it's still in progress.
- **Rate** averages `frac` over scheduled, non-rest days, so partial credit counts partially. An unfinished today is excluded. For weekly habits, each week scores `min(1, done/(N - rest days))` and the unfinished current week is excluded.
- **Insights:**
  - Slipping: the 14-day rate is at least 20 points below the rate for the 28 days before it.
  - Weekday dips: 35 points or more between your best and worst weekday, for non-weekly habits only.
  - Best-run alerts.
  - Mood link: at least 5 done days and 3 not-done days that both have a mood, and a difference of at least 0.3.

## Screens

1. **Today:** week strip with mini rings, the day ring, the mood row, a day note, and habit rows with ring buttons. Tapping a ring does the quick action. Long-pressing a ring, or tapping the row, opens the log sheet.
2. **Habits:** cards with a 20-week heatmap. Partial days draw as a smaller, fainter inner square; rest days are hatched. Each card opens a detail screen: a year heatmap you can tap per day, stats, a weekday bar chart, a 12-week trend and notes.
3. **Routines:** a list, an editor with ordered steps, and a full-screen focus run (check auto-advances; Rest today; Next).
4. **Insights:** as in the PWA.
5. **Settings:** backup and restore (Storage Access Framework), CSV export, archived habits, and reminder defaults.

## Native-only extras (in priority order)

1. Per-habit reminders, with Done and Snooze actions on the notification. Done writes the entry without opening the app.
2. A Today widget (4×2) with tappable rings, and a Heatmap widget (4×1).
3. The timer as a foreground-service notification with a live chronometer, so it survives the app being swiped away.
4. A daily automatic backup to a folder you choose, keeping the last 14.
5. Quick Settings tile: "Log water +1", configurable to any count habit.
6. Optional Health Connect read for steps or water, auto-filling a count habit. Ask for permission first, and never write.

## Acceptance checks

- Import a PWA backup, and every streak, rate and insight matches the web app for the same date.
- A reminder fires at the set time after a reboot (re-register on `BOOT_COMPLETED`).
- Checking a habit off from the widget updates the app, and the reverse.
- Airplane mode: everything works.
