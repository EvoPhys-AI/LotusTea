<div align="center">

<h1 align="center"><img src="assets/lotustea-logo.png" width="42" align="absmiddle" alt="LotusTea Logo">&nbsp; LotusTea-Bench: Benchmarking Interaction-Induced State Memory in Video World Models</h1>

<p align="center">
  <a href="https://evophys.com/lotustea/"><b>Webpage</b></a> &nbsp;|&nbsp;
  <a href="https://arxiv.org/abs/2612.28941"><b>Paper (arXiv)</b></a> &nbsp;|&nbsp;
  <a href="https://evophys.com/lotustea/explorer"><b>Benchmark Explorer</b></a> &nbsp;|&nbsp;
  <a href="https://huggingface.co/datasets/EvoPhys-AI/LotusTea"><b>Dataset (Hugging Face)</b></a>
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2612.28941"><img src="https://img.shields.io/badge/arXiv-2612.28941-b31b1b.svg" alt="arXiv"></a>
  <a href="https://evophys.com/lotustea/"><img src="https://img.shields.io/badge/Project-Homepage-94070A.svg" alt="Homepage"></a>
  <a href="https://evophys.com/lotustea/explorer"><img src="https://img.shields.io/badge/Interactive-Explorer-2B547E.svg" alt="Explorer"></a>
  <a href="https://huggingface.co/datasets/EvoPhys-AI/LotusTea"><img src="https://img.shields.io/badge/Hugging%20Face-Dataset-FFD21E.svg" alt="Dataset"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-blue.svg" alt="License"></a>
</p>

</div>

