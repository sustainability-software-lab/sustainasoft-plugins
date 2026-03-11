Create a well-structured GitHub issue from the user's informal description.

The input is: $ARGUMENTS

---

## Step 1 — Gather context

**Parse the input** for:
- The user's freeform description of the problem or request (required)
- Any image markdown already injected into context by the auto-upload-images hook (optional) — look for lines matching `![...](https://raw.githubusercontent.com/...)` in the conversation context

**Fetch repo metadata** so labels and repo are known:
```bash
gh repo view --json nameWithOwner,labels -q '{name: .nameWithOwner, labels: [.labels[].name]}'
```

---

## Step 2 — Classify and structure the issue

From the user's description, determine:

| Field | How to determine it |
|---|---|
| **Type** | `bug` if something is broken or behaves incorrectly; `enhancement` / `UX` if it's a new behavior or improvement |
| **Title** | One crisp imperative sentence (≤ 72 chars). Start with the component or area in brackets if applicable, e.g. `[Library] Always show Public/Private toggle regardless of validation status` |
| **Labels** | Match to available repo labels returned in Step 1; default to `enhancement` for improvements, `bug` for defects |

Then compose the issue body using the appropriate template below.

### Template A — Bug report

```markdown
## Summary

[One paragraph clearly stating what is broken and where it occurs.]

## Steps to Reproduce

1. [First step]
2. [Second step]
3. [Observed result]

## Expected Behavior

[What should happen instead.]

## Impact

[Who is affected and how severely. E.g. "Blocks all users from publishing unvalidated flowsheets."]

[## Screenshot / Recording]
[Include only if an image was provided. Embed the already-hosted markdown URL exactly as-is from context.]

## Acceptance Criteria

- [ ] [Specific, testable condition 1]
- [ ] [Specific, testable condition 2]
- [ ] No regressions in [related adjacent feature]
```

### Template B — Enhancement / UX improvement

```markdown
## Summary

[One paragraph describing the desired improvement and why it matters.]

## Current Behavior

[What happens today — be specific.]

## Expected Behavior

[What should happen after the change — be specific.]

## Motivation

[Why this change is valuable. Keep it to 2–3 sentences.]

[## Screenshot / Recording]
[Include only if an image was provided. Embed the already-hosted markdown URL exactly as-is from context.]

## Acceptance Criteria

- [ ] [Specific, testable condition 1]
- [ ] [Specific, testable condition 2]
- [ ] [Add more as needed — each must be unambiguous and independently verifiable]
```

**Rules for body quality:**
- Be specific. Name the exact UI element, page, or code path involved.
- Do not pad with generic boilerplate (e.g. "This is important for user experience").
- Acceptance criteria must be checkboxes and must be testable by a human without reading code.
- Only include sections that are relevant — omit empty sections entirely.
- If a screenshot was provided, embed it in the appropriate section using the exact markdown URL from context. Do not re-upload or modify the URL.

---

## Step 3 — Create the issue

Write the composed body to `/tmp/new-issue-body.md`, then run:

```bash
gh issue create \
  --title "<title>" \
  --body-file /tmp/new-issue-body.md \
  --label "<label>"
```

If the repo has no matching label for the detected type, omit `--label` rather than guessing.

---

## Step 4 — Report back

After the issue is created, output **only**:
- The issue URL (as a clickable link)
- The issue title
- A one-sentence confirmation

Do not repeat the full issue body back to the user.
