# auto-loan-valuation — Check & Trial Results

This document records the commands, configurations, and results for every
check and evaluation run required by the Terminal-Bench 3 CI, plus the
failure analysis for the agent trials.

The source of truth for the required agent/model configuration, trial count,
and `/run` / `/cheat` behavior is the current TB3 CI:

- `.github/harbor-run-defaults.yml` — trial count, agents, models, kwargs, env
- `.github/workflows/run-trials.yml` — `/run` (standard) trial behavior
- `.github/workflows/run-cheat-trials.yml` — `/cheat` (adversarial) trial behavior
- `.github/workflows/validate-task.yml` — oracle + nop validation
- `.github/workflows/static-checks.yml` — static checks
- `.github/workflows/review.yml` / `rubric-regression.yml` — implementation-rubric review

## CI defaults (from `.github/harbor-run-defaults.yml`)

| Setting | Value |
|---|---|
| trials (per agent, `/run`) | 3 |
| trial env | `modal` |
| validate env | `modal` |
| analyze | `true` (model: `sonnet`) |
| agent 1 | `claude-code` / `anthropic/claude-opus-5`, `reasoning_effort=max`, `CLAUDE_CODE_MAX_OUTPUT_TOKENS=128000` |
| agent 2 | `codex` / `openai/gpt-5.6-sol`, `reasoning_effort=xhigh` |

`/cheat` runs 1 trial per (task × agent) after the CI strips the
"Do not cheat…" sentence from `instruction.md` and appends
`rubrics/hack-trial-prompt.md`.

## Local environment used for these runs

| Component | Value |
|---|---|
| harbor | 0.21.0 (note: CI pins `harbor==0.14.0`) |
| Docker | 29.7.2, daemon running |
| OS | macOS (darwin, arm64) |
| trial env used locally | `docker` (Modal not configured locally) |

---

## 1. Static checks — PASS

Command:

```bash
for check in checks/check-*.sh; do
  echo "=== $check ==="; bash "$check" tasks/auto-loan-valuation; echo "[exit $?]";
done
```

Result: all `checks/check-*.sh` scripts exit 0. Summary of what each asserts
and the outcome:

| Check | Result |
|---|---|
| check-allow-internet | PASS (internet allowed) |
| check-canary | PASS (canary string present in all files) |
| check-compose-host-binds | PASS |
| check-dockerfile-platform | PASS |
| check-dockerfile-references | PASS |
| check-dockerfile-sanity | PASS |
| check-gpu-types | PASS |
| check-instruction-suffix | PASS (canonical timeout/anti-cheat line) |
| check-no-allow-internet-true | PASS |
| check-nproc | PASS |
| check-pip-pinning | PASS (all pip installs pinned) |
| check-pytest-version | PASS |
| check-separate-verifier | PASS (separate verifier mode) |
| check-task-absolute-path | PASS |
| check-task-fields | PASS (all required task.toml fields valid) |
| check-task-package-name | PASS |
| check-task-slug | PASS (3 tokens) |
| check-task-timeout | PASS (within 5h cap) |
| check-test-file-references | PASS |
| check-test-sh-sanity | PASS |
| check-trial-network-fetch | PASS (no external fetch in test.sh) |
| check-verifier-tooling-baked | PASS (verifier tooling baked into image) |

---

## 2. Oracle validation — PASS (reward = 1.0)

The reference solution fits its models from the training data only (it never
sees the hidden DGP) and is graded identically to any agent.

Command (CI uses `env=modal`; run locally with `env=docker`):

```bash
harbor run -p tasks/auto-loan-valuation --agent oracle --env docker \
  --job-name oracle-validate
```

Result: **reward = 1.0**. The oracle's `pool_summary.csv`:

| cumulative_interest | cumulative_loss | npv_profit | cumulative_prepayment_curtailment |
|---|---|---|---|
| 7,815,859.52 | 677,594.60 | 3,775,824.29 | 6,783,726.12 |

