---
name: obsidian-note
description: Create or edit notes in an Obsidian vault with consistent YAML frontmatter. Use when the user asks to add a note, edit an existing note, or manage note metadata like tags and links in Obsidian markdown files.
---

# Obsidian Note

## Purpose

Create or edit markdown notes in an Obsidian vault while preserving local folder conventions. The vault is at `/Users/sgdowd/Documents/Obsidian/Work`. When the user requests a note creation or edit, follow these guidelines to ensure consistency with existing notes in the same folder.

## Required Frontmatter

When creating a new note, use this frontmatter format exactly:

```markdown
---
tags: 
- 
links:
- 
---
```

When editing an existing note:

- Preserve existing frontmatter keys and ordering when possible.
- If adding frontmatter to a note that does not have it, use the required format above.

## Workflow

1. Identify whether the task is:
   - creating a new note, or
   - editing an existing note.
2. Determine the target folder by looking at the user's request and the context of the note (e.g., title, content). and the location of related notes.
3. Inspect nearby notes in the same folder to infer tagging conventions:
   - read 2-5 related notes;
   - reuse existing tag patterns and naming style.
4. Create or update the target note.
5. Ensure frontmatter is present and valid markdown.
6. Keep edits surgical:
   - only change content requested by the user;
   - do not refactor unrelated sections.

## Tag Selection Guidance

- Prefer tags already used by neighboring notes in the same folder.
- Keep tags specific and minimal.
- Avoid inventing new tag taxonomies unless the user asks.

## Links Guidance

- Use the `links` list for relevant external URLs or canonical references when available.
- If no links are provided or discoverable from context, keep list items blank rather than inventing URLs.

## Output Expectations

After edits, report:

- which file was created or edited;
- which tags were selected and why (based on sibling notes);
- whether links were added or intentionally left blank.
