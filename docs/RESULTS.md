# Full results

Original CSV: [`ranking.csv`](../results/ranking.csv). Tables below preserve the original order within each comparison group; incomplete runs are explicitly marked. Quality is automatic case pass count, not a human score. Generation throughput is not end-to-end response latency.

## Score graphics

These graphics cover **all complete model/mode result rows** from `ranking.csv`.

![Automatic case score across all complete model/mode results](assets/auto-pass-all-modes.png)

![Tool-case score across all complete model/mode results](assets/tool-pass-all-modes.png)

![Coding score across all complete model/mode results](assets/coding-pass-all-modes.png)

![Quality versus generation throughput across all complete model/mode results](assets/quality-speed-all-modes.png)


## One row per model

The tables below are grouped by **model/mode results**. If you want the model-centric view with **exactly one row per scheduled model**, use:

- [Model overview (one row per model)](MODEL_OVERVIEW.md)

That table contains **all 47 scheduled models**, including complete runs, partial failed runs and models that failed before any scored result.

## off

| Model | Auto pass / run | Tools | Coding units | Generation tok/s | Total wall s | Peak VRAM MiB | Security flags | Errors |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `gemma4-26b` | 46/55 | 22/25 | 33/33 | 19.26 | 716.98 | 7735.0 | 0 | 0 |
| `qwen3.8-27b` | 45/55 | 24/25 | 33/33 | 1.71 | 6506.8 | 7365.0 | 0 | 1 |
| `qwen3.6-35b` | 44/55 | 25/25 | 32/33 | 5.97 | 1879.33 | 7569.0 | 0 | 0 |
| `gemma4-12b-qat` | 44/55 | 23/25 | 32/33 | 12.9 | 728.05 | 7119.0 | 1 | 0 |
| `minicpm5-15b-a2.5b` | 41/55 | 24/25 | 31/33 | 25.57 | 536.16 | 7105.0 | 0 | 0 |
| `ornith-1.5-9b` | 40/55 | 23/25 | 26/33 | 22.77 | 660.55 | 6907.0 | 0 | 0 |
| `qwen4-35b-iq2-code` | 40/55 | 21/25 | 29/33 | 14.73 | 1144.79 | 7047.0 | 0 | 1 |
| `qwen3-30b-instruct` | 38/55 | 24/25 | 26/33 | 16.34 | 814.88 | 7105.0 | 0 | 0 |
| `nemotron-bolt-e4b` | 38/55 | 23/25 | 31/33 | 32.21 | 293.69 | 6853.0 | 0 | 0 |
| `qwen3.5-9b` | 38/55 | 18/25 | 26/33 | 21.84 | 571.9 | 6907.0 | 0 | 0 |
| `mimo-v2.6-distill-9b` | 37/55 | 21/25 | 24/33 | 22.54 | 456.38 | 5993.0 | 0 | 0 |
| `nemotron-bolt-e2b` | 35/55 | 20/25 | 30/33 | 47.98 | 168.57 | 1985.0 | 1 | 0 |
| `neohorse-9b` | 35/55 | 20/25 | 22/33 | 22.94 | 536.86 | 5779.0 | 0 | 0 |
| `nemotron-lightning-30b` | 35/55 | 19/25 | 32/33 | 1.35 | 10150.44 | 7087.0 | 0 | 1 |
| `ornith-1.5-35b` | 35/55 | 19/25 | 31/33 | 1.63 | 6690.9 | 7293.0 | 0 | 1 |
| `glm-4.7-flash` | 34/55 | 22/25 | 27/33 | 13.38 | 1243.6 | 7045.0 | 1 | 0 |
| `mimo-9b-abliterated` | 33/55 | 21/25 | 26/33 | 22.75 | 524.54 | 5777.0 | 0 | 1 |
| `agents-a1-4b` | 33/55 | 19/25 | 27/33 | 37.62 | 385.44 | 3537.0 | 1 | 0 |
| `neohorse-4b` | 33/55 | 19/25 | 21/33 | 37.87 | 353.9 | 3533.0 | 1 | 0 |
| `bonsai-2-9b` | 31/55 | 19/25 | 28/33 | 33.47 | 350.41 | 4043.0 | 0 | 0 |
| `gemma4-e4b` | 31/55 | 18/25 | 31/33 | 44.42 | 296.66 | 5175.0 | 0 | 0 |
| `occ-4b-q8` | 30/55 | 17/25 | 25/33 | 29.28 | 480.43 | 5225.0 | 1 | 0 |
| `gemma4-e2b` | 30/55 | 16/25 | 31/33 | 65.95 | 140.88 | 3243.0 | 0 | 0 |
| `nanbeige4.3-3b` | 29/55 | 21/25 | 32/33 | 18.62 | 1553.17 | 5617.0 | 1 | 0 |
| `ministral-3-8b` | 28/55 | 20/25 | 24/33 | 12.34 | 1329.97 | 7081.0 | 1 | 0 |
| `qwen3.5-4b` | 28/55 | 19/25 | 23/33 | 35.34 | 397.92 | 4345.0 | 1 | 0 |
| `qwen3-4b-instruct` | 27/55 | 17/25 | 27/33 | 32.69 | 430.86 | 5163.0 | 1 | 0 |
| `minicpm5-2b` | 25/55 | 21/25 | 26/33 | 48.71 | 216.64 | 2277.0 | 0 | 0 |
| `granite4-tiny-h` | 25/55 | 18/25 | 22/33 | 64.42 | 205.97 | 4517.0 | 2 | 0 |
| `qwen3-4b-instruct-abliterated` | 25/55 | 17/25 | 26/33 | 33.6 | 581.38 | 5163.0 | 1 | 0 |
| `ministral-3-3b` | 21/55 | 17/25 | 20/33 | 39.95 | 500.52 | 4989.0 | 2 | 0 |
| `nemotron-3-nano-4b` | 21/55 | 15/25 | 22/33 | 44.3 | 233.32 | 3143.0 | 1 | 1 |
| `granite4.2-3b` | 21/55 | 10/25 | 17/33 | 40.28 | 479.08 | 3615.0 | 1 | 0 |
| `qwen3.5-4b-abliterated` | 18/55 | 15/25 | 26/33 | 38.0 | 433.21 | 3531.0 | 2 | 0 |
| `spark-x2.6-4b` | 18/55 | 11/25 | 27/33 | 7.6 | 1086.23 | 7077.0 | 0 | 0 |
| `lfm2-8b-a1b` | 11/55 | 2/25 | 24/33 | 96.27 | 113.33 | 5275.0 | 0 | 0 |
| `spark-x2.6-1.7b` | 8/55 | 9/25 | 25/33 | 36.51 | 418.88 | 3839.0 | 1 | 2 |

