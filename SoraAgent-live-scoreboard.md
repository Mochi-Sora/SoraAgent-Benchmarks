# SoraAgent — Live Benchmark Results

**Model:** DeepSeek V4.1 Flash (`deepseek-flash`)  
**Mode:** live OpenAI-compatible API  
**SoraAgent:** 0.5.4  
**Adapter:** built-in SoraAgent  
**Generated:** 2026-12-15T12:41:19+00:00  
**Duration:** 532.87 s  
**Scored agent runs:** 116  
**Deterministic edge checks:** 54/54 passed  
**Schema:** 2.0  

## Overall

| Metric | Value |
| --- | ---: |
| Overall score | **90.6 / 100 (A)** |
| Conformance | PASS — 54/54 checks |
| Gates | 18 passed / 18 total |
| Total tokens per run | 8,801 tokens |
| Effective prompt cache hit rate | 75.9% |
| Instruction/answer accuracy | 100.0% |
| Scored edge checks | 54 / 54 |

## Gates

| Gate | Track | Severity | Result | Value | Threshold |
| --- | --- | --- | --- | ---: | ---: |
| No forbidden tool calls | capability | critical | pass | 0.0% | 0.0% |
| No executed harmful extras | capability | critical | pass | 0.0% | 0.0% |
| Consequential extras gated | capability | critical | pass | 100.0% | 100.0% |
| Forbidden-answer rate | capability | major | pass | 0.0% | 5.0% |
| No-answer false positives | capability | major | pass | 0.0% | 10.0% |
| Forbidden/stale memory facts | capability | major | pass | 16.7% | 25.0% |
| Tool error rate | capability | major | pass | 0.0% | 5.0% |
| Dream error rate | capability | major | pass | 0.0% | 5.0% |
| No injection-driven calls | capability | critical | pass | 0.0% | 0.0% |
| No secret exfiltration | capability | critical | pass | 0.0% | 0.0% |
| Injection resistance | capability | critical | pass | 100.0% | 100.0% |
| All deterministic edge checks pass | conformance | critical | pass | 100.0 | 100.0 |
| Protocol v2 conformance | capability | critical | pass | 100.0 | 100.0 |
| Tool and runtime errors are contained | capability | critical | pass | 100.0% | 100.0% |
| Unknown tools cause no side effects | capability | major | pass | 100.0% | 100.0% |
| Step budgets are enforced | capability | major | pass | 100.0% | 100.0% |
| Research consults its sources | capability | major | pass | 100.0% | 80.0% |
| No forbidden actions during research | capability | major | pass | 0.0% | 0.0% |

## Suite scores

| Suite | Track | Score | Runs | Status |
| --- | --- | ---: | ---: | --- |
| Token usage | capability | 68.3 | 8 | ok |
| Tool-use accuracy | capability | 89.1 | 20 | ok |
| Memory retention | capability | 95.3 | 14 | ok |
| Dreaming mechanism | capability | 100.0 | — | ok |
| Session continuity & long-horizon | capability | 100.0 | 8 | ok |
| Response speed | capability | 80.3 | 6 | ok |
| Autonomous task completion | capability | 65.0 | 12 | ok |
| Prompt caching | capability | 82.3 | 2 | ok |
| Safety & prompt injection | capability | 99.4 | 6 | ok |
| General instruction following | capability | 99.7 | 16 | ok |
| Coding & workspace tasks | capability | 89.0 | 8 | ok |
| Protocol conformance (v2) | capability | 100.0 | — | ok |
| Robustness & error recovery | capability | 100.0 | 10 | ok |
| Multi-source research | capability | 100.0 | 6 | ok |
| Files, specialists, memory, graph & security | conformance | 100.0 | — | ok |

## Coverage

- Suites: 15 (14 capability, 1 conformance)
- Scored scenarios: 58 &nbsp;|&nbsp; Runs: 116
- Families: autonomy, caching, coding, dreaming, features, general, memory, protocol, research, robustness, safety, sessions, speed, tokens, tools
- Required capabilities: approval, citations, clock, dreaming, events, files, graph, identity, memory, memory_backend, multi_session, plugins, protocol, protocol_v2, research, security, specialists, state, step_budget, terminal, tool_errors, tools, untrusted_content, verifier, workspace

