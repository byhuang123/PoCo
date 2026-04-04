<h2 align="center">PoCo: Rethinking Position Embedding as a Context Controller for Multi-Reference and Multi-Shot Video Generation</h2>

<p align="center">
  <a href="https://poco-multiref-multishot.github.io/"><img src="https://img.shields.io/badge/Project-Page-2f80ed" alt="Project Page"></a>
  <img src="https://img.shields.io/badge/arXiv-Paper-b31b1b" alt="arXiv Paper">
  <img src="https://img.shields.io/badge/CVPR-2026-0a7f2e" alt="CVPR 2026">
</p>

<p align="center">
  Binyuan Huang<sup>1</sup>, Yuning Lu<sup>2,†</sup>, Weinan Jia<sup>2</sup>, Hualiang Wang<sup>3</sup>, Mu Liu<sup>4</sup>, Daiqing Yang<sup>1</sup>
</p>

<p align="center">
  <sup>1</sup>Wuhan University &nbsp;
  <sup>2</sup>University of Science and Technology of China &nbsp;
  <sup>3</sup>Hong Kong University of Science and Technology &nbsp;
  <sup>4</sup>Tsinghua University
  <br>
  <sup>†</sup>Corresponding author
</p>


PoCo (Position Embedding as a Context Controller) targets multi-reference, multi-shot video generation, where visually or semantically overlapping references often lead to reference confusion and incorrect shot-to-reference grounding.

PoCo addresses this with:

- **SideInfo-RoPE**: extends 3D-RoPE with a side-information axis (e.g., `@character_i`) to enable reference-aware attention routing beyond text-only semantic cues.
- **Hierarchical Cross-Attention (HCA)**: applies a hierarchical text-visibility mask, where reference tokens attend globally while shot tokens attend only to their corresponding shot captions.

## 🔥 News

- [2026-02-21] PoCo was accepted by CVPR 2026.
- [2026-04-04] Released the project page and arXiv version.
- [2026-04-04] Released the initial GitHub repository.

## 🚀 Release Plan

- [x] arXiv paper
- [x] Project page
- [x] Initial GitHub repository
- [ ] Core model code

## 🎬 Demo Videos

GIF previews are shown below. Click each preview to open the full `.mp4`.

| Case | @Character1 | @Character2 | Video |
| --- | --- | --- | --- |
| Case 1 | <img src="assets/cases/demo1/ref1_sq.png" width="160" height="160" alt="Case 1 reference 1"> | <img src="assets/cases/demo1/ref2_sq.png" width="160" height="160" alt="Case 1 reference 2"> | <a href="assets/cases/demo1/demo1.mp4"><img src="assets/cases/demo1/demo1.gif" width="220" alt="Case 1 GIF preview"></a> |
| Case 2 | <img src="assets/cases/demo2/ref1_sq.png" width="160" height="160" alt="Case 2 reference 1"> | <img src="assets/cases/demo2/ref2_sq.png" width="160" height="160" alt="Case 2 reference 2"> | <a href="assets/cases/demo2/demo2.mp4"><img src="assets/cases/demo2/demo2.gif" width="220" alt="Case 2 GIF preview"></a> |
| Case 3 | <img src="assets/cases/demo3/ref1_sq.png" width="160" height="160" alt="Case 3 reference 1"> | <img src="assets/cases/demo3/ref2_sq.png" width="160" height="160" alt="Case 3 reference 2"> | <a href="assets/cases/demo3/demo3.mp4"><img src="assets/cases/demo3/demo3.gif" width="220" alt="Case 3 GIF preview"></a> |

### Hard Cases: Identity Exchange Control Under Semantic Overlap

These cases highlight scenarios where references share highly overlapping semantic attributes, making shot-level identity control difficult for text-only semantic routing.

`A`: `Shot1 -> @Character1`, `Shot2 -> @Character2`, `Shot3 -> @Character1`  
`B`: `Shot1 -> @Character2`, `Shot2 -> @Character1`, `Shot3 -> @Character2`

| Case | @Character1 | @Character2 | Video A | Video B |
| --- | --- | --- | --- | --- |
| Hard Case 1 | <img src="assets/cases/demo5/ref1_sq.jpg" width="160" height="160" alt="Hard Case 1 reference 1"> | <img src="assets/cases/demo5/ref2_sq.jpg" width="160" height="160" alt="Hard Case 1 reference 2"> | <a href="assets/cases/demo5/poco_group2_confuse1.mp4"><img src="assets/cases/demo5/poco_group2_confuse1.gif" width="180" alt="Hard Case 1 Video A GIF preview"></a> | <a href="assets/cases/demo5/poco_group2_confuse2.mp4"><img src="assets/cases/demo5/poco_group2_confuse2.gif" width="180" alt="Hard Case 1 Video B GIF preview"></a> |
| Hard Case 2 | <img src="assets/cases/demo6/ref1_sq.png" width="160" height="160" alt="Hard Case 2 reference 1"> | <img src="assets/cases/demo6/ref2_sq.png" width="160" height="160" alt="Hard Case 2 reference 2"> | <a href="assets/cases/demo6/poco_group9_confuse1.mp4"><img src="assets/cases/demo6/poco_group9_confuse1.gif" width="180" alt="Hard Case 2 Video A GIF preview"></a> | <a href="assets/cases/demo6/poco_group9_confuse2.mp4"><img src="assets/cases/demo6/poco_group9_confuse2.gif" width="180" alt="Hard Case 2 Video B GIF preview"></a> |

## 🧩 Pipeline

![PoCo Pipeline](assets/pipeline.png)

PoCo integrates reference images, per-shot captions, and latent video features in a multi-shot diffusion transformer pipeline. Its core modules are:

- **SideInfo-RoPE**: introduces a side-information axis in rotary embeddings to disambiguate reference identity during attention.
- **HCA**: applies hierarchical caption masking to preserve both global reference conditioning and per-shot text alignment.

## 📬 Contact

- Binyuan Huang: [by_huang@whu.edu.cn](mailto:by_huang@whu.edu.cn)
- Yuning Lu (Corresponding Author): [luyuningx@gmail.com](mailto:luyuningx@gmail.com)
