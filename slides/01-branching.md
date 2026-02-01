# Branching & Feature Workflows

## Why branching?
- Isolate work, enable parallel development
- Simplifies code review and rollbacks

## Common strategies
- Feature branches (branch per feature)
- Git Flow (branches for release & hotfixes)
- Trunk-based development (short-lived branches)

## Demo commands
- git checkout -b feature/add-readme
- git add . && git commit -m "add: improve README"
- git push -u origin feature/add-readme

## Tips
- Keep branches small and focused
- Rebase interactively for clean history (careful when collaborating)

