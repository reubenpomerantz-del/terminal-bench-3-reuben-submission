# OPEN ISSUE: codex / gpt-5.6-sol access (tackle in a separate chat)

Status: **BLOCKED** — this is the remaining blocker for the codex `/run` and
`/cheat` trials. Parked to handle in another session.

## Problem
Running the assignment's codex command fails within ~60s on every trial:

```
codex exec --model gpt-5.6-sol ... -c model_reasoning_effort=xhigh
-> item: "Model metadata for `gpt-5.6-sol` not found. Defaulting to fallback..."
-> error status 400: "The 'gpt-5.6-sol' model is not supported when using
   Codex with a ChatGPT account."
```

All 3 existing codex trials (jobs/run-codex-gpt56sol/) died this way =
`NonZeroAgentExitCodeError`, which does NOT count as a genuine model failure.

## Root cause (confirmed)
`~/.codex/auth.json`:
- `auth_mode = chatgpt`
- `OPENAI_API_KEY` = empty
- decoded `id_token` claim: **`chatgpt_plan_type = free`**

`gpt-5.6-sol` is not served to a **free** ChatGPT account. codex-cli version
is 0.149.0 (also logs "model metadata not found", which can indicate an
outdated client for this model).

## What we learned about access tiers
- Free ChatGPT: NO gpt-5.6-sol. (our current state)
- ChatGPT Plus (~$20/mo): DOCUMENTED cases where Codex still rejects
  gpt-5.6-sol even though the pricing page implies access — OpenAI support said
  the GPT-5.6 Codex rollout was not included for Plus users. Risky / may not work.
- ChatGPT Pro (~$200/mo): users report Sol working in Codex; "Sol Pro" is the
  Pro model. Reliable but expensive.
- OpenAI API key (pay-per-token): gpt-5.6-sol billed per token, ~20% price cut
  applied recently. For ~4 codex runs this is likely low tens of $, far cheaper
  than Pro. NOTE: verify the API account can actually see gpt-5.6-sol (Sol
  initially shipped to limited partners before GA; new API accounts sometimes
  need a spend tier before frontier models unlock).

## Klavis (Xiangkai Zeng) reply
> "You would need to use your own subscription or API key for the assignment."

=> Maintainers will NOT provide credentials. We must use our own subscription
or API key. This explicitly sanctions the **OpenAI API key** path.

## Recommended plan for the next chat
1. Do NOT buy ChatGPT Pro just for this.
2. Get an **OpenAI API key** with a small credit (~$10-20). Confirm gpt-5.6-sol
   is listed/callable on that account with a tiny test call first.
3. Figure out the exact harbor codex-agent flag for API-key auth (instead of
   `CODEX_FORCE_AUTH_JSON=1` OAuth). Likely just `export OPENAI_API_KEY=...`
   and drop the OAuth env flag — but VERIFY against the harbor codex agent
   before spending a full run. Rough shape:
   ```
   export OPENAI_API_KEY=sk-...
   harbor run -p tasks/auto-loan-valuation \
     --agent codex --model openai/gpt-5.6-sol \
     --env docker --yes --ak reasoning_effort=xhigh -n 1 -k 3
   ```
4. Then run: 3 codex /run trials (all must genuinely fail, reward<1.0) +
   1 codex /cheat trial (must be zero reward).
5. Also may need to upgrade codex-cli (`gpt-5.6-sol` metadata not found on 0.149.0).

## Cross-reference
Full analysis is in RESULTS.md sections 5b and 8. This file is the short
"pick this up later" pointer.
