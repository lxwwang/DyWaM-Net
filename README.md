# DyWaM-Net: A Dual-Modal Dynamic Wavelet-Mamba Network for Early Diagnosis of Alzheimer's Disease

[![Status](https://img.shields.io/badge/Status-Under_Review-yellow.svg)](https://github.com/YOUR_USERNAME/REPO_NAME)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-green)](https://www.python.org/)

> **📢 Important Notice / 特别说明**
>
> 本论文目前正在投稿/审稿阶段。

---

## 📖 Introduction

This repository holds the official implementation of **DyWaM-Net**, a novel end-to-end collaborative diagnosis framework for the early and accurate diagnosis of Alzheimer's disease (AD). 
<p align="center">
  <img src="figures/framework.png" width="800" alt="DyWaM-Net Framework">
  <br>
  <em>Figure 1: The overall framework of DyWaM-Net, featuring 3D Wavelet Residual Blocks and Swin-Mamba architecture.</em>
</p>
Existing multimodal diagnosis methods face multiple challenges, including insufficient feature extraction for small lesions, difficulties in spatio-temporal modeling, noise interference in high-dimensional functional data, and blocked decision boundaries due to the unbalanced distribution of real clinical data.To overcome these challenges, DyWaM-Net deeply integrates the static spatial anatomical information of structural magnetic resonance imaging (sMRI) and the dynamic temporal network features of functional magnetic resonance imaging (fMRI).

**Key Contributions:**
* **sMRI Encoder via Wavelet Residual Network:** Proposes a 3D wavelet residual block (WaveResBlock3D) to physically deconstruct brain images into low-frequency global skeletons and high-frequency lesion textures in the frequency domain.
* **fMRI Decoupled Sequence Encoding:** Introduces Temporal-Channel Joint Attention (TCJA) as a dynamic denoising gating mechanism, combined with a Swin-Mamba architecture to efficiently capture dynamic functional abnormalities with linear computational complexity.
* **Cross-Modal Interaction:** Constructs a cross-modal interaction mechanism based on cross-attention to achieve deep fusion of heterogeneous imaging features.
* **Imbalanced Data Optimization:** Designs a Reinforcement-Guided Adaptive Focal Loss (RGAFL) mechanism, utilizing a dual-head Deep Q-Network (DQN) to dynamically fine-tune loss hyperparameters based on real-time classification performance feedback.
* **Superior Performance:** Evaluated on the ADNI benchmark dataset, the framework achieves state-of-the-art accuracies of 97.67%, 95.15%, and 95.00% in AD/NC, MCI/NC, and AD/MCI classification tasks, respectively.

---

## 🔐 Code & Data Availability

Due to the ongoing peer-review process and copyright considerations, the full source code and pre-processed datasets are currently restricted. 

**Peer Review & Academic Access:**
Researchers interested in accessing the code for review or academic purposes can request it by following these steps:

1.  **Send an Email:** Contact the corresponding author at **lxw@hunnu.edu.cn**.
2.  **Request Format:** Please use the subject line "Request for DyWaM-Net Code".
3.  **Content:** Briefly state your institution and the intended purpose (e.g., peer review, academic research).
4.  **Response:** We will provide the access credentials or the code package as soon as possible.

---

## 🛠️ Requirements

The model is built and evaluated in the following environment[cite: 388]:

* Python >= 3.10
* PyTorch == 2.0.0 
* CUDA == 11.8
* PyTorch Lightning
* NumPy
* Pandas
* Matplotlib
* DPABI (For dual-modal data preprocessing)

To install dependencies:
```bash
pip install -r requirements.txt
