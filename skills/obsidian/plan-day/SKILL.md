Plan the user's day using their Obsidian Work vault.

Vault root: /Users/sgdowd/Documents/Obsidian/Work
Tasks folder: /Users/sgdowd/Documents/Obsidian/Work/Tasks/
Weekly notes: /Users/sgdowd/Documents/Obsidian/Work/Periodic/Weekly/YYYY/YYYY-WNN.md (week number NOT zero-padded, e.g. W3 not W03)

Steps:
1. Read all .md files in Tasks/ (not Done/ or Hold/) — note status, priority, last_updated
2. Calculate today's ISO week number and day. Read the current weekly note.
3. Find the previous working day's section — identify any unchecked `- [ ]` items
4. Ask the user: "What are your priorities for today? Anything to add or drop?"
5. Draft today's section for the weekly note:
   - Carry forward unchecked items from yesterday (keep them unchecked)
   - Include high-priority active tasks
   - Include anything the user mentioned in step 4
   - Use tab indentation for subtasks, Obsidian wiki-links [[Task File Name]] for task references
6. Show the draft and ask for approval before writing

Weekly note format for a day section:
```
## Monday
- [ ] [[Task Name]]
	- [ ] subtask
```

Never write to any file without showing the draft and getting explicit approval first.
