# NextUp Release Notes

## v1.5.0 (2026-11-19)

### New
- 3-tab navigation (Schedule, History, and Stats) that adapts between a bottom bar in portrait and a side rail in landscape.
- History tab with an Inactive Archive (set in Clock, restore to schedule, delete, or clean up one-off alarms without losing statistics) and a filterable Event Log (All, Confirmed, Missed).
- Stats tab with 30 Days and All Time views, summary metrics (Confirmed alarms, Routine Reliability, Top Alarm, and Earliest Daily Average split by Weekdays and Weekends), a Day of Week chart, and a Time of Day breakdown.

### Changes & Improvements
- Simplified the Schedule tab to show only active recurring routines, with a quick link to History whenever inactive or one-off alarms exist.

### Fixes
- Corrected weekly and quarterly wake-time statistics so only confirmed alarms count toward wake averages.

## v1.4.6 (2026-10-26)

### Changes & Improvements
- Reduced standby battery usage by eliminating unnecessary background wakeups, screen-off redraws, and redundant system updates.

## v1.4.5 (2026-10-25)

### Fixes
- Fixed home screen widgets occasionally freezing while keeping screen-off battery impact near zero.
- Prevented recurring wakeups while the screen is off and refreshed widgets immediately when the screen turns on.

## v1.4.4 (2026-10-13)

### New
- Grouped repeating routines by alarm time with readable day labels (Every day, Weekdays, Weekend, or individual days).
- Added 7-day routine learning controls (Lock Current Reference, Restart Learning Period, and Reset All Alarms & Data).

### Changes & Improvements
- Refined countdown formatting for cleaner readability.

### Fixes
- Fixed status bar countdown icon refresh reliability.
- Updated the persistent notification immediately when an alarm changes.
- Fixed routine learning progress calculation based on recorded alarm days.

## v1.3.4 (2026-10-09)

### Changes & Improvements
- Improved readability of multi-digit countdowns in the status bar icon using larger digits and a compact superscript unit.

## v1.3.3 (2026-10-08)

### Changes & Improvements
- Enlarged the status bar countdown badge and refined home screen widget layouts for better legibility across widget sizes.

## v1.2.0 (2026-10-08)

### New
- Scrollable upcoming routine list inside expanded home screen widgets that automatically adapts to available space.
- Left and Center widget alignment toggle available both in the widget header and in a new dedicated Settings screen.

### Changes & Improvements
- Switched the ongoing notification countdown to Android's native system timer to eliminate background battery drain.

### Fixes
- Fixed tall widget layout crashes and separated tap zones inside widgets.
- Prevented creating duplicate alarms in the Clock app.
- Stabilized the widget alignment toggle against double taps and state resets.

## v1.1.0 (2026-10-07)

### New
- Passive weekly alarm learning engine with local history and routine statistics storage.
- Persistent countdown notification with status bar indicator and a quick Dismiss Next action.
- 2-column landscape app layout, initial widget alignment option, and delete confirmation prompt.

## v1.0.0 (2026-10-03)

### New
- Initial release of NextUp featuring live nearest-alarm countdowns with smart duration formatting, responsive Material You home screen widgets, and quick Clock app shortcuts.
