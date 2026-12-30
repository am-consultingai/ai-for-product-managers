---
name: critique-prd
description: Review prd.md as a critic. Finds gaps and says which team can answer. Use in Lab 5. Does not change the PRD.
---
1. Read `prd.md`, `decisions.md`, `context.md` and the summaries in `from-365/`.
2. Create `prd-review.md` with:
   - **Part A, Can QA test it?** For each acceptance criterion, write "testable" or the question QA would ask.
   - **Part B, Scores.** From 1 (poor) to 5 (strong), with a one-line reason: facts are correct, complete, possible to build, nothing invented.
   - **Part C, What could go wrong?** Look at three things: a customer who cannot finish, a person who misuses the feature, and a team that gets extra work.
   Also check that the numbers fit together: if we reach every rollout limit, do we also reach the target?
   - **Part D, Who have we not asked?** List each team that this change affects and that has not commented on this solution. A team that only sent data or complaints has not commented yet. Write one question for each team, including who owns customer safety and who answers customers.
   - **Part E, Questions for the PM.** At most seven, numbered, most important first.
3. Report problems only. Do not answer the questions, suggest numbers or change `prd.md`.
4. If `prd-review.md` already exists, replace it, and start with one line: what is better than in the last review.

Write short, plain statements. Do not put file names inside sentences or tables. List the files you used once, in a "Sources" section at the end.
