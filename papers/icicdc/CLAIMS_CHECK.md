# CLAIMS_CHECK for papers/icicdc/main.tex

> Note (2026-11-26): `papers/h2/` was removed from the working tree. Every `papers/h2/...` path below refers to commit `8bc6053` (restore with `git checkout 8bc6053 -- papers/h2`).

Sources: C = docs/h2/h2_confirmatory_results.md, A = docs/h2/h2_absolute.md, F = docs/h2/h2_fair.md, G = docs/h2/h2_statvariants.md, L = docs/h2/h2_literature_notes.md, M = papers/h2/method.tex and results.tex (design text), R = papers/h2/refs.bib.

| Claim / number in main.tex | Source (section) |
|---|---|
| Table I rows: effects, intervals, pilot column, p_Holm (plan) | C s1 and s2 |
| p_H8 column (0.0716, 0.3520, 1.0000, 0.0070, 0.0198, 0.0007); 5 of 8 under the plan, 3 of 8 under one family | A s3 |
| Reference orders 71.5 (8 robots), 102.8 (12) | A s1, s2 |
| Effects 1.85% and 4.30% of reference; 17% and 29% of C1's loss | A s2 |
| Pilot estimate drop-12 +5.8 shrank to +1.9 | C s1 |
| Selection on the pilot signal as explanation, not tested by the data | papers/h2 results.tex (confirmatory run) |
| Standard error 0.3 to 1.4 orders; upper ends +4.2 and +3.0 | A s6 |
| reroute +0.0 [-1.1,+1.1], -0.7 [-2.8,+1.4]; phantom_busy -0.1, -1.4 | C s3 |
| C1 detects 8% and 10% of reroute-attacked robots, C2 all but one (160/160, 239/240) | papers/h2 results.tex latency table (from docs/h2/h2_extra_analyses_conf.md s5); percentages are integers, not token-checked |
| C2 against C1 on random, fresh seeds: +4.1 [+1.6,+6.8], +1.1 [-0.9,+3.9]; not pre-specified as a replication | A s4 |
| Statistical detectors: 0 of 8 confirmed, smallest p_Holm 0.4374, C2s-both random 12 +3.0 [+0.0,+6.0] | G s1 |
| Latencies 6.8 to 9.6 (C2s), 58.5 to 59.5 (C2b), 61.5 and 60.5 (C1), cap 350 | papers/h2 results.tex (E1); values in G s2 random tables |
| Table II (primary family of the fair-baseline experiment); reading rule result +0.4 [-1.1,+1.7] within +-2.6; interval excludes differences above 1.7 | F s1, s2 |
| Persistence: +2.6 (4 ticks), +2.2 (8), +0.1 (15), -1.9 (30) at 12 robots; no benefit at 8 robots | F s3 |
| Drop: C1s(8) +0.0 [+0.0,+0.0]; C2 +0.5 [-0.2,+1.2], +1.9 [+0.2,+3.8] | F s5 |
| Table III and text: references 104.0, 103.9, 55.6, 73.0, 49.5, 58.7, 72.4; attacked orders; benefit on lost +8.2, +6.8, +3.5, +1.9; attacked minus C1 -40.1, -24.1, -19.4, -11.7 | F s3, s7 |
| False alerts per clean run 127.2, 67.9 (C1g), 1.0 (C1) at 12 robots | F s3 |
| Reference of C2 higher than C1 by 0.55 at 12 robots (confirmatory run) | A s5 |
| Design: 1,500 ticks, attack at tick 400 for 150 ticks, ceil(0.5N), N in {8,12}, map region, watchdog 10 ticks, timeout 60, stall persistence 8, rescue 2 ticks, motors killed every 20 ticks, 2,000 bootstrap resamples, 100,000 flips, Holm alpha 0.05 | M (method.tex) |
| Seeds: pilot 0-19 (20 pairs), confirmatory 20-59, statistical-detector 60-99, fair-baseline 100-139; pilot family of 16 tests not surviving Holm | M; papers/h2 results.tex (pilot) |
| Outcome and test changed after the pilot and before the new data; attacks chosen by pilot signal | M (timeline table, confirmatory paragraph) |
| One collapsed baseline flagged and kept in the fair-baseline experiment | F header; M |
| Related-work statements and reading status (Xu and Papanikolaou in full; Puccetti except tables and references; Tarapore abstract and introduction; Guo and Bonczek abstracts only; scoping search, one reviewer, two sources, databases not searched) | L s9-s11; papers/h2 related.tex; R |
| Papanikolaou: four robots, hospital fleet, one run per scenario in the text read | L s11 |
| Gong et al.: motion termination by an adaptive attacker in multirobot pickup and delivery | papers/h2 related.tex; title in R (full text not re-read here) |

## Automated number check
All 104 distinct decimal tokens in main.tex (comments removed) were compared as whole tokens with the text of docs/h2_*.md and results/h2/h2_cusum_fit.jsonl. Exceptions: none. Limits: the check shows presence in a source, not the right row. Integers and percentages (8%, 10%, 17%, 29%, seeds, counts, 5 of 8, 3 of 8) were checked by hand.

