# Few-Shot Visual Anomaly Detection for Automated Industrial Quality Inspection

Low-cost AI visual inspection station using PatchCore, PaDiM, and Conv Autoencoder with 3-way uncertainty decisions on RTX 3050/5060 + STM32 Nucleo-F446RE.

## Setup
1. Create venv: `python -m venv .venv`
2. Install Anomalib: `pip install "anomalib[cu126]"` (RTX 3050) or `pip install "anomalib[cu130]"` (RTX 5060)
3. Install dependencies: `pip install -r requirements.txt`
