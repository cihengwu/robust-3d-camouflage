<h1 align="center">
  <strong>Robust 3D Adversarial Camouflage<br>Across Detectors and Conditions</strong>
</h1>

<p align="center">
  Ciheng Wu<sup>1</sup> &nbsp;&middot;&nbsp; Min Liu<sup>1,*</sup> &nbsp;&middot;&nbsp; Xiao Liu<sup>2,1</sup> &nbsp;&middot;&nbsp; Minming Ye<sup>2,1</sup> &nbsp;&middot;&nbsp; Chule Yang<sup>1</sup> &nbsp;&middot;&nbsp; Naiyang Guan<sup>1,*</sup>
</p>

<p align="center">
  <sup>1</sup> Academy of Military Science, Beijing, China<br>
  <sup>2</sup> Shanghai Jiao Tong University, Shanghai, China
</p>

<p align="center">
  <sup>*</sup> Corresponding authors: <strong>Min Liu</strong> and <strong>Naiyang Guan</strong>
</p>

<p align="center">
  <strong>Accepted to AAAI 2027 (Main Track)</strong>
</p>

<p align="center">
  <kbd>Paper &middot; Coming soon</kbd>
  &nbsp;&nbsp;
  <kbd>Code &middot; Coming soon</kbd>
</p>

<p align="center">
  <a href="https://github.com/cihengwu/robust-3d-camouflage/archive/HEAD.zip">
    <img src="https://img.shields.io/badge/downloads-ZIP-green.svg" alt="Download ZIP">
  </a>
  &nbsp;
  <a href="https://github.com/cihengwu/robust-3d-camouflage">
    <img src="https://visitor-badge.laobi.icu/badge?page_id=cihengwu.robust-3d-camouflage&amp;left_text=visitors" alt="Visitors">
  </a>
  &nbsp;
  <a href="https://github.com/cihengwu/robust-3d-camouflage/stargazers">
    <img src="https://img.shields.io/github/stars/cihengwu/robust-3d-camouflage.svg?style=social" alt="GitHub Stars">
  </a>
</p>

<!-- After publication, replace the Paper placeholder above with a link to the paper. -->

## <a name="news"></a>🔥 News

- **2026-11-30:** Our paper is accepted at **AAAI 2027 (Main Track)**.

---

## <a name="pipeline"></a>🧩 Pipeline

<p align="center">
  <img src="assets/overview.png" alt="Overview of the ADR, DDR, and TCO framework" width="900">
</p>

<p align="center">
  <em>Framework overview, reproduced from Figure 2 of the paper.</em>
</p>

## <a name="contents"></a>🔗 Contents

- [Overview](#overview)
- [Camouflage Preview](#camouflage)
- [Code and Reproduction](#code)
- [Citation](#citation)

## <a name="overview"></a>📌 Overview

This is the project repository for **Robust 3D Adversarial Camouflage Across Detectors and Conditions**, accepted to **AAAI 2027 (Main Track)**.

We study full-surface vehicle camouflage that transfers across object detectors and physical conditions. The framework combines three components:

- **Appearance Dependency Reduction (ADR):** structured multi-scale UV representation and observation-guided appearance composition.
- **Detector Dependency Reduction (DDR):** class-agnostic regional supervision from pre-NMS detector evidence.
- **Tail-Aware Condition Optimization (TCO):** mean-worst transformation risk and visibility-balanced texture updates.

The camouflage is optimized against **YOLOv3 only** and evaluated on the source detector and **seven black-box detectors**.

## <a name="camouflage"></a>🎨 Camouflage Preview

<p align="center">
  <img src="assets/texture_preview.png" alt="Preview of our camouflage texture from Figure 1" width="150">
  &nbsp;
  <img src="assets/rendered_examples.png" alt="Our camouflage in two rendered scenes" width="650">
</p>

<p align="center">
  <em>Texture preview and rendered examples, reproduced from Figure 1. The examples use YOLOv3.</em>
</p>

The paper reports a mean **AP@0.5 of 3.90%** across the source detector and seven black-box detectors. Lower AP@0.5 indicates stronger attacks.

## <a name="code"></a>💻 Code and Reproduction

**Coming soon.**

Source code, environment setup, training configurations, and evaluation instructions are being prepared for release.

## <a name="citation"></a>📎 Citation

If you use the adversarial camouflage textures from this work or build upon our method in your research, **please cite our paper**.

<!-- The official BibTeX entry will be added here after publication. -->
