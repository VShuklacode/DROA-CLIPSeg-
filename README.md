<div align="center">

<h1 align="center">DROA-CLIPSeg</h1>

<h3>DROA-CLIPSeg: Prompt-Guided Thin Crack Segmentation in Low-Light Conditions</h3>

Vinita Shukla<sup>1</sup>, Partibha Jangra<sup>1</sup>, Vinayak Pathak<sup>2</sup>, Praful Hambarde<sup>1</sup>, Amit Shukla<sup>1</sup>

<sup>1</sup> Indian Institute of Technology Mandi &nbsp;&nbsp; <sup>2</sup> Indian Institute of Technology Kanpur

[![BMVC 2026](https://img.shields.io/badge/BMVC-2026-blue.svg)](https://github.com/VShuklacode/DROA-CLIPSeg)

[**Overview**](#-overview) | [**Get Started**](#%EF%B8%8F-lets-get-started) | [**Results**](#-results) | [**Citation**](#-citation) | [**Q&A**](#-q--a)

</div>

---

## 🛎️ Updates

* **`August 2026`**: Repository initialized. Code, checkpoints, and CrackLingo-9K/12K annotations are being prepared for release — stay tuned!

---

## 🔭 Overview

Pavement crack segmentation under low light is degraded by reduced contrast, shadows, headlight glare, joints, stains, and wet seams. Existing crack segmentation methods mostly assume good illumination. Low-light enhancement methods improve visual quality, but they do not explicitly preserve crack topology. To address these limitations, we formulate low-light crack segmentation as a degradation-aware, prompt-grounded structural-defect segmentation problem and propose DROA-CLIPSeg, a parameter-efficient framework that adapts a frozen CLIPSeg vision–language backbone using two lightweight modules. QKV Low-Rank Adaptation is injected into the Q/K/V projections of the vision and text encoders to improve crack-specific image–text alignment without backbone fine-tuning. The proposed Domain-Residual Orthogonal Adapter (DROA) decomposes intermediate features into a dominant crack-domain branch, which captures recurring low-light crack patterns, and an orthogonal residual branch, which preserves faint, thin, and fragmented evidence usually suppressed by noise, shadow, or over-smoothing. We also introduce CrackLingo-9K and CrackLingo-12K, text-augmented versions of Crack9k and Crack12k with crack-aware prompts. Training only ~1.93M parameters, corresponding to 1.3% of the full model, DROA-CLIPSeg outperforms 9 zero-shot and 4 fine-tuned vision–language baselines on both splits, generalises zero-shot to MVTec-AD across textures and defect morphologies, and is supported by extensive ablations.

<div align="center">
  <img src="img/architecture.png" alt="DROA-CLIPSeg Architecture Overview" width="90%">
  <p><em>Overview of DROA-CLIPSeg: QKV-LoRA adaptation of the frozen CLIPSeg vision–language backbone, with the Domain-Residual Orthogonal Adapter (DROA) splitting intermediate features into a dominant crack-domain branch and an orthogonal residual branch under an energy-gated fusion.</em></p>
</div>

**Key properties:**
- 🏋️ Only **~1.93M trainable parameters** — 1.3% of the full model
- 🏆 Outperforms **9 zero-shot and 4 fine-tuned** vision–language baselines on Crack9k and Crack12k
- 🌗 Explicitly handles **low-light degradation** (shadows, glare, stains, wet seams) without a separate enhancement stage
- 🔎 Generalises **zero-shot to MVTec-AD** across textures and defect morphologies
- 🗣️ Introduces **CrackLingo-9K / CrackLingo-12K**, crack-aware text-augmented benchmarks

**Contributions:**
1. A parameter-efficient, prompt-guided framework for thin, low-light crack segmentation that adapts a fully frozen CLIPSeg backbone, training only ~1.9M new parameters.
2. The **Domain–Residual Orthogonal Adapter (DROA)**, complementing LoRA by routing crack-specific evidence through orthogonal dominant and residual subspaces under an energy-gated injection.
3. Crack-aware text annotations of Crack9k/Crack12k (**CrackLingo-9K/12K**) with location, surface, and type descriptions.
4. Extensive experiments and ablations showing consistent Dice/IoU gains on both benchmarks, with the largest improvements on thin-crack subsets.

---

## 🗝️ Let's Get Started!

> **Note:** Code and pretrained weights are being finalized and will be pushed here incrementally. Clone and pull again for updates.

### Prerequisites

- Python 3.10
- CUDA-capable GPU (recommended) or CPU
- Conda

### 1. Clone the Repository

```bash
git clone https://github.com/VShuklacode/DROA-CLIPSeg.git
cd DROA-CLIPSeg
```

### 2. Set Up Environment

```bash
conda create -n droa_clipseg python==3.10
conda activate droa_clipseg
pip install -r requirements.txt
```

### 3. Datasets

We release **CrackLingo-9K** and **CrackLingo-12K**, crack-aware text-augmented versions of Crack9k and Crack12k with location, surface, and type (thin/thick/none) prompts. Download links and preprocessing scripts will be added here.

### 4. Training / Inference

Training and inference scripts (QKV-LoRA + DROA adapters on frozen CLIPSeg) are being cleaned up for release. Check the **Updates** section above for progress.

---

## 📊 Results

Full quantitative comparisons against 9 zero-shot and 4 fine-tuned vision–language baselines on Crack9k, Crack12k, and zero-shot generalisation to MVTec-AD are reported in the paper. Tables/plots will be mirrored here once the repository is finalized.

---

> *If this work is useful to you, please consider giving this repo a ⭐️ **star** ⭐️ and check back for code and checkpoint releases!*

---

## 📜 Citation

If this work contributes to your research, please consider citing our paper:

```bibtex
@inproceedings{shukla2026droaclipseg,
  title     = {DROA-CLIPSeg: Prompt-Guided Thin Crack Segmentation in Low-Light Conditions},
  author    = {Shukla, Vinita and Jangra, Partibha and Pathak, Vinayak and Hambarde, Praful and Shukla, Amit},
  booktitle = {British Machine Vision Conference (BMVC)},
  year      = {2026}
}
```

---

## 🤝 Acknowledgments

Our model builds upon [CLIPSeg](https://github.com/timojl/clipseg).

---

## 🙋 Q & A

***For any questions, please feel free to contact us at [vinitash393@gmail.com](mailto:vinitash393@gmail.com).***