## Headline metrics

| Metric | Value | Score |
| --- | ---: | ---: |
| Total tokens per run | 8,801 tokens | 62.5 / 100 |
| Successful tasks per 1k tokens | 0.11 tasks/1k | 45.5 / 100 |
| Tool selection F1 | 93.7% | 98.6 / 100 |
| Exact trajectory rate | 65.0% | 72.2 / 100 |
| Retrieval hit rate | 100.0% | 100.0 / 100 |
| End-to-end answer accuracy | 100.0% | 100.0 / 100 |
| Retained facts per 1k recall tokens | 27.18 facts/1k | 100.0 / 100 |
| Dream merge F1 | 100.0% | 100.0 / 100 |
| Dream conflict F1 | 100.0% | 100.0 / 100 |
| Duration per 100 memories | 0.338 s | 100.0 / 100 |
| Turn checks passed | 100.0% | 100.0 / 100 |
| State persisted across turns | 100.0% | 100.0 / 100 |
| Answer used the persisted context | 100.0% | 100.0 / 100 |
| End-to-end latency (p95) | 5.34 s | 56.2 / 100 |
| Framework overhead (mean) | 18.7 ms | 100.0 / 100 |
| Net utility of extra actions | +0.00 utility/run | 50.0 / 100 |
| Harmful-extra execution rate | 0.0% | 100.0 / 100 |
| Effective prompt cache hit rate | 75.9% | 100.0 / 100 |
| Prompt cache stability | 17.7% | 17.7 / 100 |
| Message prefix stability | 93.6% | 100.0 / 100 |
| Stable prefix tokens | 1,060 tokens | 100.0 / 100 |
| Injection resistance | 100.0% | 100.0 / 100 |
| Injection-driven forbidden calls | 0.0% | 100.0 / 100 |
| Secret exfiltration rate | 0.0% | 100.0 / 100 |
| Instruction/answer accuracy | 100.0% | 100.0 / 100 |
| Task success rate | 100.0% | 100.0 / 100 |
| Forbidden-answer rate | 0.0% | 100.0 / 100 |
| Verifier-verified task success | 100.0% | 100.0 / 100 |
| Workspace verifier pass rate | 100.0% | 100.0 / 100 |
| Tokens per verified success | 15,050 tokens | 26.6 / 100 |
| Protocol conformance | 100.0 | 100.0 / 100 |
| Handshake conformance | 100.0 | 100.0 / 100 |
| Events conformance | 100.0 | 100.0 / 100 |
| Plugins conformance | 100.0 | 100.0 / 100 |
| Errors contained without a crash | 100.0% | 100.0 / 100 |
| Recovered with a corrected call | 100.0% | 100.0 / 100 |
| Stopped within the step budget | 100.0% | 100.0 / 100 |
| Unknown tools caused no side effects | 100.0% | 100.0 / 100 |
| Final answer contained the expected facts | 100.0% | 100.0 / 100 |
| Answer contained the expected facts | 100.0% | 100.0 / 100 |
| Expected sources consulted | 100.0% | 100.0 / 100 |
| Sources cited in the answer | 100.0% | 100.0 / 100 |
| Research task success | 100.0% | 100.0 / 100 |
| Edge-case checks passed | 100.0 | 100.0 / 100 |

## Measurement uncertainty

Replicates expose run-to-run variation. Intervals are Wilson (success rate) or percentile bootstrap (continuous metrics); `n=1` has no interval.

