# Federated Multi-Task Learning for Neonatal HIE (BONBID-HIE)

Research codebase, benchmark notebooks, evaluation reports, and IEEE LaTeX manuscript for:

> **Federated Multi-Task Learning for Neonatal HIE Lesion Segmentation, Severity Grading and Risk Estimation across MRI Acquisition Protocols**

## Repository Structure
- `notebooks/` — 3D medical image segmentation benchmark notebooks on BONBID-HIE:
  - `01_nnUNet_BONBID_HIE.ipynb`
  - `02_SegResNet_BONBID_HIE.ipynb`
  - `03_SwinUNETR_BONBID_HIE.ipynb`
- `paper/` — IEEE Transactions LaTeX manuscript (`main.tex`, `references.bib`)
- `reports/` — Benchmark and evaluation PDFs (`BONBID_HIE_Benchmark_Report.pdf`, `HIE_FL_Report.pdf`, `HIE_FL_MidSem_Evaluation_Report_v1.pdf`, `comparative_analysis.pdf`)

## Note on Dataset
Raw MRI NIfTI volumes (`ss,dataset.zip`) are excluded from version control due to size and medical data distribution policies.
