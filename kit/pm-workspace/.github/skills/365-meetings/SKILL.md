---
name: 365-meetings
description: Get the Teams meeting transcripts and summarise them. Use in Lab 2.
---
This skill plays the part of Microsoft 365. It brings meeting transcripts into the workspace and summarises them.

1. Run one terminal command from the workspace root. Do not write a script file. Choose the command that matches the terminal you are using, and run it exactly as written.
   - PowerShell terminal (most Windows computers): `New-Item -ItemType Directory -Force "from-365/originals/lab2/meetings" | Out-Null; Copy-Item "../nova-plan-change/lab2/meetings/*" "from-365/originals/lab2/meetings" -Force -ErrorAction Stop`
   - zsh or bash terminal (Mac, Linux, or Git Bash on Windows): `mkdir -p "from-365/originals/lab2/meetings" && cp ../nova-plan-change/lab2/meetings/* "from-365/originals/lab2/meetings/"`
2. If the command fails, stop. Say that the folder `nova-plan-change` must sit next to `pm-workspace`, and show the error. Never make up the content. Do not list, open or mention any other file in `nova-plan-change`.
3. Read the copied transcripts. Create `from-365/lab2-meetings-summary.md`, with one section per meeting: title, date and attendees, then:
   - **In short:** two or three sentences.
   - **Facts and numbers:** keep every number exactly as written.
   - **Requests and opinions:** who said it, and what they want or believe. Do not present an opinion as a fact.
   - **Decisions and next steps:** only those stated.
   - **Not related to plan changes:** one line.
4. Do not add advice, conclusions or information from other files.
5. List the original file names once, under "Sources", at the end.
6. Reply with the number of meetings and the path of the summary.
7. End your reply with this text: **At work, ask Microsoft 365 Copilot:** "Summarise my last two Teams meetings about the plan-change flow. Separate facts, opinions, decisions and next steps, and say who said what. Save it to my shared folder."