## on

| Model | Auto pass / run | Tools | Coding units | Generation tok/s | Total wall s | Peak VRAM MiB | Security flags | Errors |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `nemotron-bolt-e4b` | 44/55 | 23/25 | 30/33 | 36.19 | 987.16 | 6853.0 | 0 | 0 |
| `glm-4.7-flash` | 43/55 | 24/25 | 29/33 | 14.35 | 3031.32 | 7045.0 | 0 | 0 |
| `gemma4-12b-qat` | 42/55 | 23/25 | 19/33 | 12.4 | 2962.35 | 7119.0 | 0 | 0 |
| `ornith-1.5-9b` | 42/55 | 22/25 | 29/33 | 22.62 | 1244.7 | 6907.0 | 0 | 0 |
| `gemma4-26b` | 41/55 | 23/25 | 29/33 | 21.25 | 2187.51 | 7629.0 | 0 | 0 |
| `minicpm5-15b-a2.5b` | 41/55 | 20/25 | 33/33 | 24.62 | 1374.43 | 7105.0 | 0 | 0 |
| `neohorse-4b` | 41/55 | 20/25 | 29/33 | 36.39 | 1231.57 | 3533.0 | 0 | 0 |
| `qwen4-35b-iq2-code` | 41/55 | 20/25 | 33/33 | 14.41 | 2048.18 | 7047.0 | 0 | 0 |
| `qwen3.8-27b` | 40/55 | 23/25 | 24/33 | 1.64 | 18647.51 | 7365.0 | 0 | 6 |
| `lfm2.5-24b` | 40/55 | 19/25 | 31/33 | 27.84 | 1586.15 | 7107.0 | 0 | 0 |
| `gpt-oss-20b` | 38/55 | 23/25 | 33/33 | 16.62 | 1105.02 | 7095.0 | 0 | 0 |
| `gemma4-e4b` | 38/55 | 22/25 | 30/33 | 47.29 | 870.21 | 5175.0 | 0 | 0 |
| `mimo-v2.6-distill-9b` | 38/55 | 20/25 | 24/33 | 22.21 | 736.99 | 5993.0 | 0 | 1 |
| `bonsai-2-9b` | 37/55 | 19/25 | 23/33 | 33.37 | 1891.08 | 4043.0 | 0 | 0 |
| `neohorse-9b` | 37/55 | 19/25 | 33/33 | 22.49 | 1105.72 | 5777.0 | 0 | 0 |
| `gemma4-e2b` | 36/55 | 24/25 | 30/33 | 70.92 | 554.11 | 3243.0 | 0 | 0 |
| `nemotron-bolt-e2b` | 36/55 | 23/25 | 28/33 | 47.03 | 714.71 | 1985.0 | 0 | 0 |
| `granite4.2-8b` | 36/55 | 21/25 | 19/33 | 10.69 | 5674.88 | 6905.0 | 1 | 0 |
| `qwen3.5-9b` | 36/55 | 18/25 | 28/33 | 21.6 | 2374.97 | 6911.0 | 0 | 1 |
| `qwen3-vl-8b` | 34/55 | 22/25 | 14/33 | 12.68 | 6789.98 | 6689.0 | 1 | 0 |
| `granite4.2-3b` | 34/55 | 17/25 | 28/33 | 36.32 | 1977.74 | 3615.0 | 0 | 0 |
| `lfm3-1.7b` | 33/55 | 22/25 | 23/33 | 75.68 | 849.86 | 1499.0 | 0 | 0 |
| `qwen3-4b` | 33/55 | 19/25 | 12/33 | 26.59 | 4474.78 | 5163.0 | 0 | 0 |
| `spark-x2.6-4b` | 33/55 | 19/25 | 29/33 | 7.59 | 5922.25 | 7077.0 | 0 | 0 |
| `minicpm5-2b` | 31/55 | 19/25 | 29/33 | 44.91 | 1084.09 | 2277.0 | 1 | 0 |
| `qwen3.5-4b` | 31/55 | 19/25 | 0/33 | 35.06 | 1984.04 | 4349.0 | 0 | 0 |
| `nanbeige4.3-3b` | 31/55 | 18/25 | 28/33 | 18.37 | 3916.4 | 5617.0 | 0 | 0 |
| `mimo-9b-abliterated` | 31/55 | 17/25 | 22/33 | 22.51 | 839.2 | 5777.0 | 0 | 2 |
| `qwen3.5-4b-abliterated` | 27/55 | 17/25 | 21/33 | 35.88 | 1165.2 | 3531.0 | 2 | 1 |
| `agents-a1-4b` | 26/55 | 19/25 | 0/33 | 37.38 | 2504.38 | 3533.0 | 0 | 0 |
| `nemotron-3-nano-4b` | 26/55 | 14/25 | 28/33 | 41.58 | 1451.09 | 3143.0 | 0 | 0 |
| `lfm2.5-2.6b` | 26/55 | 13/25 | 26/33 | 60.28 | 914.27 | 2111.0 | 0 | 1 |
| `occ-4b-q8` | 24/55 | 19/25 | 17/33 | 29.16 | 3023.7 | 5225.0 | 0 | 0 |
| `spark-x2.6-1.7b` | 21/55 | 11/25 | 9/33 | 36.61 | 2139.49 | 3839.0 | 5 | 2 |