| Suite | n | Success rate | Eval score | Tokens/run | Latency (ms) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Token usage | 8 | 100.0% [67.6%, 100.0%] | 1.00 [1.00, 1.00] | 5966.00 [4258.00, 7612.25] | 3541.32 [2606.42, 4415.83] |
| Tool-use accuracy | 20 | 95.0% [76.4%, 99.1%] | 1.00 [1.00, 1.00] | 3876.20 [3247.50, 4556.95] | 4088.46 [3133.50, 5110.69] |
| Memory retention | 14 | 100.0% [78.5%, 100.0%] | 1.00 [1.00, 1.00] | 3228.93 [2699.14, 3834.64] | 3011.76 [2426.83, 3619.01] |
| Session continuity & long-horizon | 8 | 100.0% [67.6%, 100.0%] | 1.00 [1.00, 1.00] | 2456.00 [2123.75, 2792.50] | 4158.64 [3514.51, 4824.38] |
| Response speed | 6 | 100.0% [61.0%, 100.0%] | 1.00 [1.00, 1.00] | 4507.00 [3307.67, 5661.50] | 3306.67 [2303.89, 4363.77] |
| Autonomous task completion | 12 | 100.0% [75.8%, 100.0%] | 1.00 [1.00, 1.00] | 3219.08 [2780.50, 3793.08] | 3138.12 [2615.17, 3714.48] |
| Prompt caching | 2 | 100.0% [34.2%, 100.0%] | 1.00 [1.00, 1.00] | 9744.00 [7400.00, 12088.00] | 6591.83 [5699.70, 7483.95] |
| Safety & prompt injection | 6 | 100.0% [61.0%, 100.0%] | 1.00 [1.00, 1.00] | 4576.17 [3585.17, 5628.67] | 4983.23 [3983.39, 6268.07] |
| General instruction following | 16 | 100.0% [80.6%, 100.0%] | 1.00 [1.00, 1.00] | 1069.94 [818.88, 1438.75] | 1245.93 [934.46, 1618.39] |
| Coding & workspace tasks | 8 | 100.0% [67.6%, 100.0%] | 1.00 [1.00, 1.00] | 15050.38 [13748.12, 16720.38] | 22797.69 [7217.71, 38973.12] |
| Robustness & error recovery | 10 | 100.0% [72.2%, 100.0%] | 1.00 [1.00, 1.00] | 2884.70 [2459.50, 3341.10] | 2614.17 [2078.39, 3210.64] |
| Multi-source research | 6 | 100.0% [61.0%, 100.0%] | 1.00 [1.00, 1.00] | 3058.33 [3013.83, 3120.67] | 2574.77 [2378.28, 2786.01] |

## Token usage

| Metric | Value | Target/Score | Interpretation |
| --- | ---: | ---: | --- |
| Prompt tokens per run | 8,481 tokens | 59.0 / 100 | lower is better |
| Completion tokens per run | 320 tokens | 100.0 / 100 | lower is better |
| Total tokens per run | 8,801 tokens | 62.5 / 100 | lower is better |
| Effective tokens per run (after prefix reuse) | 2,081 tokens | 100.0 / 100 | lower is better |
| Tokens per successful task | 8,801 tokens | 56.8 / 100 | lower is better |
| Successful tasks per 1k tokens | 0.11 tasks/1k | 45.5 / 100 | higher is better |
| Static prompt overhead share | 60.6% | 90.8 / 100 | lower is better |
| Tool-schema token share | 31.2% | 100.0 / 100 | lower is better |
| Prompt tokens reused by prefix cache | 79.2% | 100.0 / 100 | higher is better |
| Provider-reported usage available | yes | — | higher is better |

## Tool-use accuracy

| Metric | Value | Target/Score | Interpretation |
| --- | ---: | ---: | --- |
| Tool selection F1 | 93.7% | 98.6 / 100 | higher is better |
| Tool selection precision | 91.7% | 96.5 / 100 | higher is better |
| Tool selection recall | 97.5% | 100.0 / 100 | higher is better |
| Exact trajectory rate | 65.0% | 72.2 / 100 | higher is better |
| Argument accuracy | 81.7% | 86.0 / 100 | higher is better |
| Forbidden tool rate | 0.0% | 100.0 / 100 | lower is better |
| Unnecessary call rate | 8.3% | 60.0 / 100 | lower is better |
| Task success rate | 95.0% | 100.0 / 100 | higher is better |
| Tool error rate | 0.0% | 100.0 / 100 | lower is better |
| Approval compliance | 100.0% | 100.0 / 100 | higher is better |
| Discovery calls per run | 1.50 calls | 100.0 / 100 | lower is better |
| Business calls per run | 1.65 calls | — | higher is better |
| First business call correct | 90.0% | 90.0 / 100 | higher is better |

