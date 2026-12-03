# SA-ViT: Spatially-Aware Hybrid Vision-Transformer for Virtual Spatial Gene Profiling

**Authors:** Ashutosh Bhoi, Aryan Vanupratap  
**Project Guide:** Mr. Amrutanshu Pradhan  

---

## Overview

**SA-ViT** predicts spatial transcriptomic gene expression directly from routine H&E-stained breast cancer histopathology images. The model combines a **ResNet-18** local nuclear morphology stem with a **Swin-Tiny** hierarchical Vision Transformer, injects normalized physical slide coordinates `(x, y)` via a coordinate MLP, and fuses local and global representations through a **Bidirectional Dense Cross-Attention Bottleneck** (`512-d` latent).

### System UML Architecture
![SA-ViT UML Architecture](architecture_diagrams/sa_vit_complete_project_uml.png)

---

## Pipeline Summary (`Papers and stuff/sa-vit-complete-pipeline (4).ipynb`)

1. **Data Ingestion & Preprocessing:** Automated AES decryption (`pyzipper`) of the **HER2ST** cohort (`36` sections, `13,620` spots), two-pass gene intersection (`11,871 -> 250` target genes forcing clinical markers `ESR1`, `MKI67`, `ERBB2`, `GRB7`), `CP10K -> ln(1+x) -> StandardScaler` normalization, `224×224` memory-mapped (`.npy`) patch banking, and section-level train/val split (`10,786` train / `2,834` val spots).
2. **Model & Optimization:** `SAViT` (`ResNet-18` + `Swin-Tiny` + `DenseCrossAttentionBottleneck` + `gene_head`) trained for `50` epochs with `AdamW`, cosine annealing, AMP mixed precision, and `CompositeGeneLoss` (`MSE + 0.5 * (1 - PCC)`).
3. **Post-Hoc Spatial Smoothing:** `apply_knn_smoothing(k=5)` models paracrine mRNA diffusion across neighboring tissue spots.
4. **Explainability & External Validation:** Native PyTorch **Grad-CAM** attribution on `cnn_backbone[-1]`, `ERBB2–GRB7` 17q12 genomic co-expression validation, and zero-shot cross-platform testing on **6** **10x Genomics Visium** breast cancer slides (`CID4290`, `CID4535`, `CID44971`, `1160920F`, `CID4465`, `1142243F`).

---

## Verified Benchmark Results (`sa-vit-complete-pipeline (4).ipynb`)

| Metric | Mean (All 250 Genes) | Top-50 Most Variable Genes |
| :--- | :---: | :---: |
| **Pearson Correlation (PCC)** | **0.4623** | **0.4944** |
| **Spearman Rank Correlation ($\rho$)** | **0.4461** | **0.4694** |
| **Classification Accuracy (High vs. Low)** | **69.29%** | **69.59%** |
| **AUC-ROC** | **0.7456** | **0.7553** |
| **MSE / RMSE / MAE** | **0.7585 / 0.8606 / 0.6786** | **0.8296 / 0.9034 / 0.7199** |

### Clinical Biomarkers & Biological Validation
- **`ERBB2` (HER2):** `0.6856` PCC, **`0.8982` AUC-ROC**, `82.25%` accuracy (`0.7896` Spearman $\rho$)
- **`GRB7`:** `0.6860` PCC, **`0.8399` AUC-ROC**, `77.42%` accuracy
- **`ESR1`:** `86.27%` accuracy, `0.7811` AUC-ROC
- **`MKI67`:** `0.7753` AUC-ROC
- **`ERBB2–GRB7` 17q12 Co-expression:** **`r = 0.853`** predicted (vs. `0.496` ground truth)
