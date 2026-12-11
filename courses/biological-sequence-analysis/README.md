# Biological Sequence Analysis

[Read the study notes (PDF)](summary.pdf) · [LaTeX source](summary.tex)

English study notes for the JKU lecture *Biological Sequence Analysis* (365.060, WS 2026/27). They assume a computer science background and introduce the biology needed to read alignments, score them and interpret database matches.

Chapters 1–16 cover all eight available lecture sets. Chapters 17–19 preview phylogenetics, HMMs and AI-based sequence models. They include the concepts needed for the checkpoint problems. Chapters 10–16 use the slides and lecture script. The earlier chapters also draw on the recordings.

## Chapters and lectures

| Chapter | Topic | Lecture |
|---------|-------|------------------------------------------|
| 1 | Why sequence analysis? Motivation | VO01 `VO01_bio-intro-1` |
| 2 | Biology I: cell, central dogma, DNA, RNA | VO01 `VO01_bio-intro-1` |
| 3 | Biology II: proteins, transcription, translation, splicing | VO02 `VO02_bio-intro-2` |
| 4 | Alignments, similarity and evolution | VO03 `VO03_scoring-1` |
| 5 | Scoring alignments: basics and DNA | VO03 `VO03_scoring-1` |
| 6 | Log-odds scores | VO03 (end) and VO04 `VO04_scoring-2` |
| 7 | PAM matrices | VO04 `VO04_scoring-2` |
| 8 | BLOSUM matrices, choosing a matrix | VO04 `VO04_scoring-2` |
| 9 | Tools in practice (UniProt, BLAST, AlphaFold, ChimeraX, METTL3 case) | VO04 `VO04_scoring-2_add-ons` |
| 10 | Gaps and dotplots | VO05 `VO05_pairwise-alignment-1` |
| 11 | Global alignment: dynamic programming, Needleman–Wunsch | VO05 `VO05_pairwise-alignment-1` |
| 12 | Local alignment, affine gaps, banded and end-to-end alignment | VO05 `VO05_pairwise-alignment-1` |
| 13 | Fast database search: FASTA, BLAST, BLAT | VO06 `VO06_pairwise-alignment-2` |
| 14 | Significance: homology, E-values, PSI-/PHI-BLAST, limits | VO06 `VO06_pairwise-alignment-2` |
| 15 | Multiple sequence alignment I: uses and scores | VO07 `VO07_multiple-alignment-1` |
| 16 | Multiple sequence alignment II: algorithms, profiles, PSSMs | VO07 (end) and VO08 `VO08_multiple-alignment-2` |
| 17 | Reading a tree, LUCA and approaches to inference | VO08 slides 27–30 (preview) |
| 18–19 | HMMs, DNA self-supervision, Transformers, FIM and $k$-mer spectra | Preview of selected topics |
| Appendix A | Checkpoint problems and worked answers | Student recollections |

## Use the notes with the exercises

| Exercise sheet | Where to practise |
|---|---|
| UE01 | DNA strands and reverse complement (§2.3), DNA palindromes (§10.2), motif notation (§14.4) |
| UE02 | Dotplot windows (§10.2) and mutation counts along a tree (§7.3) |
| UE03 | Template strand and reading frames (§3.5–3.7), BLOSUM clustering and pair counts (§8.2–8.3) |
| UE04 | Needleman–Wunsch (ch. 11) and the four linear/affine global/local variants on the same pair (ch. 12) |
| UE05 | Database tools (ch. 9), search variants (ch. 13), interpreting and documenting hits, PSI-BLAST (ch. 14) |

## Study priorities from two recollections

Two student recollections provide additional practice. One identifies the third sitting in WS24. The other gives no sitting, and several prompts coincide, so the two accounts may describe the same sitting. Use the outlined star **☆** to find recalled topics. The filled star **★** records course emphasis. The recollections provide neither an official syllabus nor a complete set of questions or answer choices.

| Topic | What to practise | Where |
|---|---|---|
| Core biology | Explain Crick’s dogma and the usual expression route, complementary strands, codons, synonymous substitutions, indels and structural similarity. | Chapters 2–4 |
| Substitution matrices | Build a BLOSUM matrix from blocks. Explain what the number controls and what it says about clustering. | Chapter 8 |
| Pairwise alignment | Fill a global score table, trace all ties, read the KEIN/ENDE path and distinguish global from local alignment. | Chapters 11–12 and Appendix A |
| BLAST | Explain word hits, heuristic extension and local alignments. | Chapter 13 |
| Multiple alignment | Score all six row pairs of a four-row column. | Chapter 15 and Appendix A |
| Tree distances | Interpret the path metric and check a zero-length edge. | Chapter 17 and Appendix A |
| HMMs | Sum over paths for observation likelihood. Explain what Viterbi returns when paths tie. | Chapter 18 and Appendix A |
| Sequence models | Compare self-supervision, causal and bidirectional attention, fill-in-the-middle and $k$-mer spectra. | Chapter 19 |

