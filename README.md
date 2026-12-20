# DLC Assignment 1 — Leakage-Free Intrusion Detection on CIC-IDS2017

**Course:** Deep Learning in Cybersecurity (DLC), Astana IT University, 2026–2027
**Student:** Alisher Inzhil — CS-2407 · **Instructor:** Tulenov Beibarys

Binary flow-level intrusion detection (BENIGN vs attack) on CIC-IDS2017 with a leakage-free protocol:
group-aware 70/15/15 split of Monday–Thursday captures (contiguous time blocks, embargo, session purge,
zero-overlap proof), the complete Friday capture held out as an unseen-attack regime shift, and all
preprocessing, tuning and thresholds fitted on Train/Validation only.

Models: Logistic Regression, HistGradientBoosting and a PyTorch residual MLP (BatchNorm, Dropout,
AdamW, weighted BCE / focal loss, early stopping, validation-calibrated threshold), evaluated over 3 seeds.

## Contents
| Path | What |
|---|---|
| `Assignment1_DLC.ipynb` | All code (Parts A–D) |
| `report/` | LaTeX report (AITU template); compile `memoirthesis.tex` with pdfLaTeX |

## How to reproduce
1. Download CIC-IDS2017 (`GeneratedLabelledFlows.zip` preferred) from the Canadian Institute for Cybersecurity and put the 8 CSV files in `data/` (or set the environment variable `CIC_DIR`).
2. `pip install torch scikit-learn pandas numpy matplotlib seaborn`
3. Run all cells of `Assignment1_DLC.ipynb`. The last cell creates `results_for_report.zip`.
4. Unzip it into `report/results/` and compile the report.

Seeds: split 42; models 42, 1024, 2026. Results in the report were computed on a 2-vCPU cloud Linux workspace (CPU only, full dataset); the notebook also runs on a laptop with a CUDA GPU.

The dataset itself is not included (size and licence).

## Use of Generative AI
Claude (Anthropic) was used extensively: it wrote and executed the code and drafted most of the report. See Appendix B of the report.

## Main results (Test: Mon–Thu held-out blocks; Shift: unseen Friday)
| Model | Test PR-AUC | Test Recall | Test FPR | Friday PR-AUC | Train time (s) |
|---|---|---|---|---|---|
| Logistic Regression | 0.9567 | 0.834 | 1.90% | 0.853 | 40.6 |
| HistGradientBoosting (3 seeds) | 0.9993 ± 0.0001 | 0.907 | 0.04% | 0.970 | 20.8 |
| Residual MLP (3 seeds) | 0.9987 ± 0.0004 | 0.908 | 0.19% | 0.878 | 141.4 |

Full report: `DLC_Assignment1_Report.pdf`.
