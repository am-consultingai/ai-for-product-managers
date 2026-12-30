# PRD: [feature name]

<!--
HOW TO USE THIS TEMPLATE
AI drafts every section. The PM checks it, changes it and approves it.

Each section has two parts:
- Facts: information to gather. The AI fills these in from the workspace files.
- Decisions: choices the PM owns. The AI fills one in only when the files show that it was already made.

Rules for the AI:
- Use only facts from the workspace files. Do not invent numbers, dates, quotes, names or business rules.
- When a fact is missing, write: [MISSING: what we need; who may have it].
- When an important decision is missing, do not choose. Write: [PM TO DECIDE: the question; option A; option B]. Use this for at most 10 decisions.
- For a smaller choice, propose an answer and mark it [ASSUMPTION: why]. The PM accepts or changes it.
- Mark a statement that the files do not support: [ASSUMPTION: why we believe it].
- Keep every heading. If an item does not apply, write "Not relevant" and the reason in one line.
- Write one or two short, plain sentences per item. Delete these comments from the final PRD.
-->

| Owner | Status | Target release | Jira link |
|---|---|---|---|
| [PM name] | Draft / In review / Approved | [date] | [Feature or Epic] |

## 1. Summary

**Facts**
- **What happened:** [the event or result that started this work]
- **Company goal:** [the goal or strategy this work supports]
- **Who asked for it:** [the teams involved, and what each one wants]

**Decisions**
- **What we will change:** [one sentence]
- **Why now:** [why this comes before other work]
- **If we do nothing:** [what we accept by not acting]

## 2. Customer and problem

**Facts**
- **Customer:** [who has the problem, and how many they are]
- **Problem:** [what goes wrong for them, in their words. No solution here.]
- **Where it happens:** [the step, channel, platform or version]
- **What they do today:** [the workaround, and what it costs them and us]
- **Evidence:** [the data and customer signals that show the problem and its size]
- **Evidence against:** [data that does not fit, or that we do not have]

**Decisions**
- **The problem we solve first:** [one problem, and why this one]
- **Customers included:** [groups this release must work for]
- **Customers not included:** [groups we leave out for now, and why]

## 3. Customer benefit

**Facts**
- **What customers ask for:** [the need behind their words, with one or two exact quotes]
- **What good looks like today:** [a platform, channel or competitor where this already works]

**Decisions**
- **Our promise:** [one sentence the customer would say after the change]
- **What the customer may lose:** [an extra step, a limit or a delay we accept]

## 4. Success metrics

**Facts**
- **How it is measured today:** [the exact definition: what is counted, divided by what, over which period]
- **Split of the number:** [by platform, customer group or step, so an average does not hide a failure]
- **Data we do not have:** [what we cannot measure yet]

**Decisions**
<!-- One outcome metric, or two at most. Guardrails are what must not get worse. -->

| Type | Metric | Today | Target or limit | By when | Owner |
|---|---|---|---|---|---|
| Outcome | | | | | |
| Guardrail | | | | | |

- **Why this target:** [the reason it is realistic]
- **If we miss the target:** [continue, change or stop]

## 5. Scope

**Facts**
- **Requests we received:** [every request, and which team it came from]
- **Effort:** [Engineering's estimate for each option]
- **Limits:** [time, budget, people, policy or contracts]

**Decisions**
- **In this release:** [what we will deliver]
- **Later:** [what can wait, and why]
- **Non-goals:** [what this work will not do, and why]
- **If time runs out, we cut:** [the first item to remove]

## 6. Solution

**Facts**
- **How it works today:** [the current customer steps]
- **Options we considered:** [at least two, with the main advantage and disadvantage of each]
- **Test results:** [what a prototype, experiment or usability test showed, or "not tested"]

**Decisions**
- **Chosen option:** [the main idea, and why we prefer it. Describe behaviour, not technical design.]
- **New customer flow:** [step 1 → step 2 → step 3]
- **When something fails:** [what the customer sees, and how they can still finish]
- **Design link:** [link, or "none yet"]

## 7. Requirements and acceptance criteria

**Facts**
- **Rules that already exist:** [business, security or legal rules we must keep]
- **Special cases found:** [customer groups, errors and unusual situations from the files]

**Decisions**
<!-- One rule per row. QA must be able to fail each criterion without asking a question. -->

| # | Rule | Priority (Must / Should / Could) | Acceptance criteria (Given / When / Then) |
|---|---|---|---|
| R1 | | | Given … When … Then … |

**Edge and error cases**

| # | Case | What must happen |
|---|---|---|
| E1 | | |

- **Limits and thresholds:** [every number in the rules, and who approved it]

## 8. Non-functional needs

**Facts**
- **Policies that apply:** [security, privacy, legal and accessibility]
- **Supported platforms:** [devices, operating systems and versions]
- **Expected use:** [number of users or requests, and the busy times]

**Decisions**
<!-- Give a limit that can be tested. -->
- **Security and privacy:** [what must be protected, and how strictly]
- **Performance:** [the longest acceptable wait]
- **Accessibility:** [the level we must meet]
- **Languages:** [which languages, including right-to-left layout for Hebrew and Arabic]
- **Measurement:** [the events we must record to calculate the metrics in section 4]

## 9. Dependencies and risks

**Facts**

| Dependency | Owner | Needed by | If it is late |
|---|---|---|---|
| | | | |

- **Past incidents:** [what went wrong before in this area]
- **Approvals needed:** [which team, and for what]

**Decisions**

| Risk | Likelihood (H / M / L) | Impact (H / M / L) | How we reduce it | Owner |
|---|---|---|---|---|
| | | | | |

- **Risks we accept:** [the risk, why we accept it, and who agreed]

## 10. Rollout and rollback

**Facts**
- **How we can release:** [gradual release, feature switch or all at once]
- **Teams to prepare:** [Customer Care, stores, Marketing, and what each one needs]
- **Dates to avoid:** [freezes, holidays or campaigns]

**Decisions**
- **Rollout steps:** [who gets it first, and the steps to all customers]
- **Go to the next step when:** [metric and limit]
- **Roll back when:** [metric and limit]
- **Who decides:** [name or role]
- **What we tell customers:** [the message and the channel, or "nothing"]

## 11. Assumptions

**Facts**
- **What we already know:** [assumptions that evidence has confirmed or rejected]

**Decisions**

| Assumption | Why we believe it | If we are wrong | How and when we will check it |
|---|---|---|---|
| | | | |

- **Check before we build:** [the riskiest assumption, and the smallest test for it]

## 12. Open questions

**Facts**
<!-- Do not answer them here. List every [MISSING] and [PM TO DECIDE] that is still open, without the tag, and name the section it is in. -->

| Question | Owner | Needed by |
|---|---|---|
| | | |

**Decisions**
- **Questions that block the build:** [which ones, and why]
- **Questions we can answer later:** [which ones, and until when]

## Sources
<!-- The files this PRD is based on, one per line. -->
- **Files used:**
- **Files that disagree:** [what each one says, which one we followed, and why]

## PM approval
<!-- The PM completes this. The AI leaves the boxes empty. -->
- [ ] I checked the numbers and quotes against the sources.
- [ ] I made or approved every item under "Decisions".
- [ ] No [PM TO DECIDE] is left. Every [MISSING] item we can answer later is listed in section 12.
- [ ] No open question blocks the build.
- [ ] QA confirmed that every acceptance criterion can be tested.

**Approved by:** [name], [date]
