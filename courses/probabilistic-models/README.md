# Probabilistic Models

[Read the study notes (PDF)](summary.pdf) · [LaTeX source](summary.tex)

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

For group revision, try **The Blank Projector** at the end of the PDF. Draw the graph together, commit to a prediction, then check the worked solutions on the next page. It is an original practice case. The chapter checklists and worked examples give more targeted practice.

## Lecture scope and examples

- In set 05a, slide 39 emphasises the concepts behind Bayesian estimates. In set 05b, slides 9–22 and 65–69 carry the “Ignore for Exam” marking for WS 2026. Slide 70 still lists the broad strategies and the idea of an independence test. Chapter 5 distinguishes the overview from the marked details.
- Chapter 4 uses fixed-seed sampling runs alongside exact probabilities. Chapter 6 adds a two-state car with explicit transition and observation probabilities so that filtering and smoothing can be checked by hand.
- The ALARM diagram redraws the blood-pressure part of the network on slide 44 of set 03. The full model is available from the [Bayesian Network Repository](https://www.bnlearn.com/bnrepository/discrete-medium.html#alarm).

## Build

Run `latexmk -pdf summary.tex` in this folder. The plots are in [figures/](figures/). The network diagrams are drawn in the LaTeX source. Commit the rebuilt PDF with any source or figure changes.
