# Exercise 2 — Merge conflicts & CI

**Objective:** Create and resolve a merge conflict; add a simple CI workflow to the repository.

Part A — Merge conflict
1. Create two branches that modify the same line in `WORKSHOP.md` or `README.md`.
   - git checkout -b feature/one
   - edit the file and commit
   - git push -u origin feature/one
   - git checkout main && git checkout -b feature/two
   - make a conflicting edit to the same line, commit and push
2. Open PRs for both branches; merge the first PR, then attempt to merge the second PR and resolve the conflict locally.
3. Push the resolved merge commit and update the PR.

Part B — Add CI
1. Add a simple GitHub Actions workflow at `.github/workflows/ci.yml` that runs on `pull_request` and validates Markdown using Super-Linter (example provided in `solutions/`).
2. Open a PR with the CI changes and verify that Actions run on PR creation.

Acceptance criteria:
- You can resolve and push a merge conflict successfully
- A PR triggers the GitHub Actions workflow and completes (pass/fail detected)