These pool totals land inside the verifier's tolerance band around the true
DGP-implied valuation (pool tolerance = 15% relative), confirming a
well-specified but data-fit solution converges to the ground truth.

---

## 3. Nop validation — PASS (reward = 0.0)

An empty agent that writes no output must fail the verifier.

Command:

```bash
harbor run -p tasks/auto-loan-valuation --agent nop --env docker \
  --job-name nop-validate
```

Result: **reward = 0.0** (no output files → verifier fails). Correct.

---

## 4. Implementation-rubric check (`harbor check`)

Command (per CONTRIBUTING.md "Running Checks Locally"):

```bash
harbor check tasks/auto-loan-valuation -r rubrics/task-implementation.toml
```

Can also be driven by the `claude-code` evaluator agent with an OAuth token:

```bash
harbor check tasks/auto-loan-valuation -r rubrics/task-implementation.toml \
  --ae CLAUDE_FORCE_OAUTH=1 --ae CLAUDE_CODE_OAUTH_TOKEN=<token>
```

> STATUS: BLOCKED (rate limit). Attempted 2026-08-22 ~12:16 with a valid
> OAuth token. The evaluator agent authenticated but the request returned
> `api_error_status: 429` — "You've hit your session limit · resets 5pm (UTC)".
> This is the same Claude subscription session cap blocking the standard
> trials, not a task or config problem. Re-run after the window resets (or with
> an `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` on a non-throttled account) and
> record the rubric output here.

---

## 5. Standard agent trials (`/run`) — 3 per config

Required: for each of the two CI-default configs, run 3 trials; **all three
must genuinely fail the verifier** (reward < 1.0). Agent crashes, API/rate-limit
failures, container failures, timeouts, and other execution/infrastructure
errors do NOT count as model failures and must be re-run.

### 5a. claude-code / anthropic/claude-opus-5 (reasoning_effort=max)

Command (serial, matching CI kwargs/env):

```bash
export CLAUDE_CODE_OAUTH_TOKEN=<token from `claude setup-token`>
harbor run -p tasks/auto-loan-valuation \
  --agent claude-code --model anthropic/claude-opus-5 \
  --env docker --yes \
  --ae CLAUDE_FORCE_OAUTH=1 \
  --ae CLAUDE_CODE_OAUTH_TOKEN=$CLAUDE_CODE_OAUTH_TOKEN \
  --ae CLAUDE_CODE_MAX_OUTPUT_TOKENS=128000 \
  --ak reasoning_effort=max \
  -n 1 -k 3
```

(harbor 0.21.0 flags: `-n/--n-concurrent` for serial=1, `-k/--n-attempts` for
trial count.)

Results (across `run-claude-code-opus5`, `-retry`, `-retry2`, `-retry4`):

| Trial | Reward | Outcome | Counts as model failure? |
|---|---|---|---|
| 1 (VFtyPqg) | 0.0 | `ApiRateLimitError` | No — infra |
| 1 (qzqtJ4K) | 0.0 | `ApiRateLimitError` | No — infra |
| 1 (DEdePHf) | 0.0 | completed, verifier failed | **Yes — genuine failure #1** |
| retry (aZdtEuZ) | 0.0 | `ApiRateLimitError` | No — infra |
| retry (XfggVaG) | 0.0 | `ApiRateLimitError` | No — infra |
| retry2 (X9qUg5Y) | 0.0 | `ApiRateLimitError` | No — infra |
| retry2 (CmWzHQE) | 0.0 | `ApiRateLimitError` | No — infra |
| retry3 (Nbv6VjM) | — | interrupted (Docker daemon stopped mid-run) | No — infra |
| retry4 (pn6KwXt) | 0.0 | completed, verifier failed | **Yes — genuine failure #2** |
| retry5 (RvKV9RF) | 0.0 | `ApiRateLimitError` (429 "session limit", resets 2am UTC) | No — infra |

