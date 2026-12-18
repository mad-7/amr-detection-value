# Does attack-specific detection improve warehouse AMR fleet recovery? (H2)

A warehouse fleet of autonomous mobile robots is attacked, and two conditions trigger **exactly the same recovery
actions**: generic failure handling (C1: heartbeat watchdog and no-progress timeout) and C1 plus monitors written for
the attacks (C2). Only the trigger differs. This repository holds the simulator, the experiment designs, the analysis
plans fixed before each run, the analyses and the paper draft.

**Status:** research draft, not yet submitted.

## Main findings (confirmatory run, 40 new seeds; `docs/h2/h2_confirmatory_results.md`)

- C2 lost fewer orders than C1 in 2 of 4 comparisons: message drop at 8 robots and a random actuation stop at 12 robots
  (1.3 and 4.4 orders per run, about 1.9% and 4.3% of reference orders).
- A stall rule alone reproduced the benefit on the random stop at 12 robots and did nothing for message drop, where the
  task-mismatch monitor is necessary.
- A short blockage-unaware timer looked best on orders lost only because its own reference run was degraded.

The results come from a simulation with one layout and one task model.

## Layout

| Folder | Contents |
|---|---|
| `sim/` | simulator library (standard library only) |
| `experiments/` | `h2_experiments` (stages), `stat_detector` (CUSUM fit), `h1_experiments` (cell runner they build on) |
| `analysis/` | result files to tables and figures |
| `tests/` | unit and pipeline tests |
| `data/benchmark/` | MovingAI warehouse map and scenario files |
| `results/` | raw run rows (JSON lines); see `results/README.md` |
| `docs/h2/` | study plan, pre-specifications (`*_plan.md`), generated results, figures |
| `papers/` | the ICICDC paper and the NCITIS-26 extended abstract |

## Quick start

Python 3.10 or newer. The simulator needs no third-party packages; figures need `pip install -r requirements-analysis.txt`.

```powershell
python -m experiments.verify_legacy results/h1/main_v3.jsonl
python -m experiments.h2_experiments --preset A --seeds 20 --dry-run
python -m unittest discover -s tests -t .
```

The first command re-simulates 8 cells of the earlier impact study and checks that the default (`legacy`) mode of the
simulator still matches them bit for bit. The tests take a few minutes.

## Reproduce the results

The raw rows are in `results/h2/`. These commands show how they were produced; the runner is resumable, so to
simulate from scratch (many hours of computing) give a new output file.

```powershell
python -m experiments.h2_experiments --preset A --seeds 20 --workers 7 --out results/h2/h2_A.jsonl
python -m analysis.h2_report results/h2/h2_A.jsonl --preset A --seeds 20
python -m experiments.h2_experiments --preset CONF --seeds 40 --workers 7 --out results/h2/h2_CONF.jsonl
python -m analysis.h2_conf results/h2/h2_CONF.jsonl --pilot results/h2/h2_A.jsonl
```

The other stages and their analysis commands are listed at the top of `experiments/h2_experiments.py` and of each
`analysis/h2_*.py` file.

## Build the paper

```powershell
cd papers/icicdc
latexmk -pdf main.tex
```

## References

The benchmark map is from MovingAI (Stern et al., 2019).

## License

No license has been chosen yet. Until one is added, all rights are reserved by the authors.
