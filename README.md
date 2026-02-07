# SVM Variants Survey & MATLAB Classification Benchmarks

## Overview
This project combines a structured survey of Support Vector Machines (SVM) with practical classification experiments. It covers soft-margin SVM theory, dual optimization, and kernel methods, then reviews key SVM variants designed to improve robustness, speed, and scalability. The work is validated through MATLAB-based SVM experiments on multiple UCI binary datasets.

## Objectives
- Explain SVM fundamentals: maximum-margin hyperplane, slack variables, and the primal/dual optimization view.
- Demonstrate kernel-based non-linear separation and compare common kernels.
- Survey improved SVM variants and the problems they address.
- Implement and benchmark SVM classification with cross-validation and parameter search.

## SVM Theory Covered
- Linear vs non-linear separability and the role of support vectors.
- Soft-margin SVM formulation with regularization parameter C and slack variables.
- Dual formulation via Lagrange multipliers.
- Kernel trick for non-linear decision boundaries.

## Kernels Discussed
- Polynomial kernel
- Radial Basis Function (RBF) kernel
- Sigmoid / neural network kernel

## SVM Variants Surveyed
- **Fuzzy SVM (FSVM):** assigns fuzzy membership weights to reduce sensitivity to noise and outliers.
- **Twin SVM (TWSVM):** learns two non-parallel hyperplanes by solving two smaller QP problems to improve speed.
- **Distributed SVM (DSVM):** trains across networked sub-regions with communication for global optimization.
- **Least Squares SVM (LS-SVM):** replaces quadratic programming with solving linear equations for efficiency.

## Implementation Summary
- Implemented in MATLAB with a kernelized SVM workflow.
- Training involves constructing the kernel/Hessian matrix and solving for Lagrange multipliers (QP-based approach).
- A kernel utility supports multiple kernel types (linear, polynomial, RBF, sigmoid and others).
- Model evaluation uses the sign decision function and accuracy computation.

## Model Selection & Validation
- Used 10-fold cross-validation to select optimal hyperparameters.
- Regularization (C) and kernel parameter (σ) were searched over a wide grid: {2^-5, …, 2^20}.
- Final accuracies were computed using repeated trials with selected hyperparameters.

## Datasets & Results (UCI Binary Classification)
Benchmarks were conducted on four real-world datasets:
- Diabetes: 95.22%
- WDBC: 95.92%
- Breast-cancer: 82.43%
- Australian Credit: 77.03%

## Key Takeaways
- SVM provides strong generalization for binary classification and handles non-linearity effectively via kernels.
- Variants like FSVM, TWSVM, DSVM, and LS-SVM address practical issues such as noise sensitivity, computational cost, and scalability.
- Kernel choice and data preparation (missing values, outliers) remain critical for performance and reliability.
