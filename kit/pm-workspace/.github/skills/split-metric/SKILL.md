---
name: split-metric
description: Split the completion rate by platform, Android version and step. Use in Lab 2, after /365-funnel-data.
---
1. Read `from-365/data/funnel.csv` and `from-365/data/funnel-columns.md`. If they are missing, ask the PM to run /365-funnel-data and stop.
2. Calculate the completion rate (completed ÷ started), before and after, for: all users, iPhone, Android, Android 12–13, and other Android versions. Add up the customer numbers first. Never average percentages.
3. For iPhone, Android, Android 12–13 and other Android versions, calculate the share of customers who pass each step, before and after: price screen (passed_price_screen ÷ started), code screen (passed_code_screen ÷ passed_price_screen), and confirm (completed ÷ passed_code_screen).
4. Create `funnel-split.md` with:
   - Table 1: completion rate by group.
   - Table 2: share of customers who pass each step, by group.
   - "What changed": three short sentences. Say where customers are lost, not why.
   - "Check it yourself": the full calculation for the Android completion rate after the release.
5. Show percentages with one decimal. Round only the final result.

Write short, plain statements. Do not put file names inside sentences or tables. List the files you used once, in a "Sources" section at the end.
