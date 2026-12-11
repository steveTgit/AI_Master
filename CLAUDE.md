# CLAUDE.md — AI Master Notes Repository

Instructions for Claude Code when working in this repo. This is AI-editing guidance, not human onboarding — see `docs/style-guide.md` for the human-readable equivalent.

---

## Repository layout

```
AI_Master/
├── templates/
│   ├── summary_template.tex   ← source of truth for summary.tex files
│   ├── exams_template.tex     ← shared questions and practice answer key
│   └── exams_solutions_template.tex ← source of truth for exams_solutions.tex
└── courses/
    └── <course-slug>/
        ├── summary.tex
        ├── exams.tex
        ├── exams_solutions.tex
        └── figures/
```

Course folders use lowercase kebab-case slugs (`reinforcement-learning`, `computer-vision`).

**What gets committed:** `.gitignore` whitelists course folders — only
`README.md`, `summary.{tex,pdf}`, `exams.{tex,pdf}`, `exams_solutions.{tex,pdf}`,
and `figures/` are tracked (plus the Deep RL `cheatsheet.{tex,pdf}` exception).
Everything else stays local: lecture slides (`slides/`), raw exam scans,
exercise notebooks, quiz/real-exam dumps, `.claude/`, build artifacts. To
publish a new document type, add an explicit `!` rule to the courses block
in `.gitignore`.

---

## summary.tex conventions

- **Structure:** `\chapter` per major topic, `\section` / `\subsection` within.
- **Accent color:** `#1B3A5C` (deep navy) — never change this.
- **Philosophy:** running prose is the default; boxes are landmarks, not
  the primary content carrier. When in doubt, write prose.
- **Standalone notes:** the PDF never refers to slides, recordings, lecturers,
  exercise sheets or course organisation. Write the content itself; mark points
  the lecturers stress for the exam with `\keystar` / `\titlestar`. Slide
  errata and lecture mapping go into the course README or LaTeX comments.

### Box types (summary.tex)

