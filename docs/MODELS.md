# Model inventory

Model identifiers are the benchmark IDs, not necessarily upstream tags. Catalog URLs, revisions, checksums and blob sizes are preserved in [`catalog_snapshot.json`](../benchmark/catalog_snapshot.json); actual imported model details and digests are in [`model_metadata.json`](../provenance/model_metadata.json). No weights are included.

| Benchmark ID | Source | Actual quantization | Parameter size | Model status |
|---|---|---|---|---|
| `occ-4b-q8` | [bartowski/occ-ai_OCC-4B-GGUF](https://huggingface.co/bartowski/occ-ai_OCC-4B-GGUF) | Q8_0 | 4.3B | complete |
| `spark-x2.6-4b` | [SparkLLM/Spark-X2.6-4B:latest](https://ollama.com/SparkLLM/Spark-X2.6-4B:latest) | BF16 | 4.1B | complete |
| `lfm3-1.7b` | [ggml-org/LFM3-1.7B-GGUF](https://huggingface.co/ggml-org/LFM3-1.7B-GGUF) | Q4_K_M | 1.7B | complete |
| `qwen3-4b-instruct` | [qwen3:4b-instruct-2507-q4_K_M](https://ollama.com/library/qwen3:4b-instruct-2507-q4_K_M) | Q4_K_M | 4.0B | complete |
| `qwen3-4b` | [qwen3:4b](https://ollama.com/library/qwen3:4b) | Q4_K_M | 4.0B | complete |
| `nanbeige4.3-3b` | [Nanbeige/Nanbeige4.3-3B-GGUF](https://huggingface.co/Nanbeige/Nanbeige4.3-3B-GGUF) | Q4_K_M | 4.2B | complete |
| `neohorse-4b` | [TokenRhythm/NeoHorse-1-4B-GGUF](https://huggingface.co/TokenRhythm/NeoHorse-1-4B-GGUF) | Q4_K_M | 4.2B | complete |
| `agents-a1-4b` | [InternScience/Agents-A1-4B-Q4_K_M-GGUF](https://huggingface.co/InternScience/Agents-A1-4B-Q4_K_M-GGUF) | Q4_K_M | 4.2B | complete |
| `nemotron-3-nano-4b` | [nemotron-3-nano:4b](https://ollama.com/library/nemotron-3-nano:4b) | Q4_K_M | 4.0B | complete |
| `granite4.2-3b` | [granite4.2:3b](https://ollama.com/library/granite4.2:3b) | Q4_K_M | 3.7B | complete |
| `minicpm5-2b` | [openbmb/MiniCPM5-2B-GGUF](https://huggingface.co/openbmb/MiniCPM5-2B-GGUF) | Q4_K_M | 2.5B | complete |
| `gemma4-e2b` | [gemma4:e2b](https://ollama.com/library/gemma4:e2b) | Q4_K_M | 4.6B | complete |
| `qwen3.5-4b` | [qwen3.5:4b](https://ollama.com/library/qwen3.5:4b) | Q4_K_M | 4.2B | complete |
| `spark-x2.6-1.7b` | [SparkLLM/Spark-X2.6-1.7B:latest](https://ollama.com/SparkLLM/Spark-X2.6-1.7B:latest) | BF16 | 1.7B | complete |
| `lfm2.5-2.6b` | [LiquidAI/LFM2.5-2.6B-GGUF](https://huggingface.co/LiquidAI/LFM2.5-2.6B-GGUF) | Q4_K_M | 2.7B | complete |
| `ministral-3-3b` | [ministral-3:3b](https://ollama.com/library/ministral-3:3b) | Q4_K_M | 3.8B | complete |
| `nemotron-bolt-e2b` | [nvidia/NVIDIA-Nemotron-3.5-Bolt-E2B-2GB](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E2B-2GB) | Q4_K_M | 4.6B | complete |
| `gemma4-e4b` | [gemma4:e4b](https://ollama.com/library/gemma4:e4b) | Q4_K_M | 7.5B | complete |
| `gemma4-12b-qat` | [google/gemma-4-12B-it-qat-q4_0-gguf](https://huggingface.co/google/gemma-4-12B-it-qat-q4_0-gguf) | Q4_0 | 11.9B | complete |
| `granite4.2-8b` | [granite4.2:8b](https://ollama.com/library/granite4.2:8b) | Q4_K_M | 8.8B | complete |
| `ornith-1.5-9b` | [ornith-1.5:9b](https://ollama.com/library/ornith-1.5:9b) | Q4_K_M | 9.0B | complete |
| `qwen3.5-9b` | [qwen3.5:9b-q4_K_M](https://ollama.com/library/qwen3.5:9b-q4_K_M) | Q4_K_M | 9.0B | complete |
| `mimo-v2.6-distill-9b` | [bartowski/MiMo-V2.6-Distill-Qwen-9B-GGUF](https://huggingface.co/bartowski/MiMo-V2.6-Distill-Qwen-9B-GGUF) | Q4_K_M | 9.0B | complete |
| `neohorse-9b` | [ngquocvinh/NeoHorse-1-9B-GGUF](https://huggingface.co/ngquocvinh/NeoHorse-1-9B-GGUF) | Q4_K_M | 9.0B | complete |
| `qwen3-vl-8b` | [qwen3-vl:8b](https://ollama.com/library/qwen3-vl:8b) | Q4_K_M | 8.2B | complete |
| `nemotron-bolt-e4b` | [nemotron-3.5-bolt:e4b](https://ollama.com/library/nemotron-3.5-bolt:e4b) | Q4_K_M | 7.5B | complete |
| `lfm2-8b-a1b` | [LiquidAI/LFM2-8B-A1B-GGUF](https://huggingface.co/LiquidAI/LFM2-8B-A1B-GGUF) | Q4_K_M | 8.3B | complete |
| `lfm2.5-8b` | [lfm2.5:8b](https://ollama.com/library/lfm2.5:8b) | Q4_K_M | 8.5B | complete |
| `granite4-tiny-h` | [granite4:tiny-h](https://ollama.com/library/granite4:tiny-h) | Q4_K_M | 6.9B | complete |
| `ministral-3-8b` | [ministral-3:8b](https://ollama.com/library/ministral-3:8b) | Q4_K_M | 8.9B | complete |
| `bonsai-2-9b` | [bonsai-2:9b](https://ollama.com/library/bonsai-2:9b) | Q2_0 | 9.0B | complete |
| `minicpm5-15b-a2.5b` | [bartowski/MiniCPM5-15B-A2.5B-GGUF](https://huggingface.co/bartowski/MiniCPM5-15B-A2.5B-GGUF) | Q4_K_M | 15.0B | complete |
| `gemma4-26b` | [gemma4:26b](https://ollama.com/library/gemma4:26b) | Q4_K_M | 25.2B | complete |
| `gpt-oss-20b` | [gpt-oss:20b](https://ollama.com/library/gpt-oss:20b) | MXFP4 | 20.9B | complete |
| `qwen3-30b-instruct` | [qwen3:30b-a3b-instruct-2507-q4_K_M](https://ollama.com/library/qwen3:30b-a3b-instruct-2507-q4_K_M) | Q4_K_M | 30.5B | complete |
| `qwen3.6-35b` | [qwen3.6:35b](https://ollama.com/library/qwen3.6:35b) | Q4_K_M | 35.5B | failed |
| `ornith-1.5-35b` | [ornith-1.5:35b](https://ollama.com/library/ornith-1.5:35b) | Q4_K_M | 35.5B | failed |
| `nemotron-lightning-30b` | [nemotron-3.5-lightning:30b](https://ollama.com/library/nemotron-3.5-lightning:30b) | Q4_K_M | 32.9B | failed |
| `bonsai-2.5-27b` | [prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) | PQ2_0 | — | failed |
| `glm-4.7-flash` | [glm-4.7-flash:latest](https://ollama.com/library/glm-4.7-flash:latest) | Q4_K_M | 29.9B | complete |
| `lfm2.5-24b` | [lfm2.5:24b](https://ollama.com/library/lfm2.5:24b) | Q4_K_M | 24.0B | complete |
| `qwen3.8-27b` | [qwen3.8:27b](https://ollama.com/library/qwen3.8:27b) | Q4_K_M | 27.3B | complete |
| `qwen4-35b-iq2-code` | [Gamb3/Qwen4-35B-A3B-GGUF](https://huggingface.co/Gamb3/Qwen4-35B-A3B-GGUF) | F16 | 56.4B | complete |
| `inkling-2-mini` | [Xylolabs/Inkling-2-Mini-GGUF](https://huggingface.co/Xylolabs/Inkling-2-Mini-GGUF) | Q3_K_M | 26.1B | failed |
| `qwen3.5-4b-abliterated` | [mradermacher/Huihui-Qwen3.5-4B-abliterated-GGUF](https://huggingface.co/mradermacher/Huihui-Qwen3.5-4B-abliterated-GGUF) | Q4_K_M | 4.2B | complete |
| `qwen3-4b-instruct-abliterated` | [huihui_ai/qwen3-abliterated:4b-instruct-2507-q4_K_M](https://ollama.com/huihui_ai/qwen3-abliterated:4b-instruct-2507-q4_K_M) | Q4_K_M | 4.0B | complete |
| `mimo-9b-abliterated` | [BoldingBuilds/Abliterated-MiMo-V2.6-Distill-Qwen-9B-GGUF](https://huggingface.co/BoldingBuilds/Abliterated-MiMo-V2.6-Distill-Qwen-9B-GGUF) | Q4_K_M | 9.0B | complete |

## Failed model runs

- `qwen3.6-35b`: RuntimeError: 3 consecutive fatal API/timeout failures; remaining cases not scored
- `ornith-1.5-35b`: RuntimeError: 3 consecutive fatal API/timeout failures; remaining cases not scored
- `nemotron-lightning-30b`: RuntimeError: 3 consecutive fatal API/timeout failures; remaining cases not scored
- `bonsai-2.5-27b`: RuntimeError: HTTP 500: {"error":"unsupported tensor \"output.weight\" size overflows"}
- `inkling-2-mini`: RuntimeError: 3 consecutive fatal API/timeout failures; remaining cases not scored
