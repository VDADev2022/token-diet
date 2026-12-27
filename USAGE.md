# Token-Diet v3.0: Usage Guide (reference)

The aim is a lower LLM bill: cost per correct answer. Reducing tokens is one lever toward that, alongside caching and model routing, which cut the price per token without cutting tokens at all.

```
cost ≈ (input tokens × input price) + (output tokens × output price)
       − cache discounts, at the model tier actually used, retries included
```

A change that cuts tokens but forces a pricier model, a retry, or a wrong answer raises the bill.

[SKILL.md](SKILL.md) is the slim core: load it for review work. This file is the reference: load it only when implementing or tuning a step, so the detail does not itself become a recurring token cost. [README.md](README.md) is the overview.

There is no runnable code and no benchmark suite in this repository, and this guide claims no measured saving. How much you save depends on your workload: how much retrieved context you currently send, how much of your prompt repeats between calls, and whether simpler tasks can go to a smaller model. Measure before and after each step on your own traffic.

Keep the levers separate throughout, and judge all of them on cost per correct answer:

- Tokens sent, reduced by pruning, structured state, batching, and prose compression.
- Price per token, reduced by caching and routing. Neither reduces the tokens sent.
- Latency, which may or may not fall. It is a side effect to measure, not the aim.

## 1. The execution flow

Order matters. Remove waste first, compress last:

`Query → Retrieve → Prune → Cache → Route → Build Prompt → Compress → Call LLM → Measure → Update State`

Apply one step at a time to a representative set of your own requests, starting with whichever lever your baseline says dominates the bill: usually unpruned context, an uncached static prompt, or simple tasks on the largest model. Keep only the steps that reduce cost per correct answer on your workload.

## 2. Step by step

### 2.1 Query

The user request or system trigger that starts the interaction. Write down what a correct answer needs before deciding what context to send.

### 2.2 Retrieve

Fetch candidate information from your knowledge base — vector database, internal documents, web search — based on the query. Retrieval quality caps everything downstream: pruning cannot recover a passage that was never retrieved.

### 2.3 Prune

Filter retrieved context before it enters the prompt. Context that never enters the prompt costs nothing and cannot distract the model.

Pipeline: `query → retrieve candidates → dedupe → sentence-trim → keep top-ranked passages`

- Dedupe: remove near-duplicate passages. Choose a similarity threshold for your corpus, record it, and check what it removes. There is no universal value.
- Sentence-trim: keep sentences containing query terms or answer-bearing context, plus surrounding sentences where removal would change meaning.
- Budget: set a context token budget from the task, and record it. Do not copy a cap from another system. Short factual answers need little context; analysis and code review need more. Tighten the budget only while answer quality holds on your test questions.
- Fallback: if pruning leaves too little relevant context, retrieve more candidates and prune again. Thin context is a retrieval failure, not a saving.

### 2.4 Cache

Divide the prompt by how often each block changes:

- Static: system instructions, personas, global rules, JSON schemas, tool definitions, static few-shot examples.
- Dynamic: pruned context and current state.
- User input: the current request.

Keep static blocks identical between calls so provider-side prompt caching can reuse them, where supported. Follow your provider's current caching documentation for syntax, minimum block sizes, and expiry; these differ between providers and change over time. Cache a block only if it will be reused soon enough to be worth it, and measure the cache hit rate from provider usage fields where available.

### 2.5 Route

Select the model by task type, decided in advance:

- Candidates for a smaller, cheaper model: formatting, extraction, classification, short summarisation.
- Usually keep on the stronger model: reasoning, synthesis, open-ended generation.

Name models in your configuration, not in code or documents, so routing survives model releases. Record the date prices and tiers were checked beside the configuration. Re-check when a provider releases a model, changes pricing, or at least quarterly; treat an older routing table as stale and re-measure before trusting its saving. Safety guard: on low confidence, malformed output, or error, retry on the stronger model, and log the retry. If retries erase the saving for a task type, move that task type back.

