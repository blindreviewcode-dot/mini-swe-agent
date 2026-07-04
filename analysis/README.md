# Analysis Scripts

All scripts run on free Google Colab. No GPU required.

| Script | Purpose | Time |
|---|---|---|
| generate_all_figures.py | Generate all 4 paper figures | 5 min |
| reviewer_fixes.py | F2-F9 analyses (edit fraction, shuffling, sensitivity, burst, theory) | 10 min |
| benchmark_package.py | Create benchmark splits, evaluation script, protocol | 5 min |
| benchmark_complete.py | Stronger baselines (RF, GBM), rigorous protocols for Tasks 4-6 | 10 min |
| ecosystem_analysis.py | 134-agent ecosystem analysis from swe-bench/experiments | 5 min |

## Reproducing Results

1. Mount Google Drive with `all_scaffolds_parsed.json`
2. Clone this repo to Colab
3. Run any script top-to-bottom
4. Figures saved to `paper_figures/`
