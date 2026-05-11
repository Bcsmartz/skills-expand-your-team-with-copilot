# Copilot Practice Playbook

Use this public template to practice GitHub Copilot agent workflows without exposing private work.

## What To Practice

- Writing small, clear issues with acceptance criteria.
- Assigning independent tasks to Copilot.
- Watching agent progress and reviewing session notes.
- Giving focused PR feedback with `@copilot` when iteration is needed.
- Keeping parallel work independent to reduce conflicts.
- Turning lessons into public-safe checklists.

## What Not To Practice Here

- Private production architecture.
- Live operations or deployment runbooks.
- Secrets or environment setup from private systems.
- Proprietary business logic.
- Cross-repo designs that reveal private project relationships.

## Good Practice Issue Shape

```md
Title: Improve the activity card empty-state message

Goal:
Make the fictional website easier to understand when no activities match the selected filter.

Acceptance Criteria:
- Shows a friendly empty-state message.
- Does not add new services or dependencies.
- Keeps the UI simple for students and teachers.
- Updates documentation if behavior changes.
```

## Review Loop

1. Check the PR summary and files changed.
2. Confirm the change stays inside this public template.
3. Confirm no private references or secrets appear.
4. Ask for one focused improvement if needed.
5. Merge only when the change is clear, scoped, and public-safe.
