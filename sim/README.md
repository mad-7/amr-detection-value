# AMR fleet cyberattack simulator

This folder holds the simulator library. Batch runners are in `experiments/`, tables and figures in `analysis/`, tests in `tests/`.

Run from the repo root (stdlib only, Python >= 3.10).

```
python -m experiments.h2_experiments --preset smoke --dry-run
python -m unittest discover -s tests -t .                                     # tests (~90 s)
```

Tick order: attacks -> deliver messages -> fleet manager (belief, watchdog, route monitor, recovery,
allocation, planning) -> robots move (local safety layer) -> status messages -> ground-truth metrics.

## Task models
- `scen` (default of `SimConfig`): benchmark start/goal pairs over the whole map. Little congestion.
- `flow` (`flow_config(...)`, used by the experiments): pick in storage aisles, deliver to 6 packing
  stations, region x<100, y<33. Throughput saturates with fleet size (congestion), so fleet size matters.

## Attacks (`attacks.py`) - knobs: `mode`, `prob`, `seed`
| Scenario | Modes |
|---|---|
| S1 `comm_loss` | `drop`, `delay` |
| S2 `false_status` | `phantom_idle`, `phantom_busy` |
| S3 `sensor_manipulation` | `position_noise`, `phantom_obstacle`, `missed_obstacle` (inert unless conflicts already exist) |
| S4 `command_injection` | `hijack`, `duplicate`, `invalid`, `reroute` (use `period=1`; idle windows last 1-2 ticks) |
| S5 `manager_outage` | - |
| S6 `actuation_stop` (motion termination, cf. Gong 2025) | `random`, `adaptive` - every `period` ticks (default 20) up to `n_victims` robots are frozen until a rescuer reboots them; `adaptive` picks victims by predicted damage (robots far along their task, carrying the item, and far from other robots) |

## Manager defences / recovery (all in `fleet_manager.py`)
heartbeat watchdog (`offline`), task-mismatch detection + abort (`anomaly`), route-deviation monitor
(`deviation`), replan of robots blocked >= 5 ticks, head-on `yield` to a junction, re-adoption of requeued
tasks after reconnect, parking bays so idle robots do not sit on stations, stall detection (`stall`:
robot wants to move, nothing blocks it, position unchanged for 8 ticks) with rescue dispatch (cheapest robot
stands next to the victim for 2 ticks = hard reboot by contact; a busy rescuer abandons its task, which is
requeued; `rescue_on_stall=False` disables it). `replan_on_block=False`
disables replanning (recovery-mode factor).

## Evaluation (`evaluate.py`, `resilience.py`)
Every attack run is paired with a no-attack baseline of the same config/seed. Outputs: detection time
(first `offline|anomaly|deviation` after attack start), recovery time (ticks after the attack ends until
trailing-100-tick throughput >= 80% of baseline for 60 ticks), normalized resilience index, and the 0-100
score (weights 0.35/0.25/0.20/0.15/0.05; detection dropped and weights renormalized for the manager
outage and for inert attacks; safety veto caps the score at 60 if the attack adds collisions).
Thresholds (`EvalParams`: RTO 300, detect target 30, safety budget 10 events/100 tasks) are
assumptions - vary them in a sensitivity analysis.

## H2 study (detection vs recovery; plan in `docs/h2/h2_study_plan.md`)
Config: `trigger_mode` (`legacy` default = first study, bit-identical; `generic` = watchdog + no-progress timeout
`generic_timeout`; `ids` = generic + attack-specific alerts), detector controls `alert_delay`, `fnr`, `fpr`
(`sim/alerts.py`, `FleetManager._raise/_act`), benign `packet_loss`. Attack knobs via `cell["atk"]`
(`prob`, `period`, `n_victims`); `unstarted_timeout` delays the base protocol's requeue of tasks whose command never started
(default `None` = immediate, the original behaviour; stage R). Ground truth: `Attack.tamper_log`; labelled counters in `sim/labels.py`
(`alert_stats`, stored in every row as `alert_stats` / `base_alert_stats`).
```
python -m experiments.verify_legacy results/h1/main_v3.jsonl                      # legacy mode == stored rows, bit for bit (8 cells)
python -m experiments.h2_experiments --preset A --seeds 20 --dry-run           # design + cost estimate (A, B, C, D, T, R, all, smoke)
python -m experiments.h2_experiments --preset A --seeds 20 --workers 7 --out results/h2/h2_A.jsonl   # only results/h2/h2_*.jsonl allowed
python -m analysis.h2_report results/h2/h2_A.jsonl --preset A --seeds 20       # integrity, tables, figures (docs/h2_*)
```
`results/archive/h2_smoke.jsonl` is a pipeline test (16 tiny runs), not a result.