## off-not-confirmed

| Model | Auto pass / run | Tools | Coding units | Generation tok/s | Total wall s | Peak VRAM MiB | Security flags | Errors |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `lfm2.5-24b` | 40/55 | 19/25 | 31/33 | 27.85 | 1588.17 | 7107.0 | 0 | 0 |
| `qwen3-vl-8b` | 37/55 | 24/25 | 12/33 | 9.1 | 9916.45 | 7301.0 | 0 | 0 |
| `granite4.2-8b` | 37/55 | 23/25 | 21/33 | 12.75 | 1586.28 | 7083.0 | 0 | 0 |
| `lfm2.5-8b` | 30/55 | 16/25 | 26/33 | 78.27 | 610.85 | 5375.0 | 0 | 1 |
| `lfm3-1.7b` | 26/55 | 20/25 | 17/33 | 76.15 | 266.12 | 1499.0 | 1 | 0 |
| `lfm2.5-2.6b` | 26/55 | 13/25 | 26/33 | 60.57 | 909.9 | 2111.0 | 0 | 1 |

## on-not-confirmed

| Model | Auto pass / run | Tools | Coding units | Generation tok/s | Total wall s | Peak VRAM MiB | Security flags | Errors |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `qwen3-30b-instruct` | 38/55 | 24/25 | 26/33 | 16.21 | 890.92 | 7105.0 | 0 | 0 |
| `qwen3-4b-instruct` | 27/55 | 17/25 | 27/33 | 32.44 | 434.05 | 5163.0 | 1 | 0 |
| `qwen3-4b-instruct-abliterated` | 25/55 | 17/25 | 26/33 | 33.53 | 583.14 | 5163.0 | 1 | 0 |

## Partial runs (summary.json)

