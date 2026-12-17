# GLRSNet

**Progressive Global–Local Feature Integration and Hierarchical Supervision for Building Extraction**

GLRSNet is a deep learning framework for building extraction from high-resolution remote sensing imagery.

## Overview

GLRSNet incorporates three major architectural designs:

- **Asymmetric Global–Local Encoding:** Extracts complementary global semantic and local spatial representations.
- **Progressive Feature Integration (PFI):** Integrates heterogeneous features through context refinement (CR), cross-branch fusion (CBF), and feature aggregation (FA).
- **Hierarchical Region–Boundary Supervision (HRBS):** Introduces region and boundary supervision at multiple decoding stages.

## Architecture

<p align="center">
  <img src="./assets/architecture.png" width="100%">
</p>

## Repository Structure

```text
GLRSNet/
├── assets/          # Architecture illustration
├── configs/         # Experiment configurations
├── models/          # Network implementations
├── train/           # Training scripts
├── infer/           # Inference scripts
├── utils4data/      # Data processing utilities
├── utils4train/     # Training utilities
└── README.md
```
