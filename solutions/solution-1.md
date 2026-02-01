# Solution 1 — Branching & PR workflow (example)

Example commands:

- git checkout -b feature/update-intro
- echo "Participant: Alex — focus: branching" >> README.md
- git add README.md
- git commit -m "feat: add participant note to README"
- git push -u origin feature/update-intro

Open a PR with a title like `feat: add participant note to README` and provide a short description of the change. Merge after at least one approval.
