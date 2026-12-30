# Lab steps

These steps are the same on Windows and Mac.

Open the `pm-workspace` folder in VS Code (**File > Open Folder**, or **File > Open** on a Mac). Do not open the folder above it.
Open Copilot Chat and choose **Agent**.
Type `/` to see the skills. When Copilot asks to run a copy command, check it and click **Allow**.
On a Mac, if the system asks whether VS Code may open files in a folder, click **Allow** or **OK**.

Skills that start with `/365-` play the part of Microsoft 365. They bring information into this workspace.

## Lab 1. Setup
1. Run `/365-company-info`.
2. Run `/build-context`. Read `context.md`.
3. Open `.github/copilot-instructions.md`. Read the three team rules, replace rule 4 with your own rule, and save.
4. Start a new chat and ask: **"What completion target should we set?"**
5. Copilot should give you options, not choose for you. If it chooses, make your rules clearer.

## Lab 2. Investigate
**What do people say?**
1. Run `/365-emails lab 2`, then `/365-meetings`.
2. Run `/build-context` again.
3. Choose one email in `from-365/originals/`. Compare it with the summary. Is anything missing or changed?

**Where do we lose customers?**

4. Run `/365-funnel-data`, then `/split-metric`.
5. Check the Android completion rate yourself, with the calculation at the end of `funnel-split.md`.

**Why?**

6. Run `/365-support-tickets`, then `/365-crash-report`, then `/cluster-signals`.
7. Check two quotes against the tickets.

**Your decision: what is the main problem?**

8. Write it in the chat in one sentence, with two pieces of evidence. Then run `/end-session`.

## Lab 3. Decide
1. Run `/365-emails lab 3`.
2. Send this prompt: **"Create decisions.md from templates/decisions-template.md. Fill in section 1 only, for the three items in Engineering's email. Use facts from our files. Leave sections 2 to 5 empty."**
3. Decide. Replace every `...` in this prompt with your own answer, and send it:

   ```text
   Update decisions.md with my decisions. Use my words. Do not add other decisions, and do not change section 1 or section 5.

   Section 2, impact-effort matrix. Use "None" for an empty box.
   - Quick win: ...
   - Big bet: ...
   - Fill-in: ...
   - Money pit: ...

   Section 3, what we decided. Choose: Do now, Main bet, Later, or Reject for this goal.
   - Fix the crash: ... Why: ...
   - Automatic code entry, and keep the chosen plan: ... Why: ...
   - Upsell banner: ... Why: ...

   Section 4, the main bet:
   - We believe that: ...
   - Because: ...
   - We will know it worked when: ...
   - The strongest evidence against it: leave this empty for now.
   ```

4. Send this prompt: **"Read sections 2 to 4 of decisions.md. Show me the strongest evidence against my decisions. Do not change the file."**
5. Change your decisions, or keep them. Add the strongest argument to the last line of section 4.
6. Write a two-sentence answer to Marketing at the end of section 3. Then run `/end-session`.

## Lab 4. Draft the PRD
1. Run `/365-emails lab 4`.
2. Run `/draft-prd`.
3. Read sections 2, 4, 5 and 7 of `prd.md`. Correct anything that is wrong.
4. Decide every `[PM TO DECIDE]` in sections 4 and 5: the target, the date, what must not get worse, and what we will not do. Replace every `...` and send this prompt:

   ```text
   Update prd.md with my decisions. Use my words. Change only sections 4 and 5, and remove the questions they answer from section 12. Leave every other [PM TO DECIDE] as it is.
   - Target for all platforms: ... By when: ... Owner: ...
   - Target for Android: ... By when: ... Owner: ...
   - What must not get worse, and the limit: ... Owner: ...
   - Later: ...
   - Non-goals: ...
   - If time runs out, we cut: ...
   ```

5. Leave the other open decisions for Lab 5: what the customer sees when something fails, the rollout and the rollback. Run `/end-session`.

## Lab 5. Critique
1. Run `/critique-prd`. Read parts C, D and E of `prd-review.md`.
2. Which teams should we have asked? Run `/365-emails lab 5` to get their replies.
3. The two teams want different things. Replace every `...` and send this prompt. Add more lines if you need them:

   ```text
   Write these decisions in section 5 of decisions.md. Use my words, one row for each. Do not add other decisions, and do not change the other sections.
   1. How do we meet Security's condition? ... Asked: ...
   2. How do we answer Customer Support's concern? ... Asked: ...
   3. What if the code does not fill in, or never arrives? ... Asked: ...
   4. How do we measure calls to Customer Support? ... Asked: ...
   5. What are the rollout steps, and when do we continue? ... Asked: ...
   6. When do we roll back, and who decides? ... Asked: ...
   ```

4. Run `/revise-prd`. Check that each decision was applied exactly as you wrote it.
   Read the `[ASSUMPTION]` items. Accept them and remove the mark, or change them.
   If a question can wait, keep it in section 12 with an owner and a date.
5. Swap with a partner. Ask: What is the problem and the evidence? What will you not build? How will you know it worked? What did you change in the AI's draft?
6. Decide if the PRD is ready. "Not yet, because…" is also a good answer. If it is ready, check the boxes under "PM approval" yourself. Run `/end-session`.
