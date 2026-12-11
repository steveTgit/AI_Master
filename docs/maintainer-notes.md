# Maintainer Notes

Technical notes for whoever maintains this repo.

---

## What gets committed (whitelist)

`.gitignore` uses a **whitelist** for course folders: everything inside
`courses/<slug>/` is ignored by default, and only these paths are tracked:

- `README.md`
- `summary.tex` / `summary.pdf`
- `exams.tex` / `exams.pdf`
- `exams_solutions.tex` / `exams_solutions.pdf`
- `figures/` (images used by summaries and exam files)
- `courses/deep-reinforcement-learning/cheatsheet.{tex,pdf}` (course-specific exception)

Everything else stays local and never gets committed: lecture slides
(`slides/`), raw exam scans, exercise notebooks, quiz/real-exam dumps,
cheat-sheet underlays, `.claude/`, and LaTeX build artifacts. This lets you
keep source/study material in the course folder without it entering git.

To publish a **new** document type, add an explicit `!` rule to the courses
block in `.gitignore`.

If a file was committed under an older policy and should now be ignored,
untrack it without deleting the local copy (`git rm --cached` only removes it
from the index):

```bash
git rm --cached courses/<course-slug>/<file>
git commit -m "Stop tracking <file>"
```

---

## Template PDFs

Rebuild `summary_template.pdf` when its source changes. The exam templates
produce a practice preview and a worked-solutions preview. Rebuild both
from the `templates/` folder after changes to either exam template.

```bash
latexmk -pdf exams_template.tex exams_solutions_template.tex
```

---

## GitHub Actions — LaTeX compilation check

The [LaTeX workflow](../.github/workflows/latex-check.yml) compares the PR
head with its merge base using full checkout history. It builds each changed
document in its own folder. Shared exam questions trigger both editions.
A figure change rebuilds the course documents, including on removal or
rename. Template and workflow changes rebuild all template previews.

The check reports selection and compilation failures. Whether it is required
for merging depends on the repository's branch protection settings.

---

## Adding a course to the README course index

When a new course folder is added:
1. Add a row to the course table in `README.md`.
2. Link the summary once the first lecture chapter is written. Show both exam editions when available, or point to the exam chapter if it lives in the summary.
3. Set status to `draft`, `usable`, or `reviewed`.

---

## Renaming a course folder

Use `git mv` to preserve history:

```bash
git mv courses/old-name courses/new-name
git commit -m "Rename course folder to new-name"
```

After renaming, update the course's `README.md` and the root `README.md` course table.

---

## GitHub repository metadata

Set these in the repository **Settings → General** on GitHub to improve discoverability:

**Description:**
> LaTeX lecture summaries and exam question collections for the AI Master programme.

**Topics (comma-separated):**
`latex`, `study-notes`, `machine-learning`, `artificial-intelligence`, `university`, `exam-preparation`, `lecture-notes`

These cannot be set from inside the repo — they must be configured in the GitHub web UI.