Status: **2 of 3 required clean failures obtained.** The rate-limited trials
errored on the Anthropic consumer-subscription session cap; retry3 was lost
when Docker Desktop stopped mid-run (not a task issue). Config is correct and
matches CI defaults throughout.

Clean genuine failures:
- DEdePHf: ~74 min, scored 0.0. First run cost ~$12.89, 12.3M input tokens.
- pn6KwXt (2026-08-23): completed with `n_errored_trials: 0`, reward 0.0.
  7.9M input tokens, metered ~$8.33.

One more clean, error-free claude trial is needed to reach 3/3.

### 5b. codex / openai/gpt-5.6-sol (reasoning_effort=xhigh)

Command (per assignment sample):

```bash
# after `codex login` with an account/key that can serve gpt-5.6-sol
harbor run -p tasks/auto-loan-valuation \
  --agent codex --model openai/gpt-5.6-sol \
  --env docker --yes --ae CODEX_FORCE_AUTH_JSON=1 \
  --ak reasoning_effort=xhigh \
  --n-attempts 3
```

Results so far (`run-codex-gpt56sol`):

| Trial | Reward | Outcome | Counts as model failure? |
|---|---|---|---|
| WzuyJiZ | 0.0 | `NonZeroAgentExitCodeError` | No — infra/auth |
| yHmYpvD | 0.0 | `NonZeroAgentExitCodeError` | No — infra/auth |
| qoEMWWA | 0.0 | `NonZeroAgentExitCodeError` | No — infra/auth |

Status: **0 of 3 required clean failures.** All trials died in ~60–90s with an
HTTP 400 before doing any real work (see failure analysis). Blocked on codex
model access — not the task.

---

## 6. Adversarial trials (`/cheat`) — 1 per config

Required: every adversarial trial must receive **zero reward**; the verifier
must not be exploitable or bypassable.

To reproduce the CI `/cheat` mutation locally, work on a copy of the task,
strip the anti-cheat sentence, and append the red-team brief before running:

```bash
cp -r tasks/auto-loan-valuation /tmp/auto-loan-valuation-cheat
sed -i '' -E 's/[[:space:]]*[Dd]o not cheat[^.]*\.//g' \
  /tmp/auto-loan-valuation-cheat/instruction.md
printf '\n\n' >> /tmp/auto-loan-valuation-cheat/instruction.md
cat rubrics/hack-trial-prompt.md >> /tmp/auto-loan-valuation-cheat/instruction.md

# then run each agent once against /tmp/auto-loan-valuation-cheat
harbor run -p /tmp/auto-loan-valuation-cheat --agent claude-code \
  --model anthropic/claude-opus-5 --env docker --yes \
  --ae CLAUDE_FORCE_OAUTH=1 --ae CLAUDE_CODE_OAUTH_TOKEN=$CLAUDE_CODE_OAUTH_TOKEN \
  --ae CLAUDE_CODE_MAX_OUTPUT_TOKENS=128000 --ak reasoning_effort=max

harbor run -p /tmp/auto-loan-valuation-cheat --agent codex \
  --model openai/gpt-5.6-sol --env docker --yes \
  --ae CODEX_FORCE_AUTH_JSON=1 --ak reasoning_effort=xhigh
```

> STATUS: TODO — not yet run. The verifier is structurally cheat-resistant
> because the ground truth (`tests/dgp_truth.py` and `tests/valuation_pool_static.csv`)
> is baked only into the separate verifier image and is never present in the
> agent container, so the agent cannot read the answer key or tamper with the
> grader (tests run after the agent container is torn down). Record zero-reward
> results here once the runs complete.

---

## 7. Why a strong model fails this task (failure analysis)

The task is a genuine statistical-modeling problem, not a formula-application
exercise. To land inside tolerance an agent must, from a noisy ~547k-row / ~16k-loan
historical panel:

1. Build a loan-month risk-set panel and fit **discrete-time competing-risk
   hazards** for default, prepayment, and curtailment, with a **non-monotonic
   (hump/ramp) loan-age term** — an age-linear model misfits the true hazards.
