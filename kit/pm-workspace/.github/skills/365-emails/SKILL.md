---
name: 365-emails
description: Get the emails for one lab and summarise them. Use in Labs 2 to 5, with the lab number, for example "/365-emails lab 2".
---
This skill plays the part of Microsoft 365. It brings emails into the workspace and summarises them.

1. Find the lab number N in the request. It must be 2, 3, 4 or 5. If it is missing, ask for it and stop.
2. Replace N with the lab number, then run one terminal command from the workspace root. Do not write a script file. Choose the command that matches the terminal you are using, and run it exactly as written.
   - PowerShell terminal (most Windows computers): `New-Item -ItemType Directory -Force "from-365/originals/labN/emails" | Out-Null; Copy-Item "../nova-plan-change/labN/emails/*" "from-365/originals/labN/emails" -Force -ErrorAction Stop`
   - zsh or bash terminal (Mac, Linux, or Git Bash on Windows): `mkdir -p "from-365/originals/labN/emails" && cp ../nova-plan-change/labN/emails/* "from-365/originals/labN/emails/"`
3. If the command fails, stop. Say that the folder `nova-plan-change` must sit next to `pm-workspace`, and show the error. Never make up the content. Do not list, open or mention any other file in `nova-plan-change`.
4. Read the copied emails. Create `from-365/labN-emails-summary.md`, with one section per email: sender, role and subject, then:
   - **In short:** two or three sentences.
   - **Facts and numbers:** keep every number exactly as written.
   - **Requests and opinions:** who said it, and what they want or believe. Do not present an opinion as a fact.
   - **Decisions and next steps:** only those stated.
   - **Not related to plan changes:** one line.
5. Keep tables and conditions complete. Do not add advice, conclusions or information from other files.
6. List the original file names once, under "Sources", at the end.
7. Reply with the number of emails, the senders, and the path of the summary.
8. End your reply with this text: **At work, ask Microsoft 365 Copilot:** "Summarise the emails I received this week about the plan-change flow. For each one, separate facts, requests and next steps, and keep all numbers. Save it to my shared folder."
