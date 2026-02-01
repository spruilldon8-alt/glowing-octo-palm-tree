# Exercise 1 — Branching & PR workflow

**Objective:** Practice creating a feature branch, making changes, and opening a Pull Request.

Steps:
1. Fork or clone this repository and create a new branch:
   - git checkout -b feature/update-intro
2. Edit `README.md` (add a short sentence about yourself or learning goals).
3. Commit your changes and push the branch:
   - git add README.md
   - git commit -m "feat: add participant note to README"
   - git push -u origin feature/update-intro
4. Open a Pull Request targeting `main` and add a short description.

Acceptance criteria:
- PR is open and targets `main`
- The change in `README.md` is visible in the PR diff
- Add a short summary comment describing the intent of the change

Instructor tip: review the PR and leave at least one meaningful review comment before merging.