> [!NOTE]
> **Long-Term Maintenance & Community Feedback** — This repository is **actively and long-term maintained** by EvoPhys AI. Suggestions, bug reports, new model evaluation requests, and pull requests are warmly welcome via [GitHub Issues](https://github.com/EvoPhys-AI/LotusTea/issues)!

## 📣 News

- **December 19, 2026 (Upcoming)** — Releasing the **LotusTea-Bench v1 Test Split** (**1,797 instances**: remaining 599 cases × 3 embodiments, **inputs only** — interaction prefix and future actions; ground truth and annotations withheld for leaderboard evaluation) on [Hugging Face](https://huggingface.co/datasets/EvoPhys-AI/LotusTea).
- **December 18, 2026** — Released the [LotusTea-Bench paper](https://arxiv.org/abs/2612.28941), [Project Homepage](https://evophys.com/lotustea/), interactive [Benchmark Explorer](https://evophys.com/lotustea/explorer), evaluation suite, and the **Validation Split** (**150 instances**: 50 representative cases × 3 embodiments, with full ground truth and annotations) on [Hugging Face](https://huggingface.co/datasets/EvoPhys-AI/LotusTea).

## ✨ Highlights

<p align="center">
  <img src="assets/teaser.png" width="92%" alt="LotusTea-Bench Overview">
</p>

<p align="center"><em><b>LotusTea-Bench at a glance.</b> 1,947 evaluation instances across 53 task categories in real-world and simulated environments, supporting human and robot embodiments with Text Control, Direct Action, and Visual Signals.</em></p>

- 🧠 **Interaction-Induced State Memory** — Tests whether action-conditioned video world models (VWMs) retain the latest valid object states (inventory, appearance, spatial relations) established by past interactions and recover them upon subsequent revelation.
- ⏱️ **Controlled Memory Demands** — Systematically varies **Memory Duration** (3.97–591.07 s) and four **Memory Interference** factors: *memory load*, *distracting events*, *object similarity*, and *repeated state updates*.
- 🌍 **Unified Real + Sim Benchmark** — 649 real-world human interactions (Meta Quest 3) reconstructed in simulation for **Fourier GR-1** and **AgiBot Genie-01**, yielding **1,947 instances** across **53 task categories** and three action interfaces (*Text Control*, *Direct Action*, *Visual Signals*).
- 🔍 **Two-Stage VLM-Judge Evaluation** — Separates target-revelation failures (**Evaluation Gate**: *Observability* & *Interaction Physics*) from historical state-recovery errors (**Memory Assessment**: *Inventory*, *Appearance*, *Spatial*).
- 🧭 **Interactive Diagnostics** — Inspect per-category breakdowns, failure taxonomies, and frame-level evidence in the hosted **[Benchmark Explorer](https://evophys.com/lotustea/explorer)**.

## 🎥 Product Walkthrough

https://github.com/user-attachments/assets/0d547390-0fa3-4685-8f6c-a5d17d2b15bb

<p align="center">
  <em>Download HD version (4m20s):</em>
  <a href="https://github.com/EvoPhys-AI/LotusTea/releases/download/v1.0/LotusTea-Bench-Product-Walkthrough-1080p.mp4"><b>1080p MP4 (24 MB)</b></a>
  &nbsp;|&nbsp;
  <a href="https://github.com/EvoPhys-AI/LotusTea/releases/download/v1.0/LotusTea-Bench-Product-Walkthrough-1440p.mp4"><b>1440p 2K MP4 (101 MB)</b></a>
</p>

## 🎬 Visual Examples

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/01-cup-history.gif" width="100%" alt="Interaction History">
      <br><sub><b>Interaction History:</b> objects hidden, covered, and swapped before leaving view.</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/02-cup-reveal.gif" width="100%" alt="Target Revelation">
      <br><sub><b>Read &amp; State Recovery:</b> reopening the target must recover the latest updated state.</sub>
    </td>
  </tr>
</table>

## 🏆 Leaderboard

Overall results across 15 VWM settings (see [arXiv:2612.28941](https://arxiv.org/abs/2612.28941), Table 2). **Bold** and *italic* denote best and second-best within each action-interface group.

| Model | Interface | Size | Elo ↑ | Win (%) ↑ | **Mem ↑** | Gate ↑ | IP ↑ | Obs ↑ | **M@P ↑** | Inv ↑ | App ↑ | Spa ↑ | LPIPS ↓ | MS-SSIM ↑ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Seedance 2.5** | Text-Control | 🔒 | **1935.1** | 90.0 | *54.65* | 88.4 | 88.6 | *99.8* | **61.79** | **64.4** | *78.2* | **57.0** | **0.426** | **0.399** |
| **Seedance 2.0** | Text-Control | 🔒 | *1885.3* | 87.0 | **54.79** | *90.3* | *90.3* | *99.8* | *60.68* | *63.1* | **80.0** | *52.6* | *0.460* | *0.355* |
| **Seedance 2.0 Mini** | Text-Control | 🔒 | 1884.2 | 88.0 | 49.02 | **90.4** | **90.4** | **100.0** | 54.20 | 57.4 | 73.7 | 45.7 | 0.466 | 0.353 |
| MiniMax-H3 | Text-Control | 33B | 1685.8 | 73.0 | 19.51 | 57.6 | 57.6 | 98.8 | 33.85 | 48.7 | 59.2 | 32.2 | 0.625 | 0.233 |
| SkyReels V3 | Text-Control | 14B | 1569.1 | 60.0 | 13.69 | 46.1 | 46.5 | 98.6 | 29.72 | 38.7 | 57.4 | 20.8 | 0.555 | 0.267 |
| SkyReels V2 | Text-Control | 14B | 1465.3 | 48.0 | 6.44 | 48.7 | 48.8 | 94.1 | 13.22 | 23.3 | 30.9 | 9.5 | 0.580 | 0.245 |
| VERA | Text-Control | 14B | 1407.9 | 42.0 | 1.68 | 15.7 | 18.5 | 83.7 | 10.66 | 16.2 | 18.9 | 11.6 | 0.508 | 0.330 |
| LVP | Text-Control | 14B | 1375.0 | 37.0 | 5.08 | 39.1 | 45.8 | 74.1 | 12.98 | 17.0 | 21.7 | 13.6 | 0.638 | 0.260 |
| Wan VACE | Text-Control | 14B | 1369.6 | 37.0 | 3.54 | 31.3 | 31.3 | 97.1 | 11.31 | 20.3 | 30.5 | 12.3 | 0.655 | 0.189 |
| LongCat | Text-Control | 13.6B | 1314.1 | 30.0 | 9.22 | 40.8 | 44.4 | 85.4 | 22.58 | 31.9 | 42.0 | 17.5 | 0.596 | 0.218 |
| **GE-SIM** | Direct-Action | 2B | **1483.2** | 50.0 | **33.68** | **52.8** | **55.8** | **76.8** | **63.79** | **75.2** | **86.2** | **65.6** | **0.239** | **0.705** |
| DreamDojo | Direct-Action | 2B | *1205.7* | 19.0 | *0.22* | *2.3* | *2.3* | *50.1* | *9.51* | *10.7* | *10.2* | *53.8* | *0.345* | *0.599* |
| **RynnWorld** | Visual-Signal | 5B | **1357.3** | 36.0 | **3.31** | **17.4** | **18.5** | *69.2* | *19.02* | *24.7* | *21.1* | *20.8* | *0.599* | **0.345** |
| Hand2World | Visual-Signal | 5B | *1283.0* | 27.0 | 0.67 | *14.3* | *15.7* | 32.8 | 4.65 | 8.7 | 6.9 | 4.3 | **0.542** | 0.303 |
| DWM | Visual-Signal | 5B | 1279.4 | 26.0 | *1.28* | 4.5 | 4.6 | **93.5** | **28.76** | **35.6** | **29.3** | **27.7** | 0.623 | *0.315* |

<p align="center">
  <img src="assets/radar_model_gallery.png" width="96%" alt="Capability Profiles">
</p>

<table>
  <tr>
    <td align="center" width="54%">
      <img src="assets/memory_duration.png" width="100%" alt="Memory Duration Scaling">
      <br><sub><b>Memory Duration:</b> performance degrades as interaction histories lengthen.</sub>
    </td>
    <td align="center" width="46%">
      <img src="assets/error_taxonomy.png" width="100%" alt="Error Taxonomy">
      <br><sub><b>Error Taxonomy:</b> dominant failures shift from interaction execution to entity content.</sub>
    </td>
  </tr>
</table>

## 🗺️ Roadmap / TODO

- [x] Release technical report ([arXiv:2612.28941](https://arxiv.org/abs/2612.28941)), [Homepage](https://evophys.com/lotustea/), and interactive [Benchmark Explorer](https://evophys.com/lotustea/explorer)
- [x] Release **LotusTea-Bench v1 Validation Split** (50 cases × 3 embodiments = 150 instances, with full GT & annotations) on [Hugging Face](https://huggingface.co/datasets/EvoPhys-AI/LotusTea)
- [x] Release two-stage VLM-Judge, automated video metrics, and pairwise Elo evaluation suite
- [ ] Release **LotusTea-Bench v1 Test Split** (599 cases × 3 embodiments = 1,797 instances, prefix + future action only) — **Dec 19, 2026**
- [ ] **Open official Leaderboard submission & automated verification pipeline** for Test Split predictions
- [ ] Provide English task annotations alongside the Chinese annotations in `manifest.jsonl`
- [ ] Add ready-to-run inference adapters for more open-source video world models

## 🚀 Installation

Python 3.11+ is required.

```bash
git clone https://github.com/EvoPhys-AI/LotusTea.git
cd LotusTea

# Core VLM-Judge evaluation
pip install -r requirements-eval.txt

# Optional: automated perceptual/quality metrics and pairwise human-preference server
pip install -e ".[automated-perceptual,pairwise]"
```

## ⚡ End-to-End Evaluation on LotusTea-Bench v1

### Step 1. Download the Dataset from Hugging Face

Download the **Validation Split** (50 representative cases × 3 embodiments = 150 instances, ~1.9 GB, with full ground truth and annotations for local evaluation). The **Test Split** (remaining 599 cases × 3 embodiments = 1,797 instances, interaction prefix + future actions only) will be released on **December 19, 2026** for official leaderboard evaluation:

```bash
pip install -U huggingface_hub

# Download the Validation Split (150 instances across real, ge_sim, dreamdojo)
hf download EvoPhys-AI/LotusTea \
  --repo-type dataset \
  --local-dir ./data/LotusTea-Bench-v1

# Or download a single embodiment split (real, ge_sim, or dreamdojo)
hf download EvoPhys-AI/LotusTea \
  --repo-type dataset \
  --include "manifest.jsonl" "real/*" \
  --local-dir ./data/LotusTea-Bench-v1
```

### Step 2. Build an Evaluation Case Manifest from `manifest.jsonl`

Place your model predictions at `./predictions/<env>/<case_id>.mp4` (where `<env>` is `real`, `ge_sim`, or `dreamdojo`), then generate `cases_<env>.json`:

```bash
python - << 'PY'
import json
from pathlib import Path

data_root = Path("./data/LotusTea-Bench-v1")
pred_root = Path("./predictions/real")
env = "real"  # "real", "ge_sim", or "dreamdojo"
gt_key = "ground_truth/evaluation.mp4" if env == "real" else "ground_truth/prediction_gt.mp4"

cases = []
for line in (data_root / "manifest.jsonl").read_text(encoding="utf-8").splitlines():
    row = json.loads(line)
    if row["environment"] != env:
        continue
    pred_path = pred_root / f"{row['case_id']}.mp4"
    if not pred_path.exists():
        continue
    ann = json.loads((data_root / row["annotation"]).read_text(encoding="utf-8"))
    cases.append({
        "case_id": row["case_id"],
        "gt_video": str((data_root / row["files"][gt_key]["path"]).resolve()),
        "gen_video": str(pred_path.resolve()),
        "memory_target": ann["memory_target"],
        "action_description": ann.get("action_description", ""),
        "success_criterion": ann["success_criterion"],
        "memory_objects": ann.get("memory_objects", []),
        "read_start_seconds": 0.0,
    })

Path(f"cases_{env}.json").write_text(json.dumps(cases, ensure_ascii=False, indent=2), encoding="utf-8")
print(f"Prepared {len(cases)} cases -> cases_{env}.json")
PY
```

### Step 3. Run Two-Stage VLM-Judge & Automated Metrics

```bash
export MEM_BENCH_API_KEY="your-api-key"

# 1) Two-stage VLM-Judge (Gate: Observability + Interaction Physics; Memory: Inventory + Appearance + Spatial)
python -m evaluation.run \
  --cases cases_real.json \
  --endpoint http://127.0.0.1:8000/v1/chat/completions \
  --model qwen3.8-27b \
  --output results/my_model_real \
  --concurrency 8

# 2) Automated video metrics (MSE, MAE, PSNR, SSIM, MS-SSIM, LPIPS, Temporal L1)
python -m evaluation.automated.run \
  --cases cases_real.json \
  --output results/my_model_real_automated
```

You can also store local endpoint settings in `configs/api.local.toml` (copied from [`configs/api.example.toml`](configs/api.example.toml); ignored by Git) and omit `--endpoint` / `--model`.

See [`evaluation/README.md`](evaluation/README.md) for detailed formulas, rubrics, and dataset-level batch evaluation, [`evaluation/automated/README.md`](evaluation/automated/README.md) for automated metrics, and [`evaluation/pairwise/README.md`](evaluation/pairwise/README.md) for the anonymous A/B/Tie human preference server.

## 📁 Repository Structure

```text
LotusTea/
├── assets/                 # Visual figures and demo GIFs for documentation
├── configs/                # Example API and evaluation TOML configurations
├── evaluation/             # Core two-stage VLM-Judge pipeline, rubrics, and schemas
│   ├── gate/               # Stage 1: Observability & Interaction Physics
│   ├── inventory/          # Stage 2: Object presence, count, and semantic matching
│   ├── appearance/         # Stage 2: Matched-object surface and geometry fidelity
│   ├── spatial/            # Stage 2: Object placement and spatial relations
│   ├── environment/        # Optional background consistency diagnostics
│   ├── automated/          # Pixel, structural, perceptual, and temporal video metrics
│   └── pairwise/           # Anonymous A/B/Tie human evaluation UI and Elo reporting
├── tests/                  # Unit and regression tests
├── pyproject.toml
└── LICENSE
```

## 🧪 Running Tests

```bash
pytest
```

## 📝 Citation

If you find LotusTea-Bench useful in your research, please cite:

```bibtex
@article{fan2026lotustea,
  title   = {LotusTea-Bench: Benchmarking Interaction-Induced State Memory in Video World Models},
  author  = {Fan, Meihao and Di, Yuanlong Larry and Cheng, Hongyang and Hu, Sicheng and Wang, Jiaming and Ouyang, Weimin and Chen, YuTong and Jiang, Hao and Oh, Gyeryung and Xu, Yijie and Co, Peterson and Zhang, Shaolei and Zhang, Yuan and Zhou, Shiji and Zhao, Fangyuan and Ma, Rui and Fan, Ju and Zhao, Zhongxia and Tan, Huajie and Zhang, Shanghang},
  journal = {arXiv preprint arXiv:2612.28941},
  year    = {2026}
}
```

## 📄 License

This repository is released under the [Apache-2.0 License](LICENSE). The LotusTea-Bench v1 dataset is released under [CC BY 4.0](https://huggingface.co/datasets/EvoPhys-AI/LotusTea/blob/main/LICENSE).