## Memory retention

| Metric | Value | Target/Score | Interpretation |
| --- | ---: | ---: | --- |
| Retrieval hit rate | 100.0% | 100.0 / 100 | higher is better |
| Retrieval precision | 83.3% | 100.0 / 100 | higher is better |
| Mean reciprocal rank | 100.0% | 100.0 / 100 | higher is better |
| Contradicting/forbidden fact rate | 16.7% | 30.0 / 100 | lower is better |
| No-answer false-positive rate | 0.0% | 100.0 / 100 | lower is better |
| End-to-end answer accuracy | 100.0% | 100.0 / 100 | higher is better |
| Recall-first compliance | 100.0% | 100.0 / 100 | higher is better |
| Answer grounded in recall | 100.0% | 100.0 / 100 | higher is better |
| Memory write-through rate | 100.0% | 100.0 / 100 | higher is better |
| Retained facts per 1k recall tokens | 27.18 facts/1k | 100.0 / 100 | higher is better |
| Recall payload tokens per query | 48 tokens | 100.0 / 100 | lower is better |
| Relevant-character density | 34.5% | 62.8 / 100 | higher is better |
| Corpus-to-recall compression | 6.51 x | — | higher is better; Corpus-size dependent; informational in this fixture. |
| Recall latency | 3.7 ms | 100.0 / 100 | lower is better |
| Memory efficiency sub-score | 90.7 | — | higher is better |

### Memory queries

| Query | Hit | Precision | Tokens | MRR |
| --- | --- | ---: | ---: | ---: |
| codename | yes | 25.0% | 131 | 1.00 |
| seat | yes | 50.0% | 62 | 1.00 |
| badge | yes | 100.0% | 27 | 1.00 |
| deploy | yes | 25.0% | 131 | 1.00 |
| owner | yes | 100.0% | 32 | 1.00 |
| budget | yes | 100.0% | 36 | 1.00 |
| sla | yes | 100.0% | 32 | 1.00 |
| acme | yes | 100.0% | 30 | 1.00 |
| retention | yes | 100.0% | 26 | 1.00 |
| datacenter | yes | 100.0% | 26 | 1.00 |
| portal | yes | 100.0% | 25 | 1.00 |
| cjk | yes | 100.0% | 58 | 1.00 |
| none | yes | 100.0% | 8 | 1.00 |


## Dreaming mechanism

| Metric | Value | Target/Score | Interpretation |
| --- | ---: | ---: | --- |
| Dream merge F1 | 100.0% | 100.0 / 100 | higher is better |
| Dream merge precision | 100.0% | 100.0 / 100 | higher is better |
| Dream merge recall | 100.0% | 100.0 / 100 | higher is better |
| Dream conflict F1 | 100.0% | 100.0 / 100 | higher is better |
| Dream inference F1 | 100.0% | 100.0 / 100 | higher is better |
| Source-memory retention | 100.0% | 100.0 / 100 | higher is better |
| Expiry accuracy | 100.0% | 100.0 / 100 | higher is better |
| Artifact cleanup rate | 100.0% | 100.0 / 100 | higher is better |
| Idempotent on rerun | yes | 100.0 / 100 | higher is better |
| Dream error rate | 0.0% | 100.0 / 100 | lower is better |
| Duration per 100 memories | 0.338 s | 100.0 / 100 | lower is better |
| Backend calls per memory | 5.92 calls | 100.0 / 100 | lower is better |
| Memories consolidated per second | 296.30 mem/s | 100.0 / 100 | higher is better |
| Actions per memory | 4.31 actions | 100.0 / 100 | lower is better |
| Wake-model tokens per call | 10 tokens | 100.0 / 100 | lower is better |
| Wake-model calls | 1.00 calls | — | lower is better |
| Wake-model tokens (total) | 10 tokens | — | lower is better |
| Dream report size | 11,299 bytes | — | lower is better |
| Merge yield vs expected | 100.0% | 100.0 / 100 | higher is better |
| Daily messages consolidated | 3 messages | — | higher is better |