| Box | Color | Use for |
|-----|-------|---------|
| `\begin{defbox}[title={…}]` | Blue (#1A5276) | Formal definitions |
| `\begin{thmbox}[title={…}]` | Red (#922B21) | Key theorems, important formulas |
| `\begin{exbox}[title={…}]` | Green (#1E8449) | Worked examples |
| `\begin{intbox}` | Amber (#9A6A00) | Intuition, mental models |
| `\begin{notebox}[title={…}]` | Purple (#5B2C6F) | Exam traps, caveats |

Do NOT add boxes without a clear reason. Every unnecessary box dilutes
the signalling value of all boxes.

### Length and exam-driven trimming

- Use the lectures for topic coverage and past papers for emphasis and worked examples.
  Record explicit exam-scope announcements (slide or date) in the course README. Keep the concepts a
  reader needs even if the available papers have never tested them.
- Build a chapter around a concrete question where helpful. Introduce a formula
  when it answers part of that question and interpret the result.
- Follow the [style guide](docs/style-guide.md) for page targets and trim reviews.

---

## exams.tex conventions

- **Structure:** `\section` per thematic topic (no chapters — article class).
  Sections should map to the chapter breakdown of the corresponding `summary.tex`.
- **Questions are NOT numbered manually** — `\questiontitle` auto-increments
  a counter.
- **Exact duplicates are removed.** When the same question appeared on
  multiple exams, keep one instance and add `\repeatnote` at the top.
- **Question wording is paraphrased, never copied verbatim.** Reword every
  question stem so it is not a literal copy of the original exam, while
  preserving the exact meaning and difficulty. Example: *"Which statement
  about molecular graphs and molecular fingerprints is correct?"* →
  *"Which of the following statements accurately describes the relationship
  between molecular graphs and molecular fingerprints?"* This is rephrasing
  to preserve the learning task.
- **Answer choices, numbers, and math are kept as-is.** Do not alter answer
  options, numeric values, or mathematical expressions when paraphrasing the
  stem; only fix wording where a scan was messy. The same applies to
  `exams_solutions.tex`, which shares the questions.

Solve and check each question independently. If a supplied answer differs,
recheck the wording and lecture conventions, verify the disputed step, and
explain any discrepancy that affects the answer. See [Checking exam answers](docs/style-guide.md#checking-exam-answers).

### Box types (exams.tex)

| Macro / Box | Color | Use for |
|-------------|-------|---------|
| `\questiontitle{id}{Title}` … `\closequestion` | Blue (#1A5276) | Every exam question |
| `solutionbox` (added by `\closequestion`) | Green (#1E8449) | Worked answer in the study edition |
| `\begin{notebox}[Heading]` | Amber (#9A6A00) | Organizational notes only |

### Structural macros

| Macro | Effect |
|-------|--------|
| `\questiontitle{id}{Short title}` | Opens a numbered blue question box |
| `\closequestion` | Closes the question box and inserts its solution in the study edition |
| `\repeatnote` | Prints italic "Asked multiple times." |
| `\choice` | Lettered checkbox item inside `options` |
| `\writeline{Prompt}{3cm}` | Right-aligned answer line. Use the same width for matching fields |
| `\answerline{3cm}` | Fill-in underline of specified width |
| `\workingspace{4cm}` | Blank box for student work in the practice edition |

### Question types

| Question type | Format inside `\questiontitle` … `\closequestion` |
|---------------|--------------------------------------------------|
| **Multiple choice** | `options` with one checkbox per choice |
| **True or false** | `statements` with one checkbox per statement. Ask readers to tick all true statements |
| **Single number / short expression** | `\answerline{3cm}` inline at the end of the question text |
| **Calculation / short derivation** | `\workingspace{4cm}` on its own line after the question |
| **Open / long answer** | `\workingspace{7cm}` on its own line after the question |

The heights for `\workingspace` are guidelines — adjust to fit the expected length of the answer.

### Practice and study editions

Use both templates for new collections. `exams.tex` holds the shared
questions and a short answer key after the questions. `exams_solutions.tex`
loads those questions and puts a green solution box directly below each one.

- Assign a unique ID with `\questiontitle{id}{Title}`. Add a short
  `\keyentry{id}{Answer}` to the practice key and a
  `\solutionfor{id}{Explanation}` to the solutions file. Printed question
  numbers follow the shared order.
- Use `\correctoption{A}{Reason}` and `\incorrectoption{B}{Reason}` for green
  checks and red crosses. Explain each option in one or two sentences and
  show the working for calculations.
- Use `\questiontitle*{id}{Title}` for a question and solution that need
  more than one page.

### Math macros included in exams.tex

`\R`, `\E`, `\Prob`, `\KL{q}{p}`, `\dd` — add from `templates/summary_template.tex` as needed.

---

## Shared design rules (both files)

- Same `accent` color: `#1B3A5C`.
- Same `tcbset` global box style: `arc=2.5mm`, `boxrule=0.5pt`, thick left
  accent bar (`borderline west={3.5pt}{0pt}{…}`), `sharp corners=west`,
  `parbox=false`, `breakable`.
- Same typography: `lmodern`, `microtype`, `inconsolata`, `\parindent=0pt`,
  `\parskip≈0.6em`.
- Same title page structure: thick accent rule → large bold title → thin
  accent rule → author → date.

---

## Starting a new course document

Follow the [new-course walkthrough](CONTRIBUTING.md#adding-a-new-course) for the copy, build and staging commands.

Set `\coursetitle` in `summary.tex` and `exams.tex`. Set `\basedon` in `summary.tex` when the
summary template provides it. Figure paths are relative: `figures/my-fig.png`.
For exam screenshots or figure-based questions, prefer `\examfigure{figures/...}`
over replacing the figure with a long prose description.

---

## Compiling

```bash
# Inside the course folder:
latexmk -pdf summary.tex
latexmk -pdf exams.tex exams_solutions.tex   # for a two-edition collection
latexmk -c          # clean build artifacts
```

Always commit both `.tex` and `.pdf`.

---

## What NOT to do

- Copy the templates when starting a course. Edit the templates themselves only
  for shared changes intended for future courses.
- Keep the question boxes free of answers. Put short answers in the practice
  key and explanations in `exams_solutions.tex`.
- Do not change accent colors or box color definitions per-document.
- Do not add a chapter level to `exams.tex` — it is article class.
- Do not copy exam-question wording verbatim — paraphrase every question stem (keeping the answer options, numbers, and meaning intact).
- Do not try to commit local study material (lecture slides, raw exam scans, exercise notebooks, quiz/real-exam dumps, cheat-sheet underlays). The `.gitignore` whitelist tracks only `summary`, `exams`, `exams_solutions`, `figures/`, and `README.md` per course (plus the Deep RL `cheatsheet`).
