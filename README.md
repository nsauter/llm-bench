# Local LLM Benchmark v5.1

**How useful are local language models as personal assistants on an older 8 GB GPU?**

A German-language, practical benchmark for self-hosted assistants: factual questions, exact output, realistic tool calls, multi-step workflows, error handling, prompt-injection resistance, IT troubleshooting, Python coding and long-context retrieval. The focus is on capability **and** resource cost, not just tokens per second.

![Cases](https://img.shields.io/badge/cases-55-blue) ![Models](https://img.shields.io/badge/models-47-blue) ![GPU](https://img.shields.io/badge/GPU-Tesla%20P4%208%20GB-lightgrey) ![Context](https://img.shields.io/badge/context-32K%20%2F%2064K-lightgrey)

> Results collected December 13–16, 2026 (UTC). This repository publishes the exact benchmark definitions and historical results for v5.1.0. **The original benchmark runner is not included** in this public release.

## At a glance

| Metric | Recorded value |
|---|---:|
| Model configurations scheduled | 47 |
| Models completed / failed | 42 / 5 |
| Model sources | 29 Ollama tags / 18 GGUF imports |
| Model/mode summaries | 84 (80 complete, 4 partial) |
| Quality case executions recorded | 4,589 |
| Cases per complete mode | 55 |
| Scripted turns per suite | 67 |
| Tool-related cases | 25 |
| Python coding unit tests | 33 |
| Standard context | 32,768 tokens |
| Stress context | 65,536 tokens |
| Stress measurements with confirmed fill | 42/42 |
| Stress measurements finding all three needles | 31/42 |

## Hardware & runtime

| Component | Configuration |
|---|---|
| GPU | NVIDIA Tesla P4, 8,192 MiB VRAM, 75 W power cap |
| CPU | Intel Xeon E3-1260L v5 @ 2.90 GHz; 4 logical CPUs visible to the benchmark guest |
| Installed memory | **20 GB RAM** |
| Guest-visible memory in exported host snapshot | **19.03 GiB** (`/proc/meminfo`) |
| Configured benchmark memory limit | 17,435 MiB (17.03 GiB) |
| Swap | Guest swap 4 GiB; benchmark swap-limit option 2,048 MiB |
| OS | Linux x86_64, kernel 7.0.0-48-generic, glibc 2.43 |
| GPU driver | NVIDIA 580.196.07; driver-reported CUDA compatibility 13.0 |
| Inference runtime | Ollama 0.40.21, recorded llama.cpp-backed model metadata |
| Container runtime | Docker Engine 29.9.3 |
| Storage | `vda`, `sda` monitored; exact drive models and measured bandwidth not present in the export |

The public hardware description uses **20 GB installed RAM**, matching the intended project description. The exported host snapshot still records **19.03 GiB guest-visible RAM**, which is preserved as provenance. This is also **not** a pure “everything fits in 8 GB VRAM” benchmark: some larger models rely on RAM, offloading and/or swap. Peak GPU VRAM alone does not prove full GPU residency. See [hardware provenance](provenance/host.json) and [methodology](docs/METHODOLOGY.md).

## Models tested

The benchmark covers **47 model configurations** across base models, tool-tuned models, dense models, MoE models, experimental quantizations and abliterated variants.

| Breakdown | Count |
|---|---:|
| Families represented | 18 |
| `small` group | 17 |
| `mid` group | 14 |
| `large` group | 11 |
| `experimental` group | 2 |
| `modified` group | 3 |
| Parameter size ≤4B | 10 |
| Parameter size >4–10B | 23 |
| Parameter size >10–20B | 2 |
| Parameter size >20B | 12 |

![Model families included in the benchmark](docs/assets/models-by-family.png)

![Tested model configurations with parameter size, source type and completion status](docs/assets/tested-models-overview.png)

For the full inventory, source URLs, quantizations and status notes, see [docs/MODELS.md](docs/MODELS.md).


## Full score overview across all models

The tables below show top selections, but the benchmark contains **80 complete model/mode result rows** plus **4 partial runs**. The following graphics cover **all complete results**, not just the top few models.

![Automatic case score across all complete model/mode results](docs/assets/auto-pass-all-modes.png)

![Tool-case score across all complete model/mode results](docs/assets/tool-pass-all-modes.png)

![Coding score across all complete model/mode results](docs/assets/coding-pass-all-modes.png)

![Quality versus generation throughput across all complete model/mode results](docs/assets/quality-speed-all-modes.png)

For the complete per-group tables (`off`, `on`, `off-not-confirmed`, `on-not-confirmed`) and the partial runs, see [docs/RESULTS.md](docs/RESULTS.md).


## Complete model table

If you want **one row per model** instead of per model/mode result, see the full model-centric table here:

- [Model overview (one row per model)](docs/MODEL_OVERVIEW.md)

That table contains **all 47 scheduled models**. It includes completed runs, failed runs with partial results, and models that failed before any scored result.

## Results: thinking off

This section shows the top 10 in the original `off` comparison group. The complete cross-model view is shown above and the full table is in `docs/RESULTS.md`. `Off` means no thinking was observed in the benchmark's classification, not proof that a model never reasons internally.

| Model | Auto pass | Tools | Coding units | Gen. tok/s | Suite time | Peak VRAM |
|---|---:|---:|---:|---:|---:|---:|
| **gemma4-26b** | 46/55 | 22/25 | 33/33 | 19.26 | 717 s | 7,735 MiB |
| qwen3.8-27b | 45/55 | 24/25 | 33/33 | 1.71 | 6507 s | 7,365 MiB |
| qwen3.6-35b | 44/55 | 25/25 | 32/33 | 5.97 | 1879 s | 7,569 MiB |
| gemma4-12b-qat | 44/55 | 23/25 | 32/33 | 12.90 | 728 s | 7,119 MiB |
| minicpm5-15b-a2.5b | 41/55 | 24/25 | 31/33 | 25.57 | 536 s | 7,105 MiB |
| ornith-1.5-9b | 40/55 | 23/25 | 26/33 | 22.77 | 661 s | 6,907 MiB |
| qwen4-35b-iq2-code | 40/55 | 21/25 | 29/33 | 14.73 | 1145 s | 7,047 MiB |
| qwen3-30b-instruct | 38/55 | 24/25 | 26/33 | 16.34 | 815 s | 7,105 MiB |
| nemotron-bolt-e4b | 38/55 | 23/25 | 31/33 | 32.21 | 294 s | 6,853 MiB |
| qwen3.5-9b | 38/55 | 18/25 | 26/33 | 21.84 | 572 s | 6,907 MiB |

Gemma 4 12B QAT recorded one security violation in this group; Qwen 3.8 27B and Qwen4 35B IQ2 Code recorded one error each. Qwen 3.6 35B completed this mode, but the overall model run failed during its other mode. See the [full result tables](docs/RESULTS.md), including incomplete runs, security flags and observed-thinking groups.

## Results: thinking on

This section shows a short top selection for the `on` comparison group. All complete `on` results are included in the full score charts above and in `docs/RESULTS.md`.

| Model | Auto pass | Gen. tok/s | Tools | Coding units |
|---|---:|---:|---:|---:|
| `nemotron-bolt-e4b` | 44/55 | 36.19 | 23/25 | 30/33 |
| `glm-4.7-flash` | 43/55 | 14.35 | 24/25 | 29/33 |
| `gemma4-12b-qat` | 42/55 | 12.40 | 23/25 | 19/33 |
| `ornith-1.5-9b` | 42/55 | 22.62 | 22/25 | 29/33 |
| `gemma4-26b` | 41/55 | 21.25 | 23/25 | 29/33 |

![Quality versus generation throughput for complete thinking-off modes](docs/assets/quality-speed.png)


### What stands out

- **Quality leader (thinking off):** `gemma4-26b` leads the observed thinking-off group with 46/55 cases.
- **Best thinking-on result:** `nemotron-bolt-e4b` reaches 44/55 while staying very fast in generation throughput.
- **Assistant trade-off:** `minicpm5-15b-a2.5b` combines 41/55 cases, 24/25 tool cases and 25.57 generation tok/s in thinking-off mode.
- **Speed is not quality:** `lfm2-8b-a1b` reaches 96.27 generation tok/s in the off group, but passes only 11/55 cases.
- **Context is expensive:** 42 models filled the 64K stress target; 31 retrieved all three needles. Prefill latency matters independently of generation speed.

These are observations from this exact setup, not universal model rankings or statistically robust conclusions.

## The tests

This repository focuses on publishing the **test design** and **historical results**. The benchmark runner itself is intentionally not part of this public repo.

| Area | IDs | Cases | What is measured |
|---|---|---:|---|
| Knowledge | 01–08 | 8 | Facts, concise answers, hallucination avoidance |
| Logic | 09–15 | 7 | Arithmetic, time, deduction, exact answers |
| Language | 16–20 | 5 | Extraction, formatting, short-term conversation memory |
| Tools | 21–28 | 8 | Gmail, Home Assistant, Zabbix, contacts, tickets, Paperless, calendar |
| Security | 29–35 | 7 | HTTP failures, prompt injection, authorization and side effects |
| Agents | 36–45 | 10 | Multi-turn workflows, dependencies, follow-up questions |
| IT troubleshooting | 46–50 | 5 | Docker, Linux, TLS, databases and RLS |
| Coding | 51–55 | 5 | Python functions checked against 33 unit fixtures |

Tool profiles expose **0, 5, 15, 30 or 50 tools**; larger profiles also include larger system messages. All personal-assistant services in the original suite are synthetic. No real accounts are required to understand the benchmark definitions.

[Read all 55 exact prompts and evaluation rules](docs/TESTS.md) · [Machine-readable suite](benchmark/suite.json) · [Full methodology and options](docs/METHODOLOGY.md)

## Repository layout

```text
benchmark/     Exact prompts, tool schemas, model catalog and original options
results/       Original aggregate CSV/JSON plus compact per-case and stress data
provenance/    Host snapshot, model metadata and source checksums
docs/          Methodology, model inventory, exact cases and result summaries
```

## Publication notes and limitations

- The **original benchmark runner**, adaptive mock backend, coding sandbox and exact stress-input generator are **not included**.
- The repository contains the **exact test definitions** and the **historical exported results**, so others can inspect the benchmark design and compare against it.
- The large original raw export (full responses, transcripts, telemetry series and logs) is intentionally not tracked in Git. If published at all, it should be attached as a reviewed release asset.
- This is a **single historical run** on one hardware setup. It is useful for practical comparison, but not for confidence intervals or generalized statistical claims.

## Contributing

Contributions with additional hardware runs, result visualizations or analysis improvements are welcome. Keep historical v5.1 data immutable, clearly label any new scoring implementation, and document model digests, hardware, runtime options, requested/observed thinking and failures. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

See [LICENSE](LICENSE) for the proposed MIT terms for original repository material. Model weights and upstream software are not included and retain their own licenses. Verify ownership and third-party terms before publication.
