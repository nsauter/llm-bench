# Reproducing and extending

## What this public repository provides

- `benchmark/suite.json`: exact cases, German prompts, system messages, tool schema arrays and Python unit-test fixtures.
- `benchmark/config.json`: historical configuration and original runner hash.
- `benchmark/catalog_snapshot.json`: source model revisions, file sizes and hashes.
- `results/`: original aggregate results plus compact per-case judgments and context measurements.
- `provenance/`: host metadata, model identities and original file SHA-256 checksums.

## What is intentionally not included

The original runner, adaptive mock-service source, image build files, coding sandbox implementation and generated stress inputs are **not in the public source release**. For byte-for-byte reproduction, those would need to be obtained separately from the benchmark author and matched against the recorded runner hash. This repository is therefore best understood as a **benchmark publication package**, not a one-command rerun bundle.

## Practical reuse

If you want to build on this benchmark, the safest path is:

1. Reuse the exact prompts, tool schemas and evaluation intent from `benchmark/suite.json` and `docs/TESTS.md`.
2. Keep your own scoring implementation clearly versioned and separate from the historical v5.1 scores.
3. Record model ID, revision/digests, quantization, backend version, hardware, available RAM, actual context, KV type, reasoning request and observed behavior.
4. Preserve failures and incomplete runs instead of reporting only successful models.

## Archive layout and integrity

`results/cases.jsonl.gz` is a compact projection of the 4,589 raw case records: it retains case flags, turn judgments, coding unit outcomes and per-request metric summaries; raw answers, tool traces, transcripts, duplicate turn metrics and telemetry samples were omitted. `results/context_stress.json` retains measurement summaries and calibration results but omits raw responses, generated answers and detailed samples. `results/review-template.csv` retains the historical review rows and blank manual fields, without answer text. `provenance/model_metadata.json` retains actual model identification, digests and template hashes, not copied upstream templates.

The original compressed results export (including raw responses, full transcripts, telemetry time-series and container logs) is intentionally not bundled in the Git repository. If published at all, it should be attached separately as a reviewed release asset.

### How to read `provenance/source_checksums.json`

`original_file_sha256` documents the files **as they appeared in the internal export archive**, not necessarily the published file. Checked after a fresh clone:

- Byte-identical to the archive original: `benchmark/suite.json`, `benchmark/config.json`, `benchmark/catalog_snapshot.json`, `results/ranking.csv`, `results/summary.json`, `provenance/host.json`.
- Redacted or re-projected before publication, so the hash differs by design: `results/context_stress.json` (see the omission notes above), `results/review-template.csv` (replaces the original `review.csv`) and `results/cases.jsonl.gz` (compressed projection of the original `results.jsonl`).

`.gitattributes` pins the repository to `* -text` so that no end-of-line conversion silently changes these bytes on checkout.
