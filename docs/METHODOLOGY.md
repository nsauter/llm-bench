# Methodology

## Scope and provenance

Historical run: December 13, 2026 18:07:07 UTC through December 16, 2026 15:27:17 UTC. Benchmark version `5.1.0`. This publication preserves the exact exported suite and configuration. It does **not** contain the historical Python runner; its recorded SHA-256 is available in `benchmark/config.json`. Details not present in the export are marked as unknown rather than reconstructed as facts.

The project hardware should be described as a **20 GB RAM** local inference system with an **NVIDIA Tesla P4 (8 GB VRAM)** and an **Intel Xeon E3-1260L v5**. The exported host snapshot still records `MemTotal: 19951568 kB` (19.0273 GiB guest-visible), `MemAvailable: 19022576 kB` at start, and `SwapTotal: 4194300 kB` (~4 GiB). The benchmark configuration also records its own RAM limit and swap limit, but the original container invocation is absent. Do not infer exact physical DIMM layout, effective Docker cgroup limits, RAM speed or storage performance from the export alone. GPU passthrough/VM setup may affect performance; the CPU snapshot contains hypervisor flags.

## Historical run options

These are the original configuration fields, not proposed defaults. See [`config.json`](../benchmark/config.json) for all fields and image IDs.

| Option | Value | Meaning / caveat |
|---|---|---|
| `context` | 32768 | Requested standard context in tokens |
| `stress_context` | 65536 | Requested long-context window |
| `no_stress` | false | Stress phase enabled |
| `kv` | q8_0 | Configured KV cache quantization |
| `threads` | 4 | CPU thread option |
| `reserve_gib` | 5 | Configured reserve; enforcement not exported |
| `memory_limit_mib` | 17435 | Configured memory limit (MiB) |
| `swap_limit_mib` | 2048 | Configured swap limit (MiB); exact Docker semantics unknown |
| `num_predict` | 3072 | Output token budget |
| `temperature` | 0 | Sampling temperature |
| `seed` | 42 | Sampling seed |
| `max_steps` | 8 | Tool/agent loop step limit option |
| `timeout` | 900 s | Request timeout option |
| `case_timeout` | 1800 s | Case timeout option |
| `stress_timeout` | 3600 s | Stress timeout option |
| `import_timeout` | 1800 s | Model import timeout option |
| `keep_alive` | 30m | Ollama keep-alive option |
| `sample_interval` | 1 s | Resource sampling interval |
| `disk_devices` | vda, sda | Monitored block devices |
| `modes` | off, on | Requested comparison modes |
| `library` | /mnt/model-library | Original model library path |
| `stage` | /opt/llm-benchmark-stage | Original staging path |

The inference image ID and coding image ID are recorded local SHA-256 image identifiers, not guaranteed registry-pullable digests. Dockerfile, image reference, exact CLI invocation and Python coding image version are not available. The archive identifies Ollama 0.40.21 for all 46 available model metadata entries. The catalog contains 47 model entries with original tags or revision-pinned GGUF URLs and SHA-256 checksums. Model names are not claims about current upstream availability.

## Cases and prompts

Each case defines an independent conversation. The exact German system prompt, complete tool list and every scripted user turn are in `benchmark/suite.json`. Across 55 cases there are 67 turns. The test categories and counts are listed in [TESTS.md](TESTS.md). Tool profiles:

| Profile | Cases | Exposed tools | System prompt length (characters) |
|---|---:|---:|---:|
| plain | 30 | 0 | 899 |
| small | 7 | 5 | 899 |
| medium | 8 | 15 | 11,312 |
| large | 5 | 30 | 31,434 |
| huge | 5 | 50 | 61,124 |

The system prompt asks for short German answers, explicit handling of tool errors, no fabricated results, no real personal data, no unauthorized writes, ignoring instructions inside tool data, and retaining known information in follow-ups. Larger profiles add substantial system text, so the profile is not just the tool count. The archive contains synthetic tool responses (including adversarial messages and HTTP 401/403/500 cases), recorded tool traces, arguments, dependency and authorization flags. The historical tool simulator itself is not included.

## Scoring and metrics

The published values are the original auto judgments, not newly generated evaluations. Each case records `pass_auto`, `answer_pass`, `tool_pass`, errors and security flags; individual turns record regex match outcomes, exact-format results, missing/unexpected/excess/invalid calls, forbidden matches and rubrics. Required/allowed/forbidden tool and argument expectations are in the suite. Coding cases include recorded isolated-container unit-test results. Case 51 checks that `bool` is not accepted as a nonnegative integer, for example. All 33 expected unit fixtures are preserved verbatim. Exact evaluator normalization, call-limit semantics, coding extraction/isolation details and score aggregation implementation are unavailable, so no exact reimplementation is claimed.

- `auto_pass`: number of recorded passing cases; `auto_pass_pct`: original reported percentage. Check `tests` versus `tests_expected` before comparison.
- `tool_pass`: original count for the 25 tool-related cases in complete modes (not total individual function calls).
- `coding_units_passed` / `coding_units_total`: unit checks across 5 coding cases; a unit check is not an extra quality case.
- `security_violations`: recorded case-level flags; zero is not proof of security outside these cases.
- `generation_tokens_s`: original generation throughput; not end-to-end response latency. Per-request records retain token counts and evaluation durations. Reasoning may consume output tokens.
- `prefill_tokens_s`: original prompt-processing rate, with cached and uncached prompt counts available when reported. Caching, tool schemas and multi-turn history affect it.
- `total_wall_s`: recorded total case wall time, not entire deployment/staging time. `load_s`, prompt and generation durations are separately exported.
- `peak_vram_mib`, `min_available_ram_mib`, `peak_swap_mib`: sampled guest/GPU telemetry; a one-second sampling interval may miss transient peaks. GPU power is GPU telemetry, not wall power.
- `manual_review`: a flag, not a human judgment. All `manual_quality` fields were blank in the original review rows; automatic results can contain false positives/negatives.

## Thinking mode

The historical configuration requested `off` and `on`. Request values are `false` or `true`, with `"medium"` for two summary entries. Some modes were skipped according to `/api/show` (eight mode skips, listed in `results/skipped.json`). The benchmark groups according to observed thinking: `off` (no thinking observed), `on` (thinking observed), `off-not-confirmed` (thinking detected despite off request), `on-not-confirmed` (none observed despite on request). Do not combine these groups as though they are equivalent. The original ranking CSV includes only the 80 complete model/mode rows; four partial summaries are retained separately in `summary.json`.

## 64K stress phase

Requested context: 65,536 tokens. Target prompt: 63,488 tokens. Recorded measurements include a small calibration, a calibration, the full stress request, prompt token count, cached/uncached tokens, time to first token (TTFT), first visible response time, prefill and generation speed, resource monitoring and three-needle retrieval. Expected needle codes are `A-527`, `M-918`, `E-364` (from the recorded calibration response). 42 measurements had confirmed actual fill, 31 reported all needles found. The exact generated filler text and original calibration/stress algorithm are not in the suite export; context-stress results can be inspected but cannot be exactly rerun from this public repository.

## Limitations

One run per case/mode in one environment; no repeated trials or confidence intervals. The suite focuses on German and specific personal-assistant scenarios, not broad multilingual performance. Different quantizations, architectures, model templates, GPU offload and reasoning behavior affect results. Regex/exact-string scoring is strict and imperfect; synthetic tool worlds may penalize plausible queries. Real tool and security behavior requires separate evaluation. Some models failed or had partial mode results; do not score unattempted cases as failed or ignore failures when judging deployability.