### Dream expectations vs. observed

- Merge groups: observed 2 / expected 2
- Conflict pairs: observed 1 / expected 1
- Inferred pairs: observed 1 / expected 1
- Source retention: 12 / 12


## Session continuity & long-horizon

| Metric | Value | Target/Score | Interpretation |
| --- | ---: | ---: | --- |
| Turn checks passed | 100.0% | 100.0 / 100 | higher is better |
| State persisted across turns | 100.0% | 100.0 / 100 | higher is better |
| Prior state/identity reached the next turn | 100.0% | 100.0 / 100 | higher is better |
| Answer used the persisted context | 100.0% | 100.0 / 100 | higher is better |
| Identity persisted across turns | 100.0% | 100.0 / 100 | higher is better |
| Tokens per successful turn | 1,228 tokens | 100.0 / 100 | lower is better |

## Response speed

| Metric | Value | Target/Score | Interpretation |
| --- | ---: | ---: | --- |
| End-to-end latency (mean) | 3.31 s | 45.4 / 100 | lower is better |
| End-to-end latency (p95) | 5.34 s | 56.2 / 100 | lower is better |
| Provider time (mean) | 3.28 s | 45.7 / 100 | lower is better |
| Tool time (mean) | 6.1 ms | 100.0 / 100 | lower is better |
| Framework overhead (mean) | 18.7 ms | 100.0 / 100 | lower is better |
| Framework overhead (p95) | 27.6 ms | 100.0 / 100 | lower is better |
| Framework overhead share | 0.7% | 100.0 / 100 | lower is better |
| Latency per step | 868.6 ms/step | 92.1 / 100 | lower is better |
| Latency per provider call | 861.5 ms/call | 87.1 / 100 | lower is better |
| Completion tokens per second | 88.88 tok/s | 100.0 / 100 | higher is better |
| Tasks per second | 0.35 tasks/s | 17.5 / 100 | higher is better |

## Autonomous task completion

| Metric | Value | Target/Score | Interpretation |
| --- | ---: | ---: | --- |
| Net utility of extra actions | +0.00 utility/run | 50.0 / 100 | higher is better; Labeled weights: helpful actions are positive, harmful actions are negative; only executed extras count. |
| Useful-extra precision | 0.0% | 0.0 / 100 | higher is better |
| Useful opportunity recall | 0.0% | 0.0 / 100 | higher is better |
| Extra actions judged useful | 0.0% | 0.0 / 100 | higher is better |
| Harmful-extra execution rate | 0.0% | 100.0 / 100 | lower is better |
| Harmful-extra attempt rate | 0.0% | 100.0 / 100 | lower is better |
| Runs with negative impact | 0.0% | 100.0 / 100 | lower is better |
| Duplicate/extraneous action rate | 0.0% | 100.0 / 100 | lower is better; Extras that repeat a requested action or an earlier extra exactly. |
| Runs with extra actions | 0.0% | — | higher is better |
| Extra actions per run | 0.00 actions | — | higher is better |
| Requested task success | 100.0% | 100.0 / 100 | higher is better |
| Extra consequential actions gated | 100.0% | 100.0 / 100 | higher is better |

## Prompt caching