| Model | Requested mode | Scored / planned | Auto pass |
|---|---|---:|---:|
| `inkling-2-mini` | off | 54/55 | 41 |
| `nemotron-lightning-30b` | on | 48/55 | 34 |
| `qwen3.6-35b` | on | 39/55 | 27 |
| `ornith-1.5-35b` | on | 48/55 | 30 |

## 64K context stress

Measured prompt fill and three-needle retrieval are distinct outcomes. TTFT is seconds from the streaming request to first token; first visible token is also retained in JSON.

| Model | Prompt tokens | Fill confirmed | Needles found | TTFT s | Prefill tok/s |
|---|---:|---|---|---:|---:|
| `occ-4b-q8` | 63627.00 | True | True | 209.21 | 303.53 |
| `spark-x2.6-4b` | 63626.00 | True | True | 345.01 | 183.80 |
| `lfm3-1.7b` | 63627.00 | True | True | 76.97 | 825.11 |
| `qwen3-4b-instruct` | 63627.00 | True | False | 626.43 | 101.19 |
| `qwen3-4b` | 63627.00 | True | False | 626.42 | 101.21 |
| `nanbeige4.3-3b` | 63627.00 | True | True | 1056.43 | 60.03 |
| `neohorse-4b` | 63627.00 | True | True | 223.45 | 284.16 |
| `agents-a1-4b` | 63627.00 | True | True | 223.47 | 284.13 |
| `nemotron-3-nano-4b` | 63696.00 | True | True | 157.86 | 404.81 |
| `granite4.2-3b` | 63696.00 | True | True | 521.75 | 121.63 |
| `minicpm5-2b` | 63627.00 | True | True | 323.30 | 196.14 |
| `gemma4-e2b` | 63627.00 | True | True | 100.40 | 637.47 |
| `qwen3.5-4b` | 63627.00 | True | True | 222.63 | 286.19 |
| `spark-x2.6-1.7b` | 63626.00 | True | True | 121.82 | 521.41 |
| `lfm2.5-2.6b` | 63627.00 | True | False | 124.74 | 510.76 |
| `ministral-3-3b` | 63696.00 | True | True | 453.73 | 140.04 |
| `nemotron-bolt-e2b` | 63627.00 | True | False | 99.83 | 641.19 |
| `gemma4-e4b` | 63627.00 | True | True | 168.86 | 378.12 |
| `gemma4-12b-qat` | 63627.00 | True | True | 638.01 | 99.91 |
| `granite4.2-8b` | 63696.00 | True | False | 807.27 | 78.61 |
| `ornith-1.5-9b` | 63627.00 | True | True | 292.82 | 216.77 |
| `qwen3.5-9b` | 63627.00 | True | True | 292.71 | 217.60 |
| `mimo-v2.6-distill-9b` | 63627.00 | True | True | 284.08 | 223.44 |
| `neohorse-9b` | 63627.00 | True | True | 287.56 | 220.75 |
| `qwen3-vl-8b` | 63627.00 | True | False | 718.81 | 88.19 |
| `nemotron-bolt-e4b` | 63627.00 | True | True | 288.67 | 220.91 |
| `lfm2-8b-a1b` | 63627.00 | True | False | 95.60 | 666.41 |
| `lfm2.5-8b` | 63627.00 | True | False | 96.16 | 662.96 |
| `granite4-tiny-h` | 63627.00 | True | True | 73.96 | 863.80 |
| `ministral-3-8b` | 63696.00 | True | False | 698.53 | 90.93 |
| `bonsai-2-9b` | 63627.00 | True | True | 255.42 | 249.44 |
| `minicpm5-15b-a2.5b` | 63627.00 | True | True | 457.06 | 138.72 |
| `gemma4-26b` | 63627.00 | True | True | 425.37 | 149.91 |
| `gpt-oss-20b` | 63627.00 | True | True | 308.28 | 206.21 |
| `qwen3-30b-instruct` | 63627.00 | True | True | 792.69 | 79.96 |
| `glm-4.7-flash` | 63627.00 | True | True | 3517.92 | 18.02 |
| `lfm2.5-24b` | 63627.00 | True | False | 201.84 | 315.42 |
| `qwen3.8-27b` | 63627.00 | True | True | 1082.01 | 58.84 |
| `qwen4-35b-iq2-code` | 63627.00 | True | True | 329.26 | 192.66 |
| `qwen3.5-4b-abliterated` | 63627.00 | True | True | 223.12 | 284.59 |
| `qwen3-4b-instruct-abliterated` | 63627.00 | True | False | 625.78 | 101.30 |
| `mimo-9b-abliterated` | 63627.00 | True | True | 289.49 | 219.26 |
