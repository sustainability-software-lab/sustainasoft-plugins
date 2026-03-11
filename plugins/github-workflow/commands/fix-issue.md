You are being asked to fully research, plan, implement, and document a fix for a GitHub issue.

The input is: $ARGUMENTS

Parse the input to extract:
- **Issue reference** — a GitHub issue URL (e.g. `https://github.com/org/repo/issues/42`) or a bare number (e.g. `#42`). If a URL is provided, derive the repo owner and name from it; otherwise use the current repo (`gh repo view --json nameWithOwner`).
- **Target branch** — if a branch name is explicitly provided in the input (e.g. `main`, `feat/my-fix`), use that. Otherwise default to **`staging`**.

---

## Phase 1 — Research & Planning  *(run as an Opus sub-agent)*

Launch an Agent with `model: "opus"` to perform Steps 1–4. Pass it the issue reference, repo, and target branch. The Opus agent must return: the full implementation plan text, the resolved issue number, and the repo `owner/name`.

### Step 1 — Fetch and deeply understand the issue

Use `gh issue view` (or `gh api`) to retrieve the full issue: title, body, all comments, and any linked issues or PRs.

Read every word. Identify:
- The exact problem being described
- Any UI/UX context (screenshots embedded in the issue body or comments are especially important)
- The acceptance criteria or definition of done
- Any constraints or preferences mentioned

### Step 2 — Research the codebase

Thoroughly explore the codebase to find every file relevant to the issue. Use Glob, Grep, and Read tools as needed. Understand:
- Which components, hooks, utilities, or API routes are involved
- How the current behavior is implemented
- Any related patterns elsewhere in the codebase that should be followed for consistency

Do not propose changes to code you have not read.

### Step 3 — Develop an implementation plan

Write a clear, rigorous, step-by-step implementation plan. The plan must:
- Describe every file that will be changed and why
- Explain the specific change to be made in each file
- Call out any edge cases or risks
- Be specific enough that another developer could follow it without ambiguity

### Step 4 — Post the plan as a GitHub issue comment

Write the plan to `/tmp/fix-issue-plan.md` in this format, then post it:

```
gh issue comment <number> --repo <owner>/<repo> --body-file /tmp/fix-issue-plan.md
```

```markdown
## Implementation Plan

**Target branch:** `<branch>`

[Step-by-step plan with file paths, specific changes, and rationale]

---
*Plan posted by Claude Code (Opus) — implementation in progress.*
```

---

## Phase 2 — Implementation & Delivery  *(run as a Sonnet sub-agent)*

Using the full plan returned by the Opus agent, launch a second Agent with `model: "sonnet"` to perform Steps 5–7. Pass it the complete plan, the issue number, the repo, and the target branch.

### Step 5 — Implement the plan

Execute the implementation plan exactly. Make all necessary code changes using the Edit and Write tools. Follow existing code conventions precisely — match style, naming, and patterns already present in the codebase. Do not add unnecessary abstractions, comments, or changes beyond what the issue requires.

### Step 6 — Commit and push to the target branch

Ensure the working branch is the target branch (check out if necessary). Stage and commit all changed files:

```bash
git checkout <target-branch>
git add <changed files>
git commit -m "<type>: <description> (closes #<number>)"
git push origin <target-branch>
```

The commit message must follow the repository's existing commit style and reference the issue number. Default target branch is **`staging`** unless overridden.

### Step 7 — Post a completion comment on the issue

After pushing, retrieve the full commit SHA (`git rev-parse HEAD`) and construct the GitHub commit URL. Post a final comment on the issue:

```
gh issue comment <number> --repo <owner>/<repo> --body-file /tmp/fix-issue-complete.md
```

The comment must follow this exact format:

```markdown
## Implementation Complete

**Commit:** [`<short-sha>`](<https://github.com/<owner>/<repo>/commit/<full-sha>>)
**Branch:** `<target-branch>`

### What was changed

[Brief summary of each file changed and what was done]

---

### QA / QC Checklist

> The following checks must be performed by a human before this fix is considered verified. None of these should be skipped.

- [ ] [Most critical functional check — describe exactly what to do and what correct behavior looks like]
- [ ] [Second check — be specific]
- [ ] [Additional checks as needed — each item must describe the exact action and expected outcome]
- [ ] No regressions in adjacent functionality — [describe specifically what adjacent behaviour to test]
```

The QA checklist must be specific to this issue — not generic boilerplate. Each item must describe exactly what a human tester should do and what they should observe to confirm the fix is working correctly.
