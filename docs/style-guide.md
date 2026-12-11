# Style Guide

LaTeX formatting rules for contributors. These rules keep all documents visually consistent.

---

## General principles

- **Prose first.** Running text is the default. Colored boxes are landmarks, not the primary content carrier. If you are unsure whether something needs a box, it probably doesn't.
- **One accent color.** All structural elements use `#1B3A5C` (deep navy). Never change this per-document.
- **Boxes sparingly.** Each box type has a specific role. Overusing boxes dilutes their signalling value.

---

## summary.tex — box types

| Box | Color | Use for |
|-----|-------|---------|
| `\begin{defbox}[title={…}]` | Blue | Formal definitions |
| `\begin{thmbox}[title={…}]` | Red | Key theorems, important formulas |
| `\begin{exbox}[title={…}]` | Green | Worked examples |
| `\begin{intbox}` | Amber | Intuition, mental models, "why this works" |
| `\begin{notebox}[title={…}]` | Purple | Exam traps, caveats, things to double-check |

Use `\begin{defbox}` for the first precise statement of a concept. Use `\begin{thmbox}` for results you need to be able to apply on an exam. Use `\begin{intbox}` to explain *why* something works, not just *what* it says.

---

## summary.tex — structure

- One `\chapter{}` per major topic (matching lecture units).
- Where an example helps, follow one question from a concrete situation through the calculation to an interpretation. Introduce each formula when the reader has a reason to use it. Keep a section heading on the same page as its opening lines.
- `\section{}` and `\subsection{}` within chapters.
- No `\chapter{}` in `exams.tex` — it is article class.
- Write each summary as standalone notes. Turn what the slides and lectures cover into plain content. Do not write "the slides show", "the lecturer said", slide numbers, recording times, exercise-sheet numbers or course organisation (people, format, exam dates). Image and data credits and literature references stay. Mark points the lecturers stress as especially important or exam-relevant with `\keystar` (in box titles `\titlestar`). Keep slide errata and the mapping to lectures in the course README or in LaTeX comments, not in the PDF.
- The title page carries only the title block and a short note on how to report errors and share the notes. No working-draft or methodology paragraph.

---

## summary.tex — length and exam-driven trimming

Use the current lectures to decide which topics belong in the summary.
Past papers show which skills students have been asked to use. Give those
skills space for a worked example and keep the concepts needed to follow it.
When lecturers explicitly narrow the exam scope, record the slide or the date
of the announcement in the course README so readers can distinguish it from
past practice, and mark the affected points with `\keystar` in the summary.

Aim for under 100 pages where practical, preferably under 120. When reviewing
length, start with repeated explanations and examples that teach the same
step. Keep enough of each lecture topic for a reader to understand its role,
including topics absent from the available papers. Record substantial cuts,
the review date and page counts in the course README.

---

## exams.tex — question types

| Question type | Format |
|---------------|--------|
| Multiple choice | `options` with `\choice` items and a single checkbox per option |
| True or false | `statements` with one checkbox per statement. Ask readers to tick all true statements |
| Single number / expression | `\answerline{3cm}` inline at end of question text |
| Calculation / short derivation | `\workingspace{4cm}` on its own line |
| Open / long answer | `\workingspace{7cm}` on its own line |

Use `\writeline{Prompt}{3cm}` with the same width for a series of aligned
answer lines. Adjust `\workingspace` heights to suit the calculation. The
extra working space appears in the practice edition.

---

## exams.tex — wording

Question stems are **paraphrased, not copied verbatim** from the original
exams. Reword each stem so it is not a literal copy while preserving the exact
meaning and difficulty — e.g. *"Which statement about molecular graphs and
molecular fingerprints is correct?"* → *"Which of the following statements
accurately describes the relationship between molecular graphs and molecular
fingerprints?"* Keep answer options, numbers, and mathematical expressions
unchanged. The same applies to `exams_solutions.tex`, which shares the questions.

---

## Checking exam answers

Use past papers to collect questions. Solve each question independently and
check the reasoning or calculation before consulting any supplied key.
When the two results disagree, revisit the original wording, lecture
conventions and assumptions, then verify the disputed step by a second
calculation, example or derivation. Explain a consequential discrepancy in
the worked answer. If the evidence leaves two readings possible, state
what each reading implies.

---

## Exams — practice and worked solutions

Start new collections from both templates. Copy `exams_template.tex` as
`exams.tex` and `exams_solutions_template.tex` as `exams_solutions.tex` in the
course folder. Both editions load the same question text and figures.

- Give each question a unique ID with `\questiontitle{id}{Title}` and close it
  with `\closequestion`. Display numbers follow the question order.
- Use `\keyentry{id}{Short answer}` in the practice edition's Answer Key.
  Keep keys in question order. Question boxes contain only the prompts.
- Use `\solutionfor{id}{Explanation}` in the study edition. The green
  solution box appears directly below the corresponding question. Use
  `\correctoption{A}{Reason}` and `\incorrectoption{B}{Reason}` to mark and
  explain each choice in one or two sentences. Show the working for calculations.
- The study edition keeps each question and solution on the same page. For
  long pairs that cannot fit on a page, use `\questiontitle*{id}{Title}` to
  allow page breaks.

---

## Math macros (selection)

These are defined in the summary template; the exam template includes a smaller
core subset. Add macros from `templates/summary_template.tex` to an exam file
when a course needs them, and use them consistently once added.

| Macro | Output |
|-------|--------|
| `\params` | `θ` — model parameters |
| `\loss` | `ℒ` — loss function |
| `\dataset` | `𝒟` — dataset |
| `\KL{q}{p}` | `D_KL(q ‖ p)` |
| `\E`, `\Prob`, `\Var`, `\Cov` | Standard probability operators |
| `\norm{x}`, `\abs{x}`, `\inner{x}{y}` | Norm, absolute value, inner product |
| `\T`, `\inv`, `\tr`, `\rank`, `\diag` | Linear algebra shorthands |
| `\pd{f}{x}` | Partial derivative |
| `\Normal`, `\Bernoulli`, … | Common distributions |

Full list is in `templates/summary_template.tex`.

---

## Figures

- Store all figures in `figures/` inside the course folder.
- Reference as `figures/my-figure.png` (relative path from the `.tex` file).
- Use descriptive filenames: `bellman-backup.png`, not `fig1.png`.
- Prefer PNG for diagrams, JPEG for photos.
- For exam-question screenshots or source figures, use descriptive names such as
  `exam-iou-pixel-regions.png`, and include them directly rather than replacing
  the visual content with a long prose description.

---

## Compiling

```bash
# Inside the course folder:
latexmk -pdf summary.tex
latexmk -pdf exams.tex exams_solutions.tex
latexmk -c            # remove build artifacts
```

Commit both the `.tex` source and the compiled `.pdf`.
