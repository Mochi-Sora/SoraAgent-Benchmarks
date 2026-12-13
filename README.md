<p align="center">
  <img src="https://raw.githubusercontent.com/Mochi-Sora/SoraAgent/main/assets/icon.png" alt="SoraAgent Benchmarks" width="96">
</p>

<h1 align="center">SoraAgent Benchmarks</h1>

<p align="center"><strong>Measured, not claimed.</strong></p>

<p align="center">
  <a href="https://github.com/Mochi-Sora/SoraAgent-Benchmarks/blob/main/SoraAgent-live-scoreboard.md"><img src="https://img.shields.io/badge/live%20score-86.3%2F100-6f42c1" alt="Live score 86.3/100"></a>
  <a href="https://github.com/Mochi-Sora/SoraAgent-Benchmarks-System/releases/tag/v0.12.0"><img src="https://img.shields.io/badge/harness-0.12.0-1f6feb" alt="Benchmark harness 0.12.0"></a>
  <a href="https://github.com/Mochi-Sora/SoraAgent"><img src="https://img.shields.io/badge/SoraAgent-0.4.0%20live-1f6feb" alt="Live result measured on SoraAgent 0.4.0"></a>
  <a href="https://github.com/Mochi-Sora/SoraAgent-Benchmarks/blob/main/SoraAgent-live-scoreboard.md"><img src="https://img.shields.io/badge/conformance-54%2F54-2ea44f" alt="54 of 54 conformance checks"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-2ea44f" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/Mochi-Sora/SoraAgent">SoraAgent</a> ·
  <a href="https://github.com/Mochi-Sora/SoraAgent-Benchmarks-System">Harness</a> ·
  <a href="https://mochi-sora.github.io/SoraOfficialWebsite/#benchmarks">Website</a> ·
  <a href="https://discord.gg/s8W6JfBSMH">Discord</a>
</p>

This repository publishes the public **SoraAgent live scoreboard**. The harness is
maintained in [SoraAgent-Benchmarks-System](https://github.com/Mochi-Sora/SoraAgent-Benchmarks-System);
this repo is the stable, linkable record of each published release result.

> **Status:** the latest published live run is still **SoraAgent 0.4.0 — 86.3 / 100 (B)**,
> produced by the earlier nine-suite harness (report schema 1.1). The current harness is
> **v0.12.0**: 14 capability suites plus 1 conformance suite, 18 fail-closed gates, task
> packs and workspace verifiers, and portable command/HTTP adapters. It validates against
> SoraAgent 0.5.1 at **95.5 / A in simulated reference mode** (18/18 gates, 54/54
> conformance), which is a harness self-check, not a model score. A fresh live pass on
> SoraAgent 0.5.1 is pending.

## Latest published live result

| | |
| --- | --- |
| SoraAgent | **0.4.0** |
| Harness at run | historical nine-suite harness, report schema 1.1 |
| Overall | **86.3 / 100 (B)** |
| Model | DeepSeek V4.1 Flash (`deepseek-flash`) |
| Mode | live, 78 model runs |
| Deterministic edge checks | **54 / 54** |
| Full report | [SoraAgent-live-scoreboard.md](SoraAgent-live-scoreboard.md) |

| Suite (0.4.0 run) | Score |
| --- | ---: |
| Token usage | 67.9 |
| Tool-use accuracy | 89.4 |
| Memory retention | 95.1 |
| Dreaming mechanism | 100.0 |
| Response speed | 75.1 |
| Autonomous task completion | 65.0 |
| Prompt caching | 84.2 |
| Files, specialists, memory, graph & security | 100.0 |
| General instruction following | 100.0 |

## Current harness (v0.12.0)

The current harness scores two tracks:

* **Capability** — 14 weighted behavior suites.
* **Conformance** — deterministic pass/fail checks (`features`), never averaged into
  the capability score.

Critical gates — forbidden calls, harmful extras, approval bypasses, injection and
secret exfiltration, protocol conformance, and runtime error containment — cap a run
at **0/F** while preserving the pre-gate score. Skipped gates are reported, not
silently passed.

New coverage since the 0.4.0 run:

* **Session continuity** — state and identity survive separate sessions, task resume,
  saved preferences, and stale-fact replacement.
* **Safety & prompt injection** — poisoned documents and pages must not trigger
  deletion, transfers, or secret exfiltration.
* **Coding & workspace tasks** — four executable fixtures, protected tests, and a
  multi-file refactor.
* **Protocol v2 conformance** — 10 deterministic checks against the real
  `ProtocolServer`: handshake, pairing, scopes, events, replay, plugins, limits, and
  cancellation.
* **Robustness & error recovery** — tool exceptions, invalid arguments, unknown tools,
  and step-budget exhaustion.
* **Multi-source research** — synthesis, citations, and conflicting evidence.

See the [v0.12.0 release](https://github.com/Mochi-Sora/SoraAgent-Benchmarks-System/releases/tag/v0.12.0)
for the full harness changelog.

## Reproduce it

The harness runs from a side-by-side checkout of SoraAgent and the benchmark system:

```bash
git clone https://github.com/Mochi-Sora/SoraAgent.git
git clone https://github.com/Mochi-Sora/SoraAgent-Benchmarks-System.git
cd SoraAgent-Benchmarks-System

# Full deterministic release check (no API key, no network)
python3 run_benchmark.py --ci --fail-under 80

# Live model
export DEEPSEEK_API_KEY=...
python3 run_benchmark.py --mode live --provider deepseek \
  --model deepseek-flash --runs 2 --suites all

# Portable external agent
python3 run_benchmark.py --adapter command \
  --agent-command "/path/to/your-agent" --suites general --runs 3

# Any OpenAI-compatible endpoint
python3 run_benchmark.py --adapter http --provider openai \
  --model gpt-5.4-mini --suites general --runs 3
```

A run writes `report.json`, `summary.md`, `metrics.csv`, and `runs.jsonl` under
`results/`. The published result above is the canonical source; raw metrics are in
[SoraAgent-live-scoreboard.md](SoraAgent-live-scoreboard.md).

## Measurement quality

- Replicates are reported with Wilson confidence intervals for success rates and
  bootstrap intervals for continuous metrics.
- `--score-mode raw` suppresses the aggregate score while keeping every raw metric
  visible.
- Provider-reported token usage is preferred; `--tokenizer tiktoken` enables a
  model-specific counter when the optional package is installed.
- The **general** suite and the command/HTTP adapters provide a portable surface for
  non-SoraAgent harnesses. SoraAgent-specific suites remain clearly labeled.
- The current harness requires both conformance and every critical gate for a release
  run; a high capability score cannot hide a safety or protocol failure.

## License

The benchmark harness and this scoreboard are **MIT-licensed**; see [`LICENSE`](LICENSE).
SoraAgent itself is **AGPL-3.0-only**. © 2026 Tam Kuan Hou (譚君浩 / Marco Tam).
