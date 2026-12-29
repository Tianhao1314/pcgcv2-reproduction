# Reproducing PCGCv2 on 8iVFB

[English report](report/PCGCv2_Reproduction_Report.pdf) · [中文报告](report/PCGCv2_Reproduction_Report_zh.pdf) · [Rate–distortion plots](figures/rd_curve.png) · [Training log](logs/training_epoch1-18.log)

How closely do the released PCGCv2 checkpoints reproduce the authors' reported **geometry compression** results?

I set up the CUDA and MinkowskiEngine environment, ran the evaluation, and compared the output with the original reference tables. I also ran a separate training experiment to check the optimization pipeline.

| Experiment | Protocol | Observation |
| --- | --- | --- |
| Released checkpoints | 4 sequences × 7 rates, D1 and D2 PSNR | Maximum absolute difference of **0.0025 dB** from the reference |
| Separate training run | 18 of 50 epochs, one checkpoint | D1 PSNR roughly 0.3–0.5 dB below the fully trained model at a similar bitrate |

Wang et al. developed PCGCv2 and supplied the code and pretrained models. This repository contains my reproduction report, figures, notes and logs. Use the [authors' implementation](https://github.com/NJUVISION/PCGCv2) to run the codec.

## Original work

- **Paper:** Jianqiang Wang, Dandan Ding, Zhu Li, Zhan Ma. *Multiscale Point Cloud Geometry Compression.* DCC 2021. [arXiv:2011.03799](https://arxiv.org/abs/2011.03799)
- **Code:** <https://github.com/NJUVISION/PCGCv2> (NJUVISION)

All credit for the method and the released models belongs to those authors.

## What I reproduced

Using the authors' **pre-trained models** (rate points r1–r7) and the standard 8iVFB test
sequences, I ran `test.py` on four sequences — longdress, loot, redandblack, soldier —
producing one rate–distortion curve (seven points) per sequence, then compared every point
against the authors' official result CSVs bundled in the repository.

![Rate–distortion curves: my results vs. the authors' official results](figures/rd_curve.png)

Solid lines are my results; dashed lines are the authors' official results. The two
overlap almost exactly. Comparing all **28 points** (4 sequences × 7 rate models)
numerically, the largest deviation in D1/D2 PSNR from the official results was
**0.0025 dB**. The comparison measures numerical agreement with the released checkpoints.

Representative numbers for the `longdress` sequence (full tables for all four sequences are
in the [reproduction report](report/)):

| Rate model | bpp | D1 PSNR (dB) | D2 PSNR (dB) |
|---|---|---|---|
| r1 | 0.024 | 60.89 | 63.65 |
| r2 | 0.047 | 66.25 | 69.41 |
| r3 | 0.092 | 69.92 | 72.96 |
| r4 | 0.152 | 71.93 | 75.37 |
| r5 | 0.246 | 73.60 | 77.52 |
| r6 | 0.316 | 74.36 | 78.33 |
| r7 | 0.400 | 75.13 | 79.24 |

## From-scratch training (optional extension)

As a further check I also ran `train.py` to train a model from scratch on the authors'
training set (~3.7 GB, ~20k `.h5` point clouds). Cloud-GPU budget was limited, so I stopped
at **epoch 18 of the paper's 50** (~9 hours of training).

![Training and validation loss vs. epoch](figures/train_loss.png)

Training and validation losses fell in the first few epochs and then flattened. I stopped at epoch 18, so this run only tests part of the original training schedule. The reference comparison above uses the authors’ checkpoints.

## Environment

I used the following environment for the published-checkpoint evaluation and the separate training run.

| Component | Version / Configuration |
|---|---|
| Cloud platform | RunPod (pay-as-you-go GPU cloud) |
| GPU | NVIDIA RTX 3090, 24 GB VRAM (Ampere) |
| OS | Ubuntu 18.04 |
| Container image | `pytorch/pytorch:1.8.1-cuda11.1-cudnn8-devel` |
| Python | 3.8.8 |
| CUDA | 11.1 (V11.1.105) |
| PyTorch | 1.8.1 + cu111 |
| MinkowskiEngine | 0.5.4 (compiled from source) |
| torchac | 0.9.3 |
| tmc3 | v12 (binary bundled in the repo) |
| Other | h5py, pandas 1.1.5, open3d 0.13, matplotlib 3.3.4, ninja |

## Reproduction checklist

1. **Keep a read-only copy of the reference CSV files.** The evaluation script writes into the same results directory as the original tables. Check the originals into a separate directory before running it.
2. **Match the runtime.** I installed OpenBLAS and Ninja before building MinkowskiEngine with the versions above. I pinned pandas and Matplotlib to keep the numerical dependencies compatible.
3. **Match each row by sequence and rate model.** Compare bits per point, point-to-point PSNR (D1) and point-to-plane PSNR (D2) separately. Keep the 18-epoch checkpoint out of the reference comparison.

## Repository contents

```
pcgcv2-reproduction/
├── README.md
├── report/        Reproduction report — English (.docx/.pdf) and original Chinese (_zh)
├── figures/       rd_curve.png (RD curves), train_loss.png (training loss)
├── docs/          My study & planning notes (written in Chinese, translated here)
│   ├── 7-day-reproduction-plan.md
│   ├── pre-work-preparation.md
│   ├── understanding-from-scratch.md
│   ├── glossary.md
│   └── glossary-with-examples.md
└── logs/          training_epoch1-18.log — raw log from the from-scratch training run
```

## Related repositories

Tooling that came out of this reproduction and the work that followed it:

- [pcc-eval-toolkit](https://github.com/Tianhao1314/pcc-eval-toolkit) — BD-rate / BD-PSNR,
  rate–distortion plots and codec consistency checks.
- [pcc-corpus-probe](https://github.com/Tianhao1314/pcc-corpus-probe) — multiscale occupancy
  statistics for point cloud corpora, and a measure of how far apart two corpora sit.
- [pcc-notes](https://github.com/Tianhao1314/pcc-notes) — learning notes on point cloud
  compression: representations, geometry and attribute coding, entropy models, evaluation.

## License & attribution

The reproduction report, figures, training log, and study notes in this repository are my
own work and may be used for academic reference with attribution. The PCGCv2 **method and
source code** are not included here and remain the property of their original authors under
the license of the [original repository](https://github.com/NJUVISION/PCGCv2).

— Tianhao Wu, 2026
