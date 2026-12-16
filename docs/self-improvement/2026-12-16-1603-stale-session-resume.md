# 2026-12-16 16:03 JST — stale planned session resume prompt

Space: トレーニング (`zi-zhong-toreninguji-lu-zai-xian-11`)

Signal: a planned session dated 2026-12-07 was still open on
2026-12-16 (9 days) with no explicit resume/discard choice
(eval stretch ST-5 failing).

Change: when the planned/active session date is before today, show a
neutral banner at the top naming the date, elapsed days, menu title
and exercise count, with three choices:
- 今日の分として使う — move the session to today, preserving
  exercises, logged sets and notes (new `resumesessiontoday` action;
  completed sessions and days that already have a session are refused)
- 破棄して作り直す — existing delete flow behind a confirmation
- このまま見る — dismiss for this view only
No banner for today's or completed sessions. No guilt/debt framing.
English strings included for the ja/en toggle.

Sources:
- https://ui-patterns.com/patterns/ResumePrompt
- https://screensdesign.com/articles/workout-tracker-app-design-examples/

Checks: eval core 29/29 before; after-edit getstate ok, sessions and
completed counts unchanged by the edit itself. Review date 2026-12-23.
Rollback: revert the space version; revert this PR for the record.
No personal records in this repo.
