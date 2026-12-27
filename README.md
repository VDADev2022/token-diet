# Token-Diet v3.0: LLM Prompt Optimization Framework

Token-Diet is a document-only framework for reducing the tokens sent to a large language model (LLM) while keeping the instructions, facts, and constraints the model actually needs. It is a structured pipeline of techniques — retrieval pruning, caching, model routing, structured state, and careful prose compression — with guardrails and measurement built in.

This repository contains documentation and a template, not runnable code. There are no benchmark results in this repository yet, so this README makes no measured claim about how much reduction you will get. Savings depend on your workload: how much retrieved context you currently send, how much of your prompt repeats between calls, and whether simpler tasks can go to a smaller model. Measure on your own traffic before and after, using the fields listed under Measurement below.

## The pipeline

Order matters. Remove waste first, compress last:

`Query → Retrieve → Prune → Cache → Route → Build Prompt → Compress → Call LLM → Measure → Update State`

1. **Retrieve and prune.** Before assembling the prompt, deduplicate retrieved passages, trim sentences that do not bear on the query, and keep only the top-ranked passages. Context that never enters the prompt costs nothing and cannot distract the model.
2. **Cache.** Keep static system prompts and reusable instruction blocks identical between calls so provider-side prompt caching can reuse them where supported.
3. **Route.** Send simple, well-specified tasks to a smaller or cheaper model and reserve the largest model for tasks that need it. Decide the routing rule in advance and log which model handled each request.
4. **Batch.** Group independent tool calls and data operations instead of paying a round-trip for each one.
5. **Keep structured state.** Carry conversation state as structured JSON — facts, constraints, open tasks — instead of resending a growing prose summary. Regenerate the state when facts change, rather than appending indefinitely.
6. **Compress prose last.** Shorten wording only after the steps above, and only in ordinary prose.
7. **Measure.** Record the fields below for every request so changes are judged on numbers from your own workload, not on rules of thumb.
8. **Guard.** If output quality drops or you are unsure which step caused it, disable steps one at a time and re-measure.

## Guardrails

Do not compress or rewrite:

- Code
- JSON schemas or other structured formats
- Legal, safety, or compliance text
- URLs, identifiers, numbers, or quoted text where exact wording matters

Compression that changes meaning is not a saving. When in doubt, keep the original text and save tokens by pruning context instead.

## Measurement

Track, per request where your provider exposes them:

- `tokens_in`
- `tokens_out`
- `latency_ms`
- `cache_hit_rate`
- `cost_usd`
- Which model handled the request, and which pipeline steps were active

Compare the same workload with and without each step. Report quality alongside cost: a cheaper prompt that produces worse answers is not an improvement. Until results like these are published here, treat any percentage reduction you see quoted for this framework — including in older versions of this README — as an unmeasured target, not a result.

## Quickstart

No installation is required; this is a set of documents and a template you adapt to your own stack.

1. Read [SKILL.md](SKILL.md) for the full pipeline specification, or [USAGE.md](USAGE.md) for a step-by-step implementation guide.
2. Start from [templates/example_template.txt](templates/example_template.txt) and shape your prompt into cached system text, pruned context, structured state, and the task itself.
3. Apply one pipeline step at a time to a representative set of your own requests, starting with retrieval pruning.
4. Log the measurement fields above before and after each step, and keep only the steps that reduce cost without hurting output quality on your workload.

### Worked example

The example below is illustrative only. It shows the shape of a change, not a measured token saving; actual token counts vary by tokenizer and model.

Before — one long prose instruction, 54 words:

```text
Please could you carefully review all of the following background information and then tell me, in a clear and detailed way, which of these customer orders look unusual, and please also explain your reasoning step by step and return the answer as JSON with the order id and the reason for each unusual order.
```

After — task, output format, and pruned context separated, 15 words of instruction:

```text
Task: flag unusual orders.
Output: JSON list of {order_id, reason}.
Context: [pruned order records only]
```

What changed: polite filler and repeated instructions were removed, the output format was stated once and exactly, and the context placeholder makes clear that only the relevant order records are sent — not the full background material. In a real system you would then measure tokens in, tokens out, latency, and answer quality on your own orders before keeping the change.

## Using Token-Diet with an agent or gateway

- **Agent skills:** [SKILL.md](SKILL.md) is written as a self-contained skill specification. Load or reference it in any agent framework that supports skill-style instruction files, then invoke it when optimizing prompts, context, or API cost.
- **Gateway or orchestration layer:** Apply the pipeline where prompts are assembled — prune retrieved context, reuse cached static blocks, route by task difficulty, and log the measurement fields — so every caller benefits without changing application code.
- **Manually:** Use the quickstart and template above as a checklist when writing or reviewing a prompt.

## Repository contents

- [README.md](README.md) — this overview
- [SKILL.md](SKILL.md) — the full Token-Diet v3.0 specification
- [USAGE.md](USAGE.md) — detailed usage and implementation guide
- [templates/example_template.txt](templates/example_template.txt) — prompt assembly template
- [CHANGELOG.md](CHANGELOG.md) — notable changes, starting with the unreleased section
- [LICENSE](LICENSE) — MIT licence text

## Status and limitations

- Document-only: no code, tests, or benchmark suite are included yet.
- No measured reduction, latency, or cost figures are claimed. Earlier versions of this README quoted target ranges; those were not backed by published measurements and have been removed pending real benchmarks.
- Results will vary by workload, model, tokenizer, and provider caching behaviour.
- Contributions of reproducible benchmarks — workload description, before-and-after token counts, cost, latency, and a quality check — are especially welcome.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
