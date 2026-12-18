# Overlap note (factual; the disclosure decision is for the authors)

> Note (2026-11-26): `papers/h2/` was removed from the working tree. Every `papers/h2/...` path below refers to commit `8bc6053` (restore with `git checkout 8bc6053 -- papers/h2`).

## With papers/h2 (the 28-page H2 draft)
- Status of that draft: its main.tex header calls it a "Draft of the H2 paper (arXiv preprint)". The project files do not record whether it has been posted anywhere; this should be checked against the venue's originality rule.
- Text: the ICICDC paper is a condensed rewrite. A mechanical comparison (comments and most LaTeX commands removed) found 30.5% of the 3,950 words of main.tex inside 8-word sequences that also occur in papers/h2/*.tex, and 42.9% inside 6-word sequences. The overlap is concentrated in the design description (simulator, attacks, conditions, actions, statistics, pre-specification) and in the limits paragraph. Abstract, introduction, research questions, related work, results prose, discussion and conclusion are newly worded, though they report the same findings.
- Results: every reported result is a result of the H2 draft; no result is new. Table I is the confirmatory table of h2 with a Holm-over-eight column added from docs/h2/h2_absolute.md. Table II is the primary-family table of the fair-baseline experiment of h2. Table III is a subset (12 robots, five conditions) of the h2 absolute-orders analysis, merged with the benefit column.
- Figures: none is used in the ICICDC paper; the h2 draft has seven.
- Not carried over: the pilot tables, the sensitivity experiments, the outcome-rule analysis, the detection-speed analysis (one sentence kept), the statistical-detector tables and the appendix.

## With the earlier study (reference 1, the first paper)
- The simulator, fleet manager, attack models and benchmark map are taken from it and cited. The four attacks are described in one sentence each. The introduction paraphrases one qualitative finding of that study (fast detection did not settle fleet outcomes) as the h2 draft states it; no number from it is used.
- Its text, results and figures were not compared mechanically (its source was not read for this task). Its reference entry still carries [MISSING: full proceedings title, publication status and pages].
- According to the h2 draft, the research question, the separation of detection from recovery, the confirmatory design and all results reported here are not in the earlier study.

## Other
- The repository URL (https://github.com/mad-7/AMR-project) appears in the h2 draft; the raw result archive is still [MISSING].

## Update after the positioning edits (2026-11-25)

The abstract, introduction, contributions, related-work closing sentence and conclusion were rewritten to frame the paper as an evaluation protocol and its application (identical recovery
actions, paired reference run, analysis fixed before the data, fair baseline, absolute-outcome check), and to state how it differs from the first study [1]. A new mechanical comparison with a
different tokenizer than the one used above (comments, math and LaTeX commands removed; letters only) gives 24.2% of the 3,768 words of main.tex inside 8-word sequences that also occur in
papers/h2/*.tex, and 36.5% inside 6-word sequences. The two counts are not directly comparable, because the tokenizers differ. The results, tables and the persistence figure are still those of the long H2
manuscript. The decision on disclosure is the authors' (see the comment at the top of main.tex).
