# CLAUDE.md

## Behavior

- Always verify changes by running `pnpm run dev` after edits to slides.md
- Never modify migration files or database configs — this is a presentation project
- Prefer editing existing slides over creating new ones
- Keep slide content concise: one idea per slide
- When adding content, check it doesn't overflow the slide canvas
- Use `AGENTS.md` for project-wide conventions

## Tools allowed

- bash: yes
- file write: yes
- file read: yes
- web fetch: no
- git: ask before committing

## After each task

- Run: `pnpm run dev` (verify slides load without errors)
- Summarize changes in 3 bullet points
- Confirm no slide content overflows

## Hooks

```json
// .claude/settings.json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "pnpm run dev --timeout 5 2>&1 | head -20"
          }
        ]
      }
    ]
  }
}
```