Appendix A groups the overlapping calculations by topic. The first recollection supplies the HMM parameters, sum-of-pairs scores and AGG/AG scoring scheme. The KEIN/ENDE scoring parameters and the matrix traceback were missing. The two versions of the tree problem swap its distance labels, so the appendix works through each version. The TCT/TTCTT score uses an explicitly stated practice assumption. Multiple-choice fragments are covered through the underlying concepts.

## Figures and data

All eleven original figure placeholders are filled. New diagrams show the transcription direction and how to read branch order in a phylogenetic tree. The cell, nucleotide, DNA packing and fruit-fly rearrangements are explanatory drawings. The fly panels illustrate the pattern in VO05 slide 28 without claiming measured coordinates. The crystallin alignment is a motif-anchored excerpt from the nine VO08 sequences.

- [wwPDB archive data](https://www.rcsb.org/pages/policies) (CC0) provided the coordinates for hemoglobin (4HHB), PCNA (1AXC), the bacterial clamp (1MMI) and TIM (8TIM).
- [UniProt](https://www.uniprot.org/help/license) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) provided myosin-4 (P02566) for the self-dotplot and TIM sequences P60174, P00942 and P0A858 for the alignment excerpt.
- The insulin drawings use [AlphaFold DB](https://alphafold.ebi.ac.uk/) models P01308 and P01317, version 6, © DeepMind Technologies Limited, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [Jumper et al. (2021)](https://doi.org/10.1038/s41586-021-03819-2). The overlay is an independent least-squares fit on the 51 hormone residues. It does not reproduce a ChimeraX session.

## Notes for editing

- The notes combine the slides with what was said in the recordings, but the PDF reads as standalone notes. It does not refer to slides, recordings, lecturers, exercise sheets or course organisation (see the [house style](../../docs/style-guide.md)). Use ★ (`\keystar`, `\titlestar`) for course emphasis and ☆ (`\recallstar`) for student recollections. The source of each chapter is kept in the LaTeX comments and in the table above.
- Slide errata are corrected in the PDF without pointing at the slide. For readers who compare with the slides:
  - one slide gives 500 Earth–Sun round trips for the stretched-out DNA; 200 matches the cell count (VO01)
  - the genome diagram distinguishes transposable-element DNA from its retroviral subset (VO01 slide 55)
  - the shift alignment ACGA- scores −8, not −7, and the ungapped opening alignment has 3 matches, not 2 (VO03)
  - Dayhoff's database was PIR, not the PDB
  - NCBI does not run the PDB
  - "1 PAM ≈ 1 million years" is only a rough simplification
  - "one gap eliminates six mismatches": there is one gap in each row, and one T/G mismatch remains (VO05 slide 4)
  - the swapped left/up output rule and two cells of the SEND/AND Needleman–Wunsch matrix (VO05 slide 53)
  - the "two paths lead to −18" remark in the THISLINE/ISALIGNED example (VO05 slide 46)
  - the BLAST word list for RQCSAGW (threshold > 8 vs ≥ 8, missing HC, s(S,Q) = 0; VO06 slide 12)
  - `[AS]` means Ala or Ser, not Ala or Gly; FASTA dates from 1988 (FASTP 1985, Wilbur–Lipman 1983); reversing the insulin segment gives EVLHS, not EVHLS (VO06 slides 43, 6 and 50)
  - 19/22 positives round to 86%, not 90%; the log2 N next to the entropy question is the surprise of the rare letter, not the column entropy (VO07 slides 13 and 31)
  - VO07 slide 33 leaves costs unspecified. Unit costs give 14 and 15 for its two MSAs.
  - the extreme-value result concerns a maximum segment score (VO08 slide 22)
- PAM is written with rows = "from" (rows sum to 1). The slides use the transposed convention; the scores are the same. The slides call the traceback matrix B (with Ω for "done"); the notes use T and mention B.
- All worked numbers were re-computed by script:
  - the log-odds example
  - the three-letter PAM example, including 10/50/100/250 PAM and the identity-decay curve
  - the Markov chain powers
  - the BLOSUM toy block NF/NF/DF and the column-counting example
  - the insulin BLAST statistics (84/110 identical, 86/110 positives, 5 gaps)
  - the gap-penalty examples and the three RKFF alignments (all optimal for their settings)
  - the dynamic-programming matrices (SEND/AND, THISLINE/ISALIGNED, global vs local), affine scores and the four UE04 alignment cases
  - the X-drop example, the BLAST neighbourhood words and the twilight-zone curve
  - the profile and PSSM, the consensus/entropy/SP scores, the 2/N table
  - the guide tree and the center-star example (SP cost 42 vs exact optimum 39)
## Build and length

Run `latexmk -pdf summary.tex` from this course folder. The December 11 review condensed checklists and adjusted figure placement to remove short spill pages. This was a layout pass. The two recollections guide study emphasis. An exam-driven trim review still needs a confirmed scope. See the [house style](../../docs/style-guide.md).

## How to help

Contributions are welcome even when there is no specific task listed. Good places to help:
- Fix errors, typos, broken formulas, or unclear explanations — especially in the biology chapters.
- Add examples, figures, or exam questions where they make a topic easier to study.
- Recompile and commit the PDF after changing a `.tex` file, if you can.

Open an issue if you are unsure; open a pull request directly for small fixes.
