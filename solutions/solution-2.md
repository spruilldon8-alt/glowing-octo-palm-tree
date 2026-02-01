# Solution 2 — Merge conflicts & CI (example)

Example merge conflict resolution (locally):

- git fetch origin
- git checkout feature/two
- git merge origin/main
- Resolve conflict in your editor, then:
  - git add <conflicted-file>
  - git commit -m "fix: resolve merge conflict between feature/two and main"
  - git push

Example `.github/workflows/ci.yml` (simple linter):

```yaml
name: CI
on: [push, pull_request]
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Lint with Super-Linter
        uses: github/super-linter@v5
        env:
          VALIDATE_MARKDOWN: true
          VALIDATE_YAML: true
```

Create a PR with the workflow file to verify Actions run on PR creation.
