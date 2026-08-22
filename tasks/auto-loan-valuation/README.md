# terminal-bench/auto-loan-valuation

Fit loan-level PD, prepayment, curtailment, and LGD (default-type, repo, and
recovery) models from a synthetic auto-loan performance panel, then value a
held-out loan pool against a hidden ground-truth data-generating process.

## Layout

| Path | Purpose |
|---|---|
| `instruction.md` | The agent-facing task brief. |
| `task.toml` | Task config + metadata (separate verifier, agent timeout 9000s). |
| `environment/` | Agent container: `Dockerfile` + `data/` (7 input CSVs mounted at `/app/inputs`). |
| `solution/` | Oracle reference solution (`solve.sh` → `solve.py`). Fits from training data only; never sees the DGP. |
| `tests/` | Separate-verifier image. `dgp_truth.py` is the hidden answer key; `test_outputs.py` grades agent output vs. the true expected-value projection. |
| `RESULTS.md` | Commands, configs, and results for every required check and trial, plus failure analysis. |

## What the agent must produce

Two files under `/app/output/`:

- `pool_summary.csv` — one row of pool-wide totals.
- `loan_level_valuation.csv` — one row per valuation-pool loan.

Both with columns `cumulative_interest, cumulative_loss, npv_profit,
cumulative_prepayment_curtailment`.

## Verification

The verifier runs in a separate container built from `tests/Dockerfile`. It
computes the true expected-value cash-flow projection for every valuation-pool
loan directly from the hidden DGP (`tests/dgp_truth.py`, baked only into the
verifier image), then compares the agent's output at both the per-loan level
(generous tolerance) and the pool-aggregate level (tighter relative tolerance).
The ground truth is never present in the agent container.

## Check & trial results

See [`RESULTS.md`](RESULTS.md) for the full command/config/result log and the
model failure analysis.
