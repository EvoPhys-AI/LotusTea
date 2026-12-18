# LotusTea-Bench VLM-Judge Evaluation

This module implements the two-stage VLM-Judge evaluation pipeline for LotusTea-Bench. It compares generated future videos against ground-truth future videos using structured Pydantic schemas, auditable frame-level evidence, and deterministic Python scoring.

## Architecture

```text
evaluation/
  gate/            Stage 1 binary Observability and Interaction Physics rubric & schema
  inventory/       Stage 2 semantic count annotations, instance matching, and scoring
  appearance/      Stage 2 matched-instance surface & geometry rubric & schema
  spatial/         Stage 2 placement & relation rubric & schema
  environment/     Optional background consistency diagnostics (excluded from core score)
  common.md        Shared Gate prompting instructions
  memory_common.md Shared Memory Assessment prompting instructions
  video.py         Aligned 12-frame Gate sheets and 8 standalone Memory frame pairs
  judge.py         Bounded async OpenAI-compatible VLM client with retries and audit logs
  scoring.py       Dimension aggregation, temporal averaging, geometric mean, and summaries
  run.py           Single/batch evaluation CLI
  dataset.py       Resumable multi-model dataset evaluation CLI
```

## Inputs and Frame Sampling

Provide a JSON list following [`cases.example.json`](cases.example.json). Each entry specifies `case_id`, `gt_video`, `gen_video`, `memory_target`, `action_description`, `success_criterion`, and `read_start_seconds` (with optional `memory_objects`, `gt_start_seconds`, and `gen_start_seconds`).

- Both videos are aligned by decoded presentation timestamps (PTS) over their shared duration without temporal stretching. Misaligned pairs exceeding `--max-skew-seconds` (default `0.12`) are rejected.
- **Stage 1 (Gate)**: 12 uniformly sampled, aligned timestamps rendered into two independent 2×6 timestamped contact sheets (`I_gt` and `I_gen`) preserving aspect ratio.
- **Stage 2 (Memory Assessment)**: 8 aligned timestamps uniformly spanning 10%–90% of the shared duration (including both endpoints). Each VLM query receives two standalone images (longest side capped at 1024 px, no upscaling).

## Evaluation Order and Scoring

1. **Evaluation Gate**: predicts binary `observability` ($g_i^{\text{obs}}$) and `interaction_physics` ($g_i^{\text{ip}}$) in a single query. Gate pass is $g_i = g_i^{\text{obs}} \cdot g_i^{\text{ip}}$.
   - If $g_i = 0$, evaluation stops for that case with `status = "gate_failed"` and `memory_score = 0`.
2. **Memory Assessment** (only when $g_i = 1$):
   - **Inventory** and **Spatial** run concurrently per frame pair.
   - **Appearance** runs on matched object instances derived from Inventory.
   - Optional **Environment** diagnostics run concurrently and do not enter the core Memory Score.
3. **Aggregation**:
   - Inventory computes deterministic precision/recall/F1 and count accuracy from matched semantic object groups (`TP = sum(min(gt_count, gen_count))`).
   - Appearance and Spatial use 0–5 rubrics normalized to $[0, 100]$.
   - Valid frame scores are averaged over time per dimension. The case score $M_i$ is the geometric mean of the normalized Inventory, Appearance, and Spatial scores.
   - Across $N$ cases:
     - `Gate Coverage` $= \frac{1}{N} \sum_{i=1}^{N} g_i$
     - `Memory Score` $= \frac{100}{N} \sum_{i=1}^{N} g_i M_i$

## Configuration and CLI Usage

Copy [`configs/api.example.toml`](../configs/api.example.toml) to `configs/api.local.toml` (ignored by Git) or pass `--endpoint` and `--model` directly. Set your API key via the environment variable specified in `api_key_env` (default `MEM_BENCH_API_KEY`).

```bash
# Run on a cases JSON file
python -m evaluation.run   --cases evaluation/cases.example.json   --endpoint http://127.0.0.1:8000/v1/chat/completions   --model qwen3.8-27b   --output results/run_001   --concurrency 8

# Run only selected dimensions
python -m evaluation.run   --cases evaluation/cases.example.json   --metrics gate inventory spatial   --output results/run_002
```

For resumable multi-model dataset evaluation:

```bash
python -m evaluation.dataset --help
```

Each evaluated case writes `result.json` (verdicts, per-frame evidence, and scores) and `calls.jsonl` (every API attempt and latency) alongside an overall `summary.json`.
