---
name: token-diet
description: "Cut the LLM bill, not just the token count. Use only when the user asks to reduce LLM/API cost, spend, or bill, or to review a prompt, RAG, agent, or multi-turn pipeline for cost waste. Do not load for ordinary long context. Document-only; no saving is claimed until measured on the user's workload."
---

# Token Diet v3.0 — slim core

Aim: lower cost per correct answer. Tokens are one lever, not the goal.

```
cost ≈ (input tokens × input price) + (output tokens × output price)
       − cache discounts, at the model tier actually used, retries included
```

A change that cuts tokens but forces a pricier model, a retry, or a wrong answer raises the bill. Judge every step on cost per correct answer.

Detail, examples, and tuning: [USAGE.md](USAGE.md). Load it only when implementing or tuning a step. This core is the whole skill for review work.

## Order

```
Query → Retrieve → Prune → Cache → Route → Build → Compress → Call → Measure → Update State
```

Waste out first. Compress last. Measure always.

## Levers, by what they cut

Cut tokens sent:
- Prune retrieved context: dedupe, sentence-trim, keep top-ranked passages. Budget set from the task, recorded, tightened only while quality holds. No universal token cap.
- Structured state (facts, constraints, open tasks) instead of resending prose history.
- Batch independent tool calls; each round-trip rereads context.
- Compress ordinary prose last. Never code, schemas, legal/safety text, URLs, identifiers, numbers, or exact quotes.

Cut price per token:
- Cache static blocks (system, schemas, tools, static examples). Keep them byte-identical between calls. Follow the provider's current caching docs.
- Route simple tasks (format, extract, classify, short summarise) to a smaller model. Reasoning and synthesis stay on the stronger model. Retry on the stronger model on low confidence, bad format, or error, and count the retry in the cost.

Never add the two savings together. Report tokens, cost, and latency separately.

## Model names: update rule

- No model names in this skill. Tiers only: smaller/cheaper, stronger.
- Names and prices live in the user's configuration, with the date checked.
- Re-check tiers and prices when a provider releases a model, changes pricing, or at least quarterly. A routing table older than that is stale, not a saving.

## Measure, non-optional

Per request, where exposed: `tokens_in`, `tokens_out`, `cache_hit_rate`, `model_used` (retries included), `latency_ms`, `cost_usd`, steps active.

- Baseline first, then one step at a time on the same workload.
- Quality beside cost: fixed representative questions with known-good answers, rerun after each change.
- Alert thresholds from your own baseline, never copied.
- A percentage without a workload description is not a result.

## Guards

- Quality drops: disable compression first, then widen context.
- Factual errors rise: widen context, rebuild state from source records.
- State contradicts history: rebuild state, check stale constraints.
- Context too thin after pruning: retrieve more, prune again. Thin context is a retrieval failure, not a saving.
- Retries erase routing saving: move that task type back up a tier.
- Unsure a step broke output: disable it, rerun, measure the difference.

## Status

Document-only. No code, tests, or benchmarks included; no reduction or cost figure claimed. Earlier versions quoted unmeasured target ranges; removed. Keep only steps that lower cost per correct answer on your workload.
