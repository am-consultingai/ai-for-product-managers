---
name: 365-company-info
description: Get the Nova Mobile company page from the shared drive. Use in Lab 1.
---
This skill plays the part of Microsoft 365. It brings a file from the shared drive into the workspace.

1. Run one terminal command from the workspace root. Do not write a script file. Choose the command that matches the terminal you are using, and run it exactly as written.
   - PowerShell terminal (most Windows computers): `New-Item -ItemType Directory -Force "from-365/company" | Out-Null; Copy-Item "../nova-plan-change/lab1/company/*" "from-365/company" -Force -ErrorAction Stop`
   - zsh or bash terminal (Mac, Linux, or Git Bash on Windows): `mkdir -p "from-365/company" && cp ../nova-plan-change/lab1/company/* "from-365/company/"`
2. If the command fails, stop. Say that the folder `nova-plan-change` must sit next to `pm-workspace`, and show the error. Never make up the content. Do not list, open or mention any other file in `nova-plan-change`.
3. Do not change, summarise or analyse the file.
4. Reply in one line: what arrived, who it came from (the company site), where it was saved, and how many rows of data it has, if it is a table.
5. End your reply with this text: **At work, ask Microsoft 365 Copilot:** "Find our company page about digital plan changes and save the key facts to a file in my shared folder."
