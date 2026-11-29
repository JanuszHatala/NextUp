# Engineering Changelog

For plain-language user release notes, see [RELEASE_NOTES.md](../../RELEASE_NOTES.md).

## [Unreleased]
- **CI & Rules:** Added GitHub Actions storage cleanup workflow (`.github/workflows/cleanup-storage.yml`), reduced CI artifact retention, and added local-first workflow rules to `.agents/rules/git-workflow.md` (`#18`, 2026-11-29).
- **Knowledge Base & Release Notes:** Added root [RELEASE_NOTES.md](../../RELEASE_NOTES.md) and aligned `docs/kb/` and `.agents/rules/` to enforce version-release documentation sync (`ADR-007`).

## [1.5.0] - 2026-11-19 (Build 18)
- **UI & Navigation:** Added 3-tab top-level navigation (`Schedule`, `History`, `Stats`) using Material 3 `NavigationBar` (portrait) and `NavigationRail` (landscape), plus `HistoryScreen` (`Inactive Archive` and filterable `Event Log`) and `StatsScreen` (`AlarmStatsCalculator` KPIs, `Canvas` Day-of-Week bar chart, Time-of-Day breakdown) (`#16`, `ADR-005`, `ADR-006`).
- **Schedule:** Decluttered `WeeklyScheduleSection` to show only active recurring routines with a compact footer link to `History` when archived items exist (`#16`, `ADR-005`).
- **Database:** Upgraded SQLite schema to v2 with descending index `idx_events_scheduled` on `alarm_events(scheduled_epoch_millis DESC)` and fixed missing `WHERE` filters for `WEEKLY`/`QUARTERLY` rows and `CONFIRMED_SEEN` wake-time aggregations in `AlarmDatabaseManager.computeAndUpsertStatsForPeriod` (`#16`, `ADR-002`).
- **Knowledge Base:** Initialized `docs/kb/` and `.agents/rules/knowledge-base.md` (`#16`, `#17`, `ADR-007`).

## [1.4.6] - 2026-10-26 (Build 17)
- **Performance & Battery:** Eliminated `NotificationManager` wakelocks, screen-off UI re-renders, and duplicate IPC calls in `AlarmNotificationManager`, `StatusIconGenerator`, `AlarmBroadcastReceiver`, and `AlarmRefreshScheduler` (`#15`, `ADR-001`, `ADR-004`).

## [1.4.5] - 2026-10-25 (Build 16)
- **Widget & Battery:** Decoupled non-wakeup minute refreshes from ring wakeups in `AlarmRefreshScheduler` to prevent frozen widgets (`#13`), eliminated cached wakelocks and recurring screen-off waking alarms, and added `ACTION_SCREEN_ON`/`ACTION_SCREEN_OFF` handling (`#12`, `#14`, `ADR-001`).

## [1.4.4] - 2026-10-13 (Build 15)
- **Routine Grouping & Learning Controls:** Added `GroupedAlarmPattern` (`Every day`, `Weekdays`, `Weekend`, ordered day chips) and 7-day learning controls (`Lock Current Reference`, `Restart Learning Period`, `Reset All Alarms & Data`) (`e97e4f9`).
- **Fixes:** Fixed status bar icon updates, refined `AlarmFormatter` output, updated next-alarm notifications without coroutine blocking (`c0a23da`), and fixed routine learning progress calculation from past recorded alarms and calendar days (`0e47a88`).

## [1.3.4] - 2026-10-09 (Build 10)
- **Status Bar Icon:** Updated `StatusIconGenerator` to render multi-digit countdowns with hero digits and a superscript unit (`#11`).

## [1.3.3] - 2026-10-08 (Build 9)
- **Notification & Widget Layouts:** Enlarged status bar time badge, consolidated widget layouts, and added `NextUpLog` (`#10`).

## [1.2.0] - 2026-10-08 (Build 3)
- **Widget & Settings:** Added scrollable `ListView` routine list via `NextUpWidgetService` (`#8`, `ADR-003`), Left/Center alignment toggle with synchronous `commit()`, 400ms debounce, and `Intent.data` cache invalidation (`#9`, `ADR-003`), plus dedicated `MainActivity` Settings screen (`#5`).
- **Notification & Layout Fixes:** Switched countdown notification to native SystemUI chronometer (`#4`, `ADR-004`), replaced disallowed `<View>` tags with `<ImageView>` (`#6`), and unified dynamic widget sizing (`#7`).

## [1.1.0] - 2026-10-07 (Build 2)
- **Learning Engine & Persistence:** Added passive `AlarmLearningEngine` (`ADR-001`) and native `SQLiteOpenHelper` (`alarm_events`, `alarm_patterns`, `routine_statistics`) (`ADR-002`).
- **Notifications & Layout:** Added persistent notification and status bar badge, landscape 2-column support, duplicate Clock alarm prevention (`#3`), CI workflow (`ci.yml`, `#2`), and `PLAY_STORE_ROADMAP.md`.

## [1.0.0] - 2026-10-03 (Build 1)
- **Initial Release:** Core NextUp Android application, `AlarmFormatter` smart duration formatting, and responsive home screen widgets.
