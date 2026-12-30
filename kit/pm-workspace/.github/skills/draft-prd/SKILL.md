---
name: draft-prd
description: Draft the full PRD for the main bet. Use in Lab 4, after decisions.md is complete.
---
1. Read `decisions.md`. If the PM has not written a main bet, ask for it and stop.
2. Read `templates/prd-template.md`, `context.md`, `funnel-split.md`, `feedback-clusters.md` and every summary directly in `from-365/`.
3. Create `prd.md` from the template, for the main bet only. Follow the rules in the comment at the top of the template. Keep all 12 sections, with their "Facts" and "Decisions".
4. Under "Decisions", write only what the PM decided or what a source states as already decided. An estimate, a limit or a recommendation from a team is a fact, not a decision by the PM.
5. When you offer options, check that each one can reach the target. Use `[PM TO DECIDE: the question; option A; option B]` for at most 10 decisions in the whole PRD, and mark each one only once. Choose from these, if the PM has not decided them yet: the target, the date, the guardrails, the non-goals, what the customer sees when something fails, the rollout steps, the limit to continue, the limit to roll back, and who decides.
   For every smaller choice, such as a priority or a risk rating, propose an answer and mark it `[ASSUMPTION: why]`.
   Use `[MISSING: what we need; who may have it]` only for a fact the team needs before it can build. If a field has no information and nobody needs it to build, write "Not relevant" and the reason.
6. Keep the whole PRD under 1,800 words. Write one short sentence per item. Do not repeat a fact in two sections.
7. In section 7, write requirements only for behaviour that follows from the main bet or a stated limit. Each one needs acceptance criteria that QA can test.
8. Leave the boxes under "PM approval" empty.
9. Save `prd.md`. Reply with a numbered list of all the `[PM TO DECIDE]` items, most important first, and the number of `[MISSING]` items.

Write short, plain statements. Do not put file names inside sentences or tables. List the files you used once, in a "Sources" section at the end.