Rounding note: the h2 draft writes 1.9% and 4.3%; this paper uses 1.85% and 4.30% exactly as in docs/h2/h2_absolute.md s2.

## Evidence labels
Confirmatory: the two families of four of the confirmatory run, the primary family of eight of the statistical-detector experiment, the primary family of four of the fair-baseline experiment. Exploratory: the pilot and everything else. Table III is marked post hoc and exploratory.

## Open markers in the paper
[MISSING: confirm the author list] (LaTeX comment); [MISSING: archive of raw results with persistent identifier] (Section III-D).

## Wording to review
- "reproduces" is the label of the pre-specified reading rule; the text says so.
- "anomaly is necessary" rests on removal tests (family 2) and on the stall rule alone doing nothing on drop; sufficiency is stated as untested.
- The repository URL is kept from the h2 draft; it may identify the authors.

## Update after the first improvement round (2026-11-25)

- Added Fig. 1 (two panels, full page width) made by `analysis/icicdc_figures.py` from results/h2/h2_CONF.jsonl and results/h2/h2_H.jsonl with the repository's analysis functions
  (analysis/h2_conf.py family tests, analysis/h2_fair.py index, analysis/h2_ablation.py pairing); panel (a) repeats the eight confirmatory effects of Table I and panel (b) the stall-rule
  persistence sweep of the fair-baseline experiment (docs/h2/h2_fair.md section 3); dashed lines are the C2-against-C1 effects of docs/h2/h2_fair.md section 1.
- Added a short, self-contained description of the simulator in Section III-A (the paper is stand-alone and cites no other source for the simulator). The statements were checked against the code:
  one-tick channel latency (sim/config.py), the contents of a status report including the controller's intent to move (sim/robot.py), belief-based planning and the shared defences
  (replan or yield after 5 blocked ticks, adoption of a requeued task of a reconnecting robot, abort of a repositioning move after 5 blocked ticks; sim/config.py, sim/fleet_manager.py); no message authentication.
- The two effects are stated as about 1.9% and 4.3% of reference orders (the source tables print 1.85% and 4.30%, docs/h2/h2_absolute.md section 2).
- Author names in the author block are given as initials.
- The decimal-number check was rerun: no decimal number of main.tex is missing from docs/h2_*.md or results/h2/h2_cusum_fit.jsonl.
- Positioning edits (abstract, introduction, contributions, conclusion): wording only; the three evaluation pitfalls listed in the introduction are conceptual (no numbers). The number check was rerun: no
  decimal number of main.tex is missing from docs/h2_*.md or results/h2/h2_cusum_fit.jsonl.


- Stand-alone version (2026-11-25): every citation of and reference to the authors' earlier paper was removed from main.tex and refs.bib (the introduction paragraph about it, the contrast sentence in related work,
  and the opening of Section III-A). The paper now relies only on its own description of the simulator and on the nine remaining references.

- Clarity and form changes (2026-11-25), wording and layout only, no new numbers: a conditions table (Table I; contents from the definitions in Section III-B), a system diagram (Fig. 1, drawn in TikZ:
  robots send status messages to detectors, detectors emit alerts to a recovery layer, the recovery layer sends commands; attacks act on the robots; the conditions differ only in the detectors),
  a merged and reordered setting paragraph, the pre-specification subsection split into paragraphs, the discussion split into interpretation and two threat paragraphs, and American spelling.
  The decimal-number check was rerun: no decimal number of main.tex is missing from docs/h2_*.md or results/h2/h2_cusum_fit.jsonl.

- Venue-fit and polish changes (2026-11-25), no new numbers: shorter title ("Attack-Specific Detection and Recovery in Warehouse Robot Fleets: A Pre-Specified Simulation Study"); keywords tuned to
  the conference topics (cybersecurity, autonomous mobile robots, attack detection, recovery, intelligent automation, simulation); abstract shortened to about 200 words with the same numbers as the body (1.3 and 4.4 orders,
  about 1.9% and 4.3%, 3 of 8 and 5 of 8); abbreviation AMR defined in the introduction; "stall rule" defined; Holm's step-down correction named; a Data and Code Availability section and an Acknowledgment
  placeholder (visible [MISSING] markers) added; the availability sentence moved out of the methods; a table column width fixed. The decimal-number check was rerun: no decimal number of main.tex is missing from
  docs/h2_*.md or results/h2/h2_cusum_fit.jsonl.


- Table captions (2026-11-25): the verdict rule (confirmed if Holm-adjusted p < 0.05 and estimate positive; otherwise not confirmed, which does not show absence) added to the captions of the confirmatory table and the fair-baseline table. Wording only, no new numbers; recompiled, 5 pages, no overfull boxes or undefined references.

- References added (2026-11-25): Botta 2023, Rodriguez-Garcia 2025, Szvoren 2025, Basan 2024, cited from abstracts only (docs/literature/reference_check.md, docs/literature/related_work_draft.md); author first names, pages and DOIs are [MISSING] in refs.bib. No new numbers; 6 pages, no overfull boxes.