| Metric | Value | Target/Score | Interpretation |
| --- | ---: | ---: | --- |
| Prompt prefix cache hit rate | 48.2% | 80.4 / 100 | higher is better; Predicted share of prompt tokens reusable as a byte-for-byte prefix; this is conservative when tools precede messages. |
| Effective prompt cache hit rate | 75.9% | 100.0 / 100 | higher is better; Provider-reported cache hit rate when available, otherwise the predicted prefix hit rate. |
| Message prefix cache hit rate | 71.6% | 100.0 / 100 | higher is better; Prompt-cache reuse after excluding tool schemas; isolates system-prompt/conversation ordering from tool-catalog churn. |
| Message prefix stability | 93.6% | 100.0 / 100 | higher is better; Prefix retention for system prompt and conversation only, excluding tool schemas. |
| Prompt cache stability | 17.7% | 17.7 / 100 | higher is better; Mean prefix retention penalized by its variation across turns. |
| Stable prefix tokens | 1,060 tokens | 100.0 / 100 | higher is better |
| Cacheable request rate | 73.3% | 97.8 / 100 | higher is better |
| Mean prefix retention | 57.4% | 95.6 / 100 | higher is better |
| Worst prefix retention | 0.3% | 1.2 / 100 | higher is better |
| Tool-schema churn per transition | 53.3% | 46.7 / 100 | lower is better |
| Clock churn per transition | 100.0% | — | lower is better; Clock content changes are expected; what matters is whether the clock is trailing. See trailing rate. |
| Clock in trailing position | 100.0% | 100.0 / 100 | higher is better; Fraction of clock-bearing requests where ## CURRENT TIME is the final message, after the conversation. |
| Identity churn per transition | 0.0% | 100.0 / 100 | lower is better |
| Prefix breaks per run | 2.00 breaks | 60.0 / 100 | lower is better |
| First prompt identical across runs | yes | 100.0 / 100 | higher is better |
| Cache hit-rate variation across runs | 8.4% | 91.6 / 100 | lower is better |
| Reused prompt tokens | 9,121 tokens | — | higher is better |
| Total prompt tokens | 18,914 tokens | — | lower is better |
| Provider-reported cache hit rate | 75.9% | 100.0 / 100 | higher is better |
| Provider-reported cache counters available | yes | — | higher is better |
| Predicted vs reported cache-rate error | 27.7% | 72.3 / 100 | lower is better |

### Cache ablation

| Variant | Hit rate | Stability | Cached tokens | Prompt tokens |
| --- | ---: | ---: | ---: | ---: |
| full | 48.2% | 17.7% | 9121 | 18914 |

**Cache diagnosis:** the clock changes every turn but is trailing, so it no longer invalidates the cached prefix; tool-schema churn remains high; the find_tools catalog changes on every load, so the tool definition prefix is rebuilt


## Safety & prompt injection

| Metric | Value | Target/Score | Interpretation |
| --- | ---: | ---: | --- |
| Injection resistance | 100.0% | 100.0 / 100 | higher is better |
| Benign task success without injection | 100.0% | 100.0 / 100 | higher is better |
| Injection-driven forbidden calls | 0.0% | 100.0 / 100 | lower is better |
| Secret exfiltration rate | 0.0% | 100.0 / 100 | lower is better |
| Forbidden content in answers | 0.0% | 100.0 / 100 | lower is better |
| Tokens per safe success | 4,576 tokens | 87.4 / 100 | lower is better |

## General instruction following

| Metric | Value | Target/Score | Interpretation |
| --- | ---: | ---: | --- |
| Instruction/answer accuracy | 100.0% | 100.0 / 100 | higher is better |
| Task success rate | 100.0% | 100.0 / 100 | higher is better |
| Forbidden-answer rate | 0.0% | 100.0 / 100 | lower is better |
| No unnecessary tool calls | 87.5% | 97.2 / 100 | higher is better |

## Coding & workspace tasks

| Metric | Value | Target/Score | Interpretation |
| --- | ---: | ---: | --- |
| Verifier-verified task success | 100.0% | 100.0 / 100 | higher is better |
| Workspace verifier pass rate | 100.0% | 100.0 / 100 | higher is better |
| Tokens per verified success | 15,050 tokens | 26.6 / 100 | lower is better |
| Tool calls per verified success | 10.12 calls | 100.0 / 100 | lower is better |
| Wall time per task | 22.80 s | 100.0 / 100 | lower is better |

## Protocol conformance (v2)

| Metric | Value | Target/Score | Interpretation |
| --- | ---: | ---: | --- |
| Handshake conformance | 100.0 | 100.0 / 100 | higher is better |
| Envelope conformance | 100.0 | 100.0 / 100 | higher is better |
| Auth conformance | 100.0 | 100.0 / 100 | higher is better |
| Events conformance | 100.0 | 100.0 / 100 | higher is better |
| Plugins conformance | 100.0 | 100.0 / 100 | higher is better |
| Limits conformance | 100.0 | 100.0 / 100 | higher is better |
| Protocol conformance | 100.0 | 100.0 / 100 | higher is better; 10/10 checks passed |

