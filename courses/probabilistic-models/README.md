# Probabilistic Models

[Read the study notes (PDF)](summary.pdf) · [LaTeX source](summary.tex)

[Study with worked solutions (PDF)](exams_solutions.pdf) · [Practice paper and answer sheet (PDF)](exams.pdf)

These notes accompany G. Widmer's JKU lecture in WS 2026/27. The six chapters cover the nine available slide sets through dynamic Bayesian networks (VO 1–9). A pianist playing two identical notes opens the notes and returns in a short HMM preview. The dedicated HMM lectures (VO 10–11) are scheduled later. The course schedule lists the Kalman filter as a supplementary video.

## Find your way through the course

| Chapter | Slide sets | A question you can answer afterwards |
|---|---|---|
| 1 · Introduction | 01 | What should a model represent when two explanations fit the same observation? |
| 2 · Probability | 02 | Given the observed symptom, which cases still count in the denominator? |
| 3 · Bayesian networks | 03 | Why does learning a course was hard change what a poor grade tells us? |
| 4 · Inference | 04a, 04b | Which terms can we sum just once? What happens to a sampler when evidence is rare? |
| 5 · Learning | 05, 05a, 05b | When should we trust an empty row in a data table, and when is an extra arrow worth its cost? |
| 6 · Temporal models | 06 | If the GPS dot stops moving, what can the *next* reading tell us about the stop? |

## Lecture scope and examples

- Set 05a, slide 39 asks you to compute discrete and Gaussian ML estimates. For Bayesian estimation it asks for the concepts behind conjugate priors, MAP and the posterior mean. You can leave the detailed Bayesian formulas out of your memorisation list. In set 05b, slides 9–22 and 65–69 carry the “Ignore for Exam” marking for WS 2026. Slide 70 still lists the broad strategies and the idea of an independence test.
- Chapter 4 uses fixed-seed sampling runs alongside exact probabilities. Chapter 6 adds a two-state car with explicit transition and observation probabilities so that filtering and smoothing can be checked by hand.
- The ALARM diagram redraws the blood-pressure part of the network on slide 44 of set 03. The full model is available from the [Bayesian Network Repository](https://www.bnlearn.com/bnrepository/discrete-medium.html#alarm).

## Length and trim review

The repository's length rule is in [docs/style-guide.md](../../docs/style-guide.md): ideally under 100 pages, preferably under 120, without cutting anything needed for understanding.

- **2026-12-11** (after the past-exam collection was added): 129 → 115 pages. Shortened were parts that none of the eight past papers tests, or that go beyond the slides. In chapter 4 these are the sampling interlude, generic importance sampling (the worked weights and the bad-proposal plot), the Metropolis–Hastings and "many hills" material beyond the lecture, and the importance sampling versus MCMC table. The variable-elimination example is now one box. In chapter 5 these are the "Ignore for Exam" parts of structure learning (constraint-based learning, search efficiency, model averaging), the regression excursion and the parameter model averaging. Chapter 2 lost a plot that repeated a table and the coin likelihood plot.
- Everything the past papers test stayed in full. That covers BN semantics and independence, enumeration, forward and rejection sampling, and likelihood weighting with the mutilated network. It also covers Gibbs updates and Markov blankets, ML, MAP and Laplace smoothing, BIC, overfitting and bias–variance, and the temporal models.
- Review the length again once the HMM lectures (VO 10–11) are written.

## Past exams

The collection groups 414 numbered items from eight sittings (2021–2026) into 79 questions. Pick a topic from the contents or use the index on page 2 to follow one paper in its original order. Tick every true statement. The study edition explains each option directly below the question. The practice edition links each question to the answer sheet on the last two pages.

The papers include HMMs and Kalman filtering beyond the current notes. The key flags ambiguous items and explains where a calculation differs from the original feedback. In the 2024 retake, the prompt for items 27–29 is missing. Question 30 states the assumption used to reconstruct it.

## Build

Run `latexmk -pdf summary.tex` for the notes or `latexmk -pdf exams.tex exams_solutions.tex` for both exam editions. The summary plots are in [figures/](figures/). The [worked solutions](exams_solutions.tex) load the [shared questions and diagrams](exams.tex). Rebuild both PDFs after changing a question.

## Notes for editing

- Follow the lecture notation. Use `\Xall` for the full variable set, `\bX` and `\bE` for groups of variables, and `\Pa`, `\NonDesc`, `\indep` and `\given` for parents, non-descendants, independence and conditioning. Superscripts such as `x^0` label values. Parenthesised superscripts such as `x^{(2)}` index time in chapter 6.
- The optional local `scripts/` folder holds the numerical checks. `compute.py` enumerates student-network queries and checks inference tables, `compute5.py` and `compute5b.py` check learning examples, and `compute6.py` checks the car's forward and backward passes. Chapter 4's sampling counts come from fixed-seed runs in `sim.py`.
- The plot scripts use the course palette. For example, from this folder `python3 scripts/figs6.py figures` regenerates the car plots. The committed figure files are all that the LaTeX build needs as image inputs.
