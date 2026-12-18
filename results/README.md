# Results

Raw run rows, one JSON object per line. Files are never edited by hand; runs are deterministic from `(config, seed)`.

| Folder | Contents | Tracked in git |
|---|---|---|
| `h2/` | stages A to H, the confirmatory run `h2_CONF.jsonl`, the CUSUM fit `h2_cusum_fit.jsonl` (about 60 MB) | yes |
| `h1/` | `main_v3.jsonl` from the earlier impact study, used only by `experiments.verify_legacy` | yes |

Seeds already used: H1 main 0-4; pilot 0-19; confirmatory 20-59; stage G 60-99; stage H 100-139; detector fit and
check 1000-1019.