### 2.6 Build the prompt

Use a minimal, structured template:

```
[SYS — static, cacheable]

Context:
{pruned context, within the task budget}

State:
{facts + constraints, structured}

Task:
{the request}
```

Every line you do not send saves tokens. Only include components that change the answer. Start from [templates/example_template.txt](templates/example_template.txt) and adapt it to your stack.

### 2.7 Compress prose, last

Shorten ordinary prose only, right before the call: remove filler, state the output format once and exactly, prefer direct verbs.

Never compress or rewrite:

- Code, which breaks syntax
- JSON schemas or other structured formats, which break parsing
- Legal, safety, or compliance text
- URLs, identifiers, numbers, or quoted text where exact wording matters

Compression that changes meaning is not a saving. When in doubt, keep the original text and save tokens by pruning context instead.

### 2.8 Call the model

Send the assembled prompt to the routed model. Log which model handled the request, including any retry.

### 2.9 Measure

Without measurement, optimisation is blind. Track per request, where your provider exposes the fields:

- `tokens_in`, `tokens_out`
- `latency_ms`
- `cache_hit_rate`
- `retrieval_tokens_before / after`
- `model_used`, including retries
- `cost_usd`
- Which pipeline steps were active

Compare the same workload with and without each step. Report quality beside cost: keep a fixed set of representative questions with known-good answers, or score a sample of real traffic, and rerun it after each change. Set alert thresholds — context size, cache hit rate, cost per request — from your own baseline, not from another system's numbers.

### 2.10 Update state

Carry conversation state as structured data — facts, constraints, open tasks — instead of resending a growing prose summary. Regenerate state when facts change or contradict it. If state and history disagree, rebuild state from the source records.

## 3. Using Token-Diet with an agent

[SKILL.md](SKILL.md) is the slim core, written as a skill specification. Load it in any agent framework that supports skill-style instruction files, and invoke it only for cost work: cutting an LLM bill, or reviewing a pipeline for cost waste. It is deliberately not triggered by long context alone, because loading the skill itself costs tokens on every invocation. This reference file is loaded only when a step is being implemented or tuned. The agent applies the pipeline as instructions; it does not install code.

## 4. Using Token-Diet in a gateway or orchestration layer

Apply the pipeline where prompts are assembled, so every caller benefits without changing application code:

1. Prune retrieved context before assembly.
2. Keep static instruction and schema blocks identical so provider caching can reuse them.
3. Route by task difficulty, with a retry guard on the stronger model.
4. Log the measurement fields for every request.

Short internal codes for repeated instructions or schemas can help your own callers write less, but they save nothing at the model unless the expanded prompt itself is shorter or cacheable. Judge the gateway by the tokens, cost, latency, and quality it logs, not by how terse its input syntax looks.

## 5. Using Token-Diet manually

Use the pipeline as a checklist when writing or reviewing a prompt: prune the context, separate static from dynamic text, check the task really needs the largest model, compress the prose last, and measure the result.

## 6. Common mistakes

- Skipping measurement: you cannot optimise what you do not measure. Instrument from the first change.
- Compressing structured data: never compress code, schemas, or legal text.
- Pruning to a copied token cap: set the budget from the task and test quality on pruned context.
- Caching everything: cache only truly static blocks; dynamic context must stay fresh.
- Summarising too early: structured state first; regenerate on contradiction.
- Routing without a guard: always allow retry on the stronger model, and count retries in the cost.
- Adding percentages together: tokens, cost per token, and latency are separate savings. Report each on its own, with the workload described.

## Status and limitations

- Document-only: no code, tests, or benchmark suite are included yet.
- No measured reduction, latency, or cost figures are claimed. Earlier versions of these documents quoted target ranges; those were not backed by published measurements and have been removed pending real benchmarks.
- Results vary by workload, model, tokenizer, and provider caching behaviour.
- Contributions of reproducible benchmarks — workload description, before-and-after token counts, cost, latency, and a quality check — are especially welcome.
