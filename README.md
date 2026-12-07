# My Planner

The owner's private day planner — a native Android app (Java, no
WebView, no third-party SDKs) built for one person's own use.
Clean by design: **no ads, no premium, no limits, no accounts, no
Firebase, no analytics**. Everything lives in local files on the
phone; the only network use is the optional update check.

- Package: `com.shagor.myplanner`
- Version: 1.0 (versionCode 1), minSdk 26, targetSdk 34
- Signing certificate SHA-256:
  `06cafac1fb794a2ad056c57d45edd3c33d8b04afd7e38c040fbcddff8dc469fe`
- Update feed:
  `https://raw.githubusercontent.com/shagorjahmed1-tech/my-planner/main/update.json`

## Features

- **Tasks** — title, optional note, date, optional time, priority
  (Low / Medium / High, shown as a crafted colour edge on the card),
  a coloured category, done/undone toggle, full editor, delete with
  a 5-second **Undo** bar (plus long-press delete on any card).
- **Subtasks** — a checklist inside each task (add / check / remove);
  the card shows progress like `2/5 subtasks`.
- **Categories** — user-creatable, 10 colours, rename/recolour,
  delete (its tasks fall back to "no category"), filter chips on the
  main screen.
- **Views**
  - **Today** — an honest stats strip, overdue tasks carried at the
    top in their own red-headed block, then today's tasks.
  - **Calendar** — month grid with designed day cells, a coral ring
    on today, dots per day (coral while anything is open, green
    when the day is fully done); tap a day to see its list.
  - **Upcoming** — every open task from today onward, grouped by
    date.
  - **Done** — completed history, grouped by completion day.
- **Recurring tasks** — none / daily / weekly (a chosen weekday;
  picking the weekday moves the date forward to it) / monthly.
  Completing a recurring task keeps the completed occurrence in
  history and creates the next one (subtasks reset). Un-completing
  removes the occurrence that completion spawned, if it is still
  open.
- **Reminders** — a task with a time can ring at that time
  (per-task toggle, on by default); tasks without a time can get a
  **morning reminder at 08:00** via a Settings toggle (off by
  default). AlarmManager with exact alarms where permitted,
  inexact fallback otherwise, rescheduling after reboot
  (`BOOT_COMPLETED`), and the Android 13 notification permission is
  requested only when a reminder is actually set up.
- **Quick add** — the floating coral **+** pill opens the editor
  with the title focused and the date set to today (or the selected
  calendar day): type a name, tap Save — two taps for a simple task.
- **Search** — one search box filters every view (title, note and
  subtasks are searched).
- **Stats** — on Today: "x of y done today" with a progress bar,
  and a streak chip. The streak counts consecutive days (ending
  today once today is fully done, otherwise ending yesterday) that
  had at least one task and **every** task done. A day with no
  tasks breaks the streak; a still-open today neither extends nor
  breaks it. All numbers are computed from the real task data —
  nothing is stored or invented.
- **App Lock** — optional whole-app PIN gate (salted hash), with
  device unlock (biometric / device credential) where available.
- **Bilingual** — full বাংলা + English, every string in both;
  বাংলা is the default. Switch any time in Settings.
- **Updates** — Refresh button, automatic check on launch and when
  returning to the app after 5+ minutes away; the update dialog
  offers both **Update now** (in-app download + install) and the
  **GitHub** release page.

## Recurrence rules (exact)

- **Daily** — next occurrence is the next day.
- **Weekly** — 7 days later; a weekly task always stays on its
  chosen weekday.
- **Monthly** — the same day-of-month next month, clamped to that
  month's length. The clamp does not stick: Jan 31 → Feb 28 → the
  step after that is Mar 31 again, because the step is computed
  from the task's stored day-of-month (31), not from the clamped
  date. Leap years work the same way (Jan 31 2028 → Feb 29 2028).
- **Skip-ahead** — if a recurring task is completed late, the next
  occurrence is stepped forward until it is today or later: a
  freshly spawned occurrence is never born overdue. Completing
  early is unaffected — stepping always starts from the task's own
  date.

## Backup

Settings → **Export backup** writes ONE JSON file
(`my-planner-backup.json`) containing every task and category.
Settings → **Import backup** merges a backup into the current
planner: imported tasks and categories receive fresh ids (category,
series and spawned-next links are remapped), so importing never
overwrites or collides with existing data — importing the same
file twice adds a second copy of everything. A file that is not a
My Planner backup is rejected and nothing is imported.

## Storage layout

Under the app's private files directory (`plannerdata/`):

- `tasks/<id>.json` — one file per task (atomic write via temp +
  rename, so one corrupt file can never take the planner down)
- `categories.json` — all categories
- `meta.json` — id counters

## Honest limits

- Reminders use local alarms only — there is no server and no push;
  if the phone is off at the reminder time, the notification is
  missed (alarms are rescheduled at boot).
- Exact alarms need the Android 12+ exact-alarm permission; the
  app offers the settings page once and otherwise falls back to
  inexact alarms, which can arrive a few minutes late.
- The calendar week starts on Sunday.
- v1.0 has been verified by a clean build, APK signature/badging
  checks and a 71-case JVM test suite over the store, recurrence,
  stats and reminder-planning code. On-device behaviour (reminder
  firing, biometric prompts, file-picker round-trip, update
  install hand-off, visual rendering) has **not** been
  device-verified yet.

## Build & test

```
./build-apk.sh            # -> my-planner-v1.0.apk (no Gradle)
bash tools/test_planner.sh  # JVM tests for the pure-JDK core
```

The build is a manual aapt2 → javac → d8 → zipalign → apksigner
pipeline (`tools/build_apk.py`) using the workspace JDK and Android
SDK, signed with this project's own `debug.keystore`.
