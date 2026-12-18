# Automated Video Metrics

This module computes complementary frame-aligned video similarity and quality metrics between ground-truth and generated future clips.

## Supported Metrics

- **Pixel fidelity**: MSE, MAE, PSNR
- **Structural similarity**: SSIM, MS-SSIM
- **Perceptual similarity** (optional `automated-perceptual` extra): LPIPS
- **Temporal consistency**: Temporal L1 (difference of frame-to-frame changes against ground truth)
- **No-reference image quality** (optional `automated-quality` extra): `pyiqa`-based metrics

## Installation

```bash
# Core pixel, structural, and temporal metrics
pip install -e ".[automated]"

# Add LPIPS perceptual distance
pip install -e ".[automated-perceptual]"
```

## Usage

```bash
python -m evaluation.automated.run   --cases evaluation/cases.example.json   --output results/automated_run_001
```

Run `python -m evaluation.automated.run --help` for sampling FPS, resolution alignment, and metric selection flags.
