# GitHub Workflow Plugin

Commands for managing GitHub issues directly from Claude Code.

## Commands

### `/new-issue` — Create a GitHub issue from a freeform description

Turn a rough description of a bug or feature request into a well-structured, properly labeled GitHub issue. Optionally attach a screenshot — drag it onto the terminal or paste its path and it's embedded automatically.

**Usage:**

```
/new-issue <freeform description>
```

**Examples:**

```
/new-issue the sidebar collapses when you resize the window below 800px, it should stay open

/new-issue we need a dark mode toggle in the settings panel [Image: source: /path/to/screenshot.png]
```

Claude will:
1. Classify the issue as a bug or enhancement
2. Draft a title, summary, current/expected behavior, and acceptance criteria
3. Embed any provided screenshot using the auto-upload hook
4. Post the issue to the current repo and return the URL

---

### `/fix-issue` — Research, implement, and close a GitHub issue

Given an issue number or URL, Claude autonomously researches the codebase, writes an implementation plan, implements the fix, commits and pushes to the target branch, and posts a QA checklist back to the issue.

**Usage:**

```
/fix-issue <issue-number-or-url> [branch]
```

**Examples:**

```
/fix-issue 42

/fix-issue #42 main

/fix-issue https://github.com/org/repo/issues/42 feat/my-fix
```

The default target branch is `staging`. Claude runs the research phase with Opus and the implementation phase with Sonnet.

## Requirements

- `gh` CLI authenticated (`gh auth status`)
- For screenshot attachment in `/new-issue`: the `auto-upload-images` hook from the project's `.claude/hooks/` directory, and the `scripts/gh-attach.sh` upload script pointed to a public assets repo

## Setup (screenshot attachment)

Add the following hook to your project's `.claude/settings.json`:

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 .claude/hooks/auto-upload-images.py"
          }
        ]
      }
    ]
  }
}
```

This hook detects image paths in your prompt, uploads them to a public GitHub assets repo via `scripts/gh-attach.sh`, and injects the hosted URL into Claude's context — all before `/new-issue` runs.
