# DPFA-Net: A Lightweight Hybrid Neural Network with Dual Path Feature Aggregation for Food Image Recognition (2025)

This repository contains the code and supplementary materials for our paper:

**Title:** DPFA-Net: A Lightweight Hybrid Neural Network with Dual Path Feature Aggregation for Food Image Recognition  
**Authors:** Xiangyi Zhu† (co-first), Wenli Zhang† (co-first), Yingnan Sheng† (co-first), Congrui Lv† (co-first), Guorui Sheng* (corresponding), Weiqing Min, Shuqiang Jiang  
**Venue:** Multimedia Systems (SCI, accepted 2025-12-05; recommended from ChinaMM 2025)  
**DOI:** Coming soon

## Paper

The paper (accepted PDF) is available at:

[🔗 Download PDF](DPFA-Net.pdf)

期刊主页：[Multimedia Systems](https://link.springer.com/journal/530)

## Abstract

DPFA-Net is a lightweight dual-path food image recognition network tailored for mobile and resource-limited devices. The local branch introduces an LR Block that overcomes traditional SSA’s constraint of modeling only intra-patch relations, capturing both cross-patch and intra-patch multi-level dependencies to strengthen feature interaction and context understanding. The global branch restructures PM-ViT, combining Mamba’s efficient sequence modeling with separable self-attention (SSA) to retain global modeling while reducing parameters and computation. This dual-path aggregation balances fine-grained detail capture and semantic awareness, addressing the “large intra-class, small inter-class” challenge in food images. On Food-101, Food-172, and UEC-256, DPFA-Net achieves leading performance with fewer parameters, improving MobileViTv2 by 1.5%–3.9%. (See PDF for full details.)

## Code Structure

- `DPFA-Net.pdf`: Accepted paper PDF  
- `src/` (planned): Source code  
- `configs/` (planned): Configurations  
- `scripts/` (planned): Training/inference scripts  
- `data/` (planned): Data notes or samples  
- `LICENSE`: To be added (plan: MIT)

## Citation

If you find this work useful, please cite:

```
@article{dpfa_net_2025,
  title   = {DPFA-Net: A Lightweight Hybrid Neural Network with Dual Path Feature Aggregation for Food Image Recognition},
  author  = {Zhu, Xiangyi and Zhang, Wenli and Sheng, Yingnan and Lv, Congrui and Sheng, Guorui and Min, Weiqing and Jiang, Shuqiang},
  journal = {Multimedia Systems},
  note    = {Accepted 2025-12-05; DOI: Coming soon. † Equal contribution (co-first authors); * Corresponding author},
  year    = {2025}
}
```

---

† Equal contribution; * Corresponding author (contact: shengguorui@ldu.edu.cn; other emails in paper). License planned as MIT—please confirm with co-authors before code release.
