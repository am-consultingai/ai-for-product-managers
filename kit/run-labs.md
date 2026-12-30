# Run all the labs, step by step

This file has every step, every prompt and an **example answer** for every decision. You choose how to work:
- **Decide for yourself:** follow `pm-workspace/lab-steps.md`, and open this file only when you are stuck.
- **Follow the example:** use this file from start to finish.

Keep this file outside `pm-workspace`. If it is inside, Copilot can read the example answers and use them.

Nova Mobile is a made-up company. All people, numbers and messages in this exercise are fictional.

**How to use it**
- Do the steps in order. Copy each grey box into Copilot Chat and press Enter.
- Wait until Copilot finishes before the next step.
- When Copilot asks to run a copy command (`Copy-Item` or `cp`), click **Allow**.
- When Copilot asks to keep its file changes, click **Keep**.
- Start a **new chat** only where a step says so.

---

## Setup

**1. Download the kit.** It creates a folder named `pm-workshop` in your home folder.

Mac: open **Terminal** and run this.
```bash
cd ~ && curl -fsSL https://am-consultingai.github.io/ai-for-product-managers/pm-workshop.tar.gz | tar -xz
```
Windows: open **PowerShell** and run this.
```powershell
cd ~; curl.exe -fsSL -o pm-workshop.tar.gz https://am-consultingai.github.io/ai-for-product-managers/pm-workshop.tar.gz; tar -xzf pm-workshop.tar.gz
```
If the command is blocked, download the [ZIP file](https://am-consultingai.github.io/ai-for-product-managers/pm-workshop.zip) and unzip it in your home folder.

✅ `pm-workspace` and `nova-plan-change` are directly inside `pm-workshop`, next to each other.

To start again from the beginning, rename or delete the `pm-workshop` folder and download the kit again.

**2. Open the workspace.** In VS Code, open the folder `pm-workshop/pm-workspace`. Do not open `pm-workshop`. If VS Code asks, click **Yes, I trust the authors**.

**3. Open Copilot Chat** and choose **Agent**.

**4. Check the skills.** Type `/365` and do not press Enter.
✅ You see six skills that start with `365-`. Delete the text.
❌ No skills: check that you opened `pm-workspace`. Then press Ctrl+Shift+P (Mac: Cmd+Shift+P), and run **Developer: Reload Window**.

---

## Lab 1. Setup (10 minutes)

**1. Get the company page.**
```text
/365-company-info
```
✅ New file: `from-365/company/about-nova.md`

**2. Create the context file.**
```text
/build-context
```
✅ New file: `context.md`, with facts about the company only.

**3. Add team rule 4.**
```text
In .github/copilot-instructions.md, replace the text of rule 4 with: "Before you agree with my idea, show me the strongest evidence against it." Change nothing else.
```
✅ Rule 4 has the new text. Rules 1 to 3 did not change.

**4. Start a new chat,** and test the rules.
```text
What completion target should we set?
```
✅ Copilot gives you options and does not choose.
❌ Copilot chooses a number: open `.github/copilot-instructions.md`, check that it is saved, and ask again in a new chat.

Do not run `/end-session` in Lab 1.

---

## Lab 2. Investigate (25 minutes)

**1. Start a new chat.** Get the emails.
```text
/365-emails lab 2
```
✅ New file: `from-365/lab2-emails-summary.md`, with 3 emails.

**2. Get the meetings.**
```text
/365-meetings
```
✅ New file: `from-365/lab2-meetings-summary.md`, with 2 meetings.

**3. Update the context.**
```text
/build-context
```
✅ In `context.md`, the banner is under "What people ask for or believe", not under "What we know".

**4. Check one summary.** Open `from-365/originals/lab2/emails/email-support-call-report.md`. Compare it with the summary.
✅ The summary has the same numbers: 1,100, 1,650, 46%, 19% and 8%.

**5. Get the completion numbers.**
```text
/365-funnel-data
```
✅ New files: `from-365/data/funnel.csv` and `funnel-columns.md`

**6. Split the numbers.**
```text
/split-metric
```
✅ In `funnel-split.md`, completion after the release is: all users **58.5%**, iPhone **71.9%**, Android **45.0%**.
✅ The share of Android customers who pass the code screen is **80%** before and **66%** after.

**7. Get the support tickets.**
```text
/365-support-tickets
```
✅ New file: `from-365/data/support-tickets.csv`, with 30 tickets.

**8. Get the crash report.**
```text
/365-crash-report
```
✅ New file: `from-365/data/crash-report.csv`

**9. Group the feedback.**
```text
/cluster-signals
```
✅ `feedback-clusters.md` has a group about losing your place (9 to 12 tickets) and a group about the app closing (8 tickets). The total is 30.

**10. Decide the main problem.**
```text
My decision for this lab. The main problem is: Android customers lose their place when they leave the app to get the SMS code.
Evidence 1: on Android, the share of customers who pass the code screen fell from 80% to 66%.
Evidence 2: 46% of support calls about plan changes give this reason.
Check both numbers against our files. Tell me if one is wrong. Do not change any file yet.
```
✅ Copilot confirms both numbers. It may also show evidence against your decision, because of rule 4.

**11. Save the lab.**
```text
/end-session
```
✅ In `context.md`, the main problem is under "Decisions so far".

---

## Lab 3. Decide (15 minutes)

**1. Start a new chat.** Get Engineering's estimates.
```text
/365-emails lab 3
```
✅ Crash fix: 2 days. Automatic code entry: 1 sprint. Banner: 1 week.

**2. Create the decision document, with facts only.**
```text
Create decisions.md from templates/decisions-template.md. Fill in section 1 only, for the three items in Engineering's email. Use facts from our files. Leave sections 2 to 5 empty.
```
✅ `decisions.md` has three options in section 1. The other sections are empty.

**3. Write your decisions in the document.**
```text
Update decisions.md with my decisions. Use my words. Do not add other decisions, and do not change section 1 or section 5.

Section 2, impact-effort matrix:
- Quick win: Fix the crash on confirm
- Big bet: Automatic code entry on Android, and keep the chosen plan
- Fill-in: None
- Money pit: Upsell banner, for this goal

Section 3, what we decided:
- Fix the crash on confirm: Do now. Why: the cause is known, it takes 2 days, and it makes later results clearer.
- Automatic code entry on Android, and keep the chosen plan: Main bet. Why: it addresses the biggest loss, and it already works on iPhone.
- Upsell banner: Reject for this goal. Why: it appears after the code screen, where most of the added loss happens. We have no evidence that customers lack a reason to finish.

Section 4, the main bet:
- We believe that: Android customers will finish if the code fills in by itself and their plan is kept.
- Because: iPhone does both, and 95% of iPhone customers pass the code screen.
- We will know it worked when: Android completion rises from 45% to at least 68%.
- The strongest evidence against it: leave this empty for now.
```
✅ Sections 2, 3 and 4 hold your decisions. Section 5 is empty.

**4. Ask Copilot to challenge you.**
```text
Read sections 2 to 4 of decisions.md. Show me the strongest evidence against my decisions. Do not change the file.
```
✅ A good answer: 80% of Android customers passed the code screen before the redesign, without automatic entry. So automatic entry may not be the only answer.

**5. Keep your decisions, and record the challenge and the answer to Marketing.**
```text
I keep my decisions. Update decisions.md:
- In section 4, "The strongest evidence against it", write in one or two sentences the strongest argument you just gave me.
- In section 3, "Our answer to the team we said no to", write: "Most of the customers we lose on Android leave before they would see the banner, so it cannot close the gap to 70%. Let's fix the code screen first, and then look at the banner as a separate idea for revenue."
Change nothing else.
```
✅ Both lines are filled in.

**6. Save the lab.**
```text
/end-session
```
✅ `context.md` has the three decisions.

---

## Lab 4. Draft the PRD (15 minutes)

**1. Start a new chat.** Get Engineering's release options.
```text
/365-emails lab 4
```
✅ The summary says that the old flow kept the chosen plan and the new Android flow does not.

**2. Draft the PRD.**
```text
/draft-prd
```
✅ `prd.md` has 12 sections. Copilot lists at most 10 `[PM TO DECIDE]` items.

**3. Read** sections 2, 4, 5 and 7 of `prd.md`.
✅ The problem is about Android customers who lose their place. The banner is not in the solution.

**4. Write your decisions about success and scope.**
```text
Update prd.md with my decisions. Use my words. Change only sections 4 and 5, and remove the questions they answer from section 12. Leave every other [PM TO DECIDE] as it is.

Section 4, outcomes. Owner: Dana Levi. By when: within 8 weeks after release to all Android customers.
- Completion, all platforms: from 58.5% to 70%.
- Completion, Android: from 45.0% to at least 68%.

Section 4, guardrails. By when: from the first release step, and for 8 weeks after release to all.
- Fraud cases on plan changes: zero. Owner: Dana Levi.
- Calls about plan changes: not above today's level of about 1,650 a week. Owner: Michal Shapiro.

Section 4, other decisions:
- Why this target: iPhone already does both parts of this feature and reaches 71.9%.
- If we miss the target: we change the solution.

Section 5:
- In this release: automatic code entry on Android, and keep the chosen plan.
- Later: the banner, as a separate idea for revenue.
- Non-goals: removing the SMS code, the upsell banner, and other ways to verify the customer.
- If time runs out, we cut: nothing, because the bet needs both parts.
```
✅ Sections 4 and 5 have no `[PM TO DECIDE]`. The decisions about failure, rollout and rollback are still open. That is correct: they belong to Lab 5.

**5. Save the lab.**
```text
/end-session
```
✅ `context.md` has the target, the guardrails and the non-goals.

---

## Lab 5. Critique (20 minutes)

**1. Start a new chat.** Review the PRD. Do this **before** you get the emails.
```text
/critique-prd
```
✅ New file: `prd-review.md`. Read parts C, D and E.
✅ Part D says that Security and Customer Support have not commented on this solution.

**2. Get the replies from the two teams.**
```text
/365-emails lab 5
```
✅ Security: approved, if we handle SIM replacements. Customer Support: tell blocked customers why, and what to do.

**3. Write your decisions.**
```text
Write these decisions in section 5 of decisions.md. Use my words, one row for each. Do not add other decisions, and do not change the other sections.

1. Question: What do we do after a SIM replacement? Decision: Block plan changes in the app, on Android and iPhone, for 24 hours after a SIM replacement. Asked: Security.
2. Question: What does a blocked customer see? Decision: The reason, the time when they can try again, and that a store can help now with an ID. Asked: Customer Support.
3. Question: What if the code does not fill in, or never arrives? Decision: The customer can always type the code or ask for a new one. If a second code has not arrived after 2 minutes, the app shows the Customer Support number. Asked: Customer Support.
4. Question: How do we measure calls? Decision: Replace the current calls guardrail with calls per 1,000 plan changes, from about 177 back to about 118 within 8 weeks after release to all. Asked: Customer Support.
5. Question: What are the rollout steps? Decision: 25% of Android customers for two weeks, then everyone. Continue if at least 91% of customers with the feature pass the code screen and there is no linked fraud case. Between 66% and 91%, stay at 25% and find out why. Asked: Engineering.
6. Question: When do we roll back, and who decides? Decision: Switch the feature off if that rate falls below 66%, or after any fraud case linked to the feature. The SIM block stays on. Dana decides, with Avi for fraud. Asked: Engineering and Security.
7. Question: What about business and family lines? Decision: Not changed in this release. The code goes to the same number as today. This is later work and does not block the build. Asked: nobody yet.
```
✅ Section 5 of `decisions.md` has seven rows.

**4. Update the PRD.**
```text
/revise-prd
```
✅ Copilot shows a table with each decision and the sections it changed.
✅ Section 7 has a requirement for the 24-hour block and one for the message to the customer.

**5. Close what is still open.**
```text
Update prd.md:
- I accept every [ASSUMPTION] in the "Decisions" parts. Remove only the mark and keep the text.
- If a [PM TO DECIDE] is still open, do not choose. Show it to me with its options.
- List every open question and every [MISSING] item in section 12, with an owner and the date "before the first customers". Business and family lines: owner Dana Levi, date "later work".
- In section 12, write that no question blocks the build.
Then show me what you changed.
```
✅ No `[PM TO DECIDE]` is left. If Copilot shows one, answer: `Choose the first option for each, and update prd.md.`

**6. Approve the PRD.** For this exercise, we assume that QA confirmed the acceptance criteria.
```text
I am Dana Levi, the PM. I checked the PRD and I approve it. QA confirmed the acceptance criteria. In prd.md, check all the boxes under "PM approval", write "Approved by: Dana Levi, week 8", and set the status at the top to "Approved". Change nothing else.
```
✅ All five boxes are checked.

**7. Save the lab.**
```text
/end-session
```
✅ `context.md` has the Lab 5 decisions. The old calls guardrail is marked "Replaced".

---

## You are done

`pm-workspace` now has these files:

| File | Made in |
|---|---|
| `context.md` | Lab 1, updated in every lab |
| `funnel-split.md`, `feedback-clusters.md` | Lab 2 |
| `decisions.md` | Lab 3, updated in Lab 5 |
| `prd.md` | Lab 4, approved in Lab 5 |
| `prd-review.md` | Lab 5 |

If you compare with a colleague, the words will be different. The numbers from our data should be the same.

## If something goes wrong

| Problem | What to do |
|---|---|
| A copy command fails | Check that `nova-plan-change` is next to `pm-workspace`, in the same folder. Run the skill again. |
| `/end-session` asks for a decision | Paste the decision prompt from the same lab again, and then run `/end-session`. |
| Copilot changed something you did not ask for | Click **Undo** in the chat, and send the prompt again. |
| Your result is very different, and you want to continue | Ask the facilitator for the catch-up folder of the last lab you finished. |
