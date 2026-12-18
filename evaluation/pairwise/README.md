# Human Preference & Pairwise Evaluation

This module provides a lightweight web application for anonymous A/B/Tie human preference evaluation and Bradley-Terry Elo aggregation.

## Overview

For each comparison task, raters view the interaction history video, ground-truth future video, action instruction, and two anonymized model predictions (**A** and **B**) in randomized order, then select **A**, **B**, or **Tie**. Choices are aggregated via maximum-likelihood Bradley-Terry estimation and converted to Elo ratings:

$$E_a = 1500 + \frac{400}{\ln 10}(s_a - \bar{s})$$

## Installation

```bash
pip install -e ".[pairwise]"
```

## Usage

### 1. Prepare a Study Manifest

Build a study manifest from model case files (see [`study.example.json`](study.example.json) for the schema):

```bash
python -m evaluation.pairwise.prepare --help
```

### 2. Launch the Annotation Server

```bash
bash evaluation/pairwise/run.sh   --study evaluation/pairwise/study.example.json   --db results/pairwise/votes.sqlite3   --host 127.0.0.1 --port 8920
```

Open `http://127.0.0.1:8920` in a modern browser (Chrome/Edge). Progress is stored in SQLite and supports resuming across sessions and multiple raters.

### 3. Generate Bradley-Terry Elo Report

```bash
python -m evaluation.pairwise.report   --study evaluation/pairwise/study.example.json   --db results/pairwise/votes.sqlite3   --output results/pairwise/report
```

### 4. Automated Pairwise VLM Evaluation (Optional)

To run an OpenAI-compatible VLM as a pairwise judge on 8-frame contact sheets:

```bash
python -m evaluation.pairwise.model_study --help
python -m evaluation.pairwise.model_judge --help
```
