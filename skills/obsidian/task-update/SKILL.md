Update a task file in the user's Obsidian Work vault with progress notes.

Vault root: /Users/sgdowd/Documents/Obsidian/Work
Active tasks: /Users/sgdowd/Documents/Obsidian/Work/Tasks/
Done tasks: /Users/sgdowd/Documents/Obsidian/Work/Tasks/Done/
Hold tasks: /Users/sgdowd/Documents/Obsidian/Work/Tasks/Hold/
Weekly notes: /Users/sgdowd/Documents/Obsidian/Work/Periodic/Weekly/YYYY/YYYY-WNN.md (week number NOT zero-padded)

Steps:
1. Identify the task from the user's message. If ambiguous, list matching task files and ask.
2. Read the task file.
3. Append a dated section with the progress note:
   ```
   ## YYYY/MM/DD
   - what was done
   ```
4. Update `last_updated` in the frontmatter to today's date.
5. Ask if the status should change (active → done or hold).
6. If status → `done`: update frontmatter status to `done`, move file to Tasks/Done/
7. If status → `hold`: update frontmatter status to `hold`, move file to Tasks/Hold/
8. Update the relevant checkbox in the current weekly note too.

Show all proposed changes before writing. Get explicit approval before moving files.

Task frontmatter schema:
```yaml
---
tags:
 - 
links:
 - 
status: active  # active | hold | done
priority: medium  # high | medium | low
created: YYYY-MM-DD
last_updated: YYYY-MM-DD
---
```