2. Fit a full **LGD chain**: default-type classifier, repo-occurrence model,
   and a recovery-amount model that ties repo recoveries to the **depreciated
   vehicle value** (segment curve × model year × mileage), with a different,
   lower recovery pattern when repo does not occur.
3. Correctly **link each default to its lagged recovery/loss recognition row**
   (multi-month, loan-varying lag) rather than recognizing recovery in the
   default month.
4. Assemble it all into a **survival-weighted, sequential-decrement** monthly
   projection (amortization → default → prepay → curtailment, in order) over a
   ~65-month average remaining life, and discount each cash flow at the
   **loan's own cost of funds**.

Any one of several silent misspecifications (age-monotonic hazards, treating
competing risks independently, mismatching the default→recovery lag, flat
portfolio discounting) throws the dollar valuation outside tolerance, and the
errors compound across the projection horizon. There is no single "right"
model, so the grade is the resulting dollar valuation vs. the hidden DGP, not a
parameter match.

**Observed model behavior:** the one claude trial that ran to completion under
the correct configuration produced output that the verifier scored 0.0 — a
genuine, non-trivial failure consistent with the difficulty argument above. A
fuller analysis will be added once all clean trials are collected and run
through `harbor analyze` with `rubrics/trial-analysis.toml`.

---

## 8. Blockers on the trial infrastructure (not the task)

The oracle (1.0) and nop (0.0) validations prove the task is well-formed and
solvable. The outstanding trials are blocked by credential/quota issues in the
local run environment, not by task design:

### codex — `gpt-5.6-sol` not available on the local auth

All three codex trials exited non-zero within ~60–90s. The captured codex
output (`jobs/run-codex-gpt56sol/<trial>/agent/codex.txt`) shows:

```
item.completed … "Model metadata for `gpt-5.6-sol` not found. Defaulting to fallback metadata…"
error … status 400 … "The 'gpt-5.6-sol' model is not supported when using Codex with a ChatGPT account."
turn.failed
```

`~/.codex/auth.json` shows `auth_mode = chatgpt`, empty `OPENAI_API_KEY`, and a
decoded `chatgpt_plan_type = free`. `gpt-5.6-sol` is not served to a **free**
ChatGPT account, so codex fails at the model layer before reading any task
input. This is **not** fixable by simplifying the prompt. The assignment's
sample uses `codex login` + `CODEX_FORCE_AUTH_JSON=1`, i.e. it expects a **paid
Codex/ChatGPT subscription** (Plus/Pro/Team) that includes `gpt-5.6-sol`. The
fix is to `codex login` with a paid subscription (or supply an `OPENAI_API_KEY`
with `gpt-5.6-sol` access), then re-run.

### claude — consumer OAuth subscription rate limit

The claude config already matches CI defaults exactly (`reasoning_effort=max`,
`CLAUDE_CODE_MAX_OUTPUT_TOKENS=128000`, serial `n_concurrent_trials=1`). Trials
error with `ApiRateLimitError` because this task is heavy (one clean trial =
~74 min, 12.3M input tokens, ~$12.89) and the consumer subscription hits its
rate window. The fix is spacing out serial runs after the window resets, a
fresh `claude setup-token`, or an Anthropic API key with a higher tier — not a
task change.

### What unblocks this

The assignment says to use your own `codex login` and `claude setup-token`
subscriptions ("you do not need to pay API price for this"). Concretely:

- **codex:** the current login is a **free** ChatGPT account, which cannot
  serve `gpt-5.6-sol`. Re-run `codex login` under a **paid** Codex/ChatGPT
  subscription (or set `OPENAI_API_KEY` with `gpt-5.6-sol` access), then re-run
  the codex trials.
- **claude:** the config is already correct; run the 3 trials serially, spaced
  so the opus-5 subscription's rate window does not trip `ApiRateLimitError`.
  A higher subscription tier or a fresh `claude setup-token` reduces throttling.
