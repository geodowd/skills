# Claude Skills

A collection of custom [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code/skills) — reusable slash commands that extend Claude's behaviour in any project.

## Structure

```
skills/
  obsidian/        # Obsidian vault management
  productivity/    # General development workflow helpers
```

Each skill lives in its own folder containing a `SKILL.md` file that defines the behaviour Claude follows when the skill is invoked.

## Skills

### Obsidian

| Skill | Invoke | Description |
|-------|--------|-------------|
| `obsidian-note` | `/obsidian-note` | Create or edit notes in the Obsidian Work vault with consistent YAML frontmatter |
| `plan-day` | `/plan-day` | Plan today's work using active tasks and the current weekly note |
| `task-update` | `/task-update` | Append progress notes to a task file and update its status |

### Productivity

| Skill | Invoke | Description |
|-------|--------|-------------|
| `lint-fix` | `/lint-fix` | Run `yarn lint`, auto-fix issues, and loop until clean |
| `precommit-fix` | `/precommit-fix` | Run `pre-commit run --all-files`, fix any issues, and loop until all hooks pass clean |
| `what-are-my-options` | `/what-are-my-options` | Explore implementation options for a UX feature — analysis only, no code changes |

## Usage

Skills are picked up automatically by Claude Code from the `skills/` directory in this repo when it is registered as a skills source. Invoke any skill with its slash command, e.g.:

```
/plan-day
/lint-fix
/what-are-my-options I want a date-range picker in the sidebar
```

## Adding a Skill

1. Create a folder under the appropriate category: `skills/<category>/<skill-name>/`
2. Add a `SKILL.md` file describing the behaviour Claude should follow.
3. Optionally add a YAML frontmatter block with `name` and `description` fields so Claude Code can surface a description in the skill list.
