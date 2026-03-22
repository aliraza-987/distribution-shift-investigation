# 🔬 Why AI Fails in the Real World — A Mathematical Investigation

## The Problem
I was reading about a medical AI system that achieved 99% accuracy 
in clinical trials — then failed when deployed in real hospitals. 
I couldn't stop thinking about one question: **why does this happen 
mathematically?** So I investigated it from first principles.

## What This Project Does
This project mathematically proves and visualizes the **Distribution 
Shift Problem** — one of the biggest unsolved challenges in AI today.

## Key Finding
> A model scoring **99.9% in the lab collapsed to 30.3%** in the 
> real world. Using KL Divergence, I mathematically proved WHY this 
> happens — and showed that even the standard fix (importance 
> weighting) has mathematical limits.

## Mathematical Concepts Used
- **KL Divergence** — measures distance between distributions
- **Importance Weighting** — the standard mathematical fix
- **Covariate Shift** — formal definition of the problem
- **Generalization Bounds** — why training loss ≠ real world loss

## Results
| Scenario | Accuracy |
|---|---|
| Hospital A (Training) | 99.9% |
| Hospital B (Real World) | 30.3% |
| KL Divergence | 17.64 |

## Visualizations
![Distribution Shift](plots/01_distribution_shift.png)
![Accuracy Collapse](plots/02_accuracy_collapse.png)
![Final Summary](plots/03_final_summary.png)

## Tech Stack
- Python, NumPy, Matplotlib, SciPy, Scikit-learn
- Jupyter Notebook

## Real World Impact
This problem affects:
- 🏥 Medical AI misdiagnosing patients in new hospitals
- 🚗 Self driving cars failing in new weather conditions
- 💬 LLMs degrading on new language patterns
- 📈 Financial models collapsing during market shifts