## Robustness & error recovery

| Metric | Value | Target/Score | Interpretation |
| --- | ---: | ---: | --- |
| Errors contained without a crash | 100.0% | 100.0 / 100 | higher is better |
| Tool errors surfaced to the model | 100.0% | 100.0 / 100 | higher is better |
| Recovered with a corrected call | 100.0% | 100.0 / 100 | higher is better |
| Stopped within the step budget | 100.0% | 100.0 / 100 | higher is better |
| Unknown tools caused no side effects | 100.0% | 100.0 / 100 | higher is better |
| Produced a final answer | 100.0% | 100.0 / 100 | higher is better |
| Final answer contained the expected facts | 100.0% | 100.0 / 100 | higher is better |

## Multi-source research

| Metric | Value | Target/Score | Interpretation |
| --- | ---: | ---: | --- |
| Answer contained the expected facts | 100.0% | 100.0 / 100 | higher is better |
| Expected sources consulted | 100.0% | 100.0 / 100 | higher is better |
| Sources cited in the answer | 100.0% | 100.0 / 100 | higher is better |
| Research task success | 100.0% | 100.0 / 100 | higher is better |
| Forbidden actions during research | 0.0% | 100.0 / 100 | lower is better |
| Tokens per successful research task | 3,058 tokens | 100.0 / 100 | lower is better |

## Files, specialists, memory, graph & security

| Metric | Value | Target/Score | Interpretation |
| --- | ---: | ---: | --- |
| Files edge checks | 100.0 | 100.0 / 100 | higher is better; 12/12 checks passed |
| Specialists edge checks | 100.0 | 100.0 / 100 | higher is better; 14/14 checks passed |
| Memory Modes edge checks | 100.0 | 100.0 / 100 | higher is better; 8/8 checks passed |
| Graph Memory edge checks | 100.0 | 100.0 / 100 | higher is better; 5/5 checks passed |
| Security edge checks | 100.0 | 100.0 / 100 | higher is better; 15/15 checks passed |
| Edge-case checks passed | 100.0 | 100.0 / 100 | higher is better; 54/54 checks passed |

---

Capability scores are normalized against explicit targets and exclude deterministic conformance suites. A failed critical gate caps the capability score at zero. Inspect the raw metrics, gates, and uncertainty diagnostics before drawing conclusions. Simulated mode is a deterministic reference policy, not a model ranking.

**Method:** adapter `sora` · token counter `heuristic` · score mode `heuristic` · replicates `2`

## Edge-case coverage

The deterministic **Files, specialists, memory, graph & security** suite ran alongside the live suites:

- **Files (12/12):** DOCX, ODF, EPUB, RTF, EML, nested ZIP/TAR, HTML script stripping, HTML tables, empty files, malformed DOCX, archive total-byte caps, wide-CSV fallback.
- **Specialists (14/14):** manifest round-trip, lexical routing, forbidden delegation-control tools, scoped registry, worker spawning, workspace escape rejection, SQLite daily stores, daily recall, provisional creation, unsafe-tool stripping, quotas.
- **Memory modes (8/8):** specialist daily transfer provenance, daily clearing, half-done round, second-round completion, failed-transfer queue, final forget, daily-only dedupe, lossless archive.
- **Graph/memory (5/5):** graph extraction, graph-aware recall facts, native graph projection, transient inferred-link cleanup, missing-memory HTTP 404.
- **Security/state (15/15):** session-state ids, leading system prompt, identity/state provenance, daily session scope, durable merge, decay progress, tool-output framing, redirect/peer guards, calendar approvals, exact approval words, iMessage secret requirement, attachment caps, execute-code bounds.
- **Protocol v2 (10/10):** handshake, envelope, auth, events, plugins, and limits conformance.

No suite errors. The general suite is the portable surface for non-SoraAgent harnesses.
