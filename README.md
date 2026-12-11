# Linear Algebra for Machine Learning

**A complete course in one book** — from scalars and vectors to eigenvalues, SVD, norms, and projections, with worked examples, runnable NumPy code, capstone projects, and interview prep.

[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-nd/4.0/)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/numpy-required-17207A.svg)](https://numpy.org/)

**Download the book:** [LinearAlgebra_for_ML_with_copyright.pdf](./LinearAlgebra_for_ML_with_copyright.pdf)

## About

Most objects in machine learning are vectors, matrices, or tensors, and most operations are matrix products, decompositions, or projections. This book builds the linear algebra you need to understand them — with the arithmetic kept simple and the focus on what each object *represents* and where it reappears in ML.

By the end you will be able to:

- Read and write shapes like `(n, d)` and `(B, T, D)` without hesitation
- Use linear combinations, span, independence, and basis fluently
- Compute and interpret determinants, eigenvalues, eigenvectors, and the SVD
- Explain norms, regularization, orthogonality, and projections — and see them in ridge/lasso, PCA, least squares, and attention

### Highlights

- **Worked examples** with full arithmetic, followed by short NumPy code that reproduces the result (fixed seeds, so output matches the book)
- **ML connections** in every chapter: PCA, recommender systems, ridge/lasso, least squares, cosine similarity, LoRA, PageRank, and more
- **Three capstone projects**: linear regression with collinear features, PCA before classification, and a low-rank recommender
- **Appendices**: interview questions, a cheat sheet, a glossary, and worked solutions to all exercises

## Table of Contents

| # | Chapter | Topics |
|---|---------|--------|
| 1 | Scalars, Vectors, Matrices, Tensors | The four containers; shapes; span, independence, basis; NumPy basics |
| 2 | Matrix Operations | Multiplication, transpose, special matrices, inverse, rank |
| 3 | Dot Product and Cross Product | Dot product, cosine similarity, geometric meaning, cross product |
| 4 | Determinants and Their Geometric Meaning | Volume scaling, computation, properties, ML uses |
| 5 | Eigenvalues and Eigenvectors | Characteristic polynomial, diagonalization, spectral theorem, PCA |
| 6 | Singular Value Decomposition | SVD, Eckart–Young, pseudo-inverse, condition number |
| 7 | Norms: L1, L2 and Regularization | Vector/matrix norms, losses, ridge & lasso, weight decay |
| 8 | Orthogonality and Projections | Projections, least squares, Gram–Schmidt & QR, four subspaces |
| 9 | Capstone Projects | Regression, PCA pipeline, low-rank recommender |

**Appendices:** A — Interview Questions · B — Cheat Sheet · C — Glossary · D — Solutions to Exercises

## Who This Book Is For

Students and practitioners who want to understand the linear algebra behind machine learning. It assumes high-school algebra and enough Python to run a short script. **No previous course in linear algebra is required.**

If you have studied the subject before, the early chapters will be a review; the chapters that matter most in practice are **5** (eigenvalues), **6** (SVD), **7** (norms and regularization), and **8** (orthogonality and projections).

### Suggested reading paths

- **Regression focus:** Chapters 2 → 7 → 8
- **Dimensionality reduction:** Chapters 5 → 6
- **Full course:** Chapters 1 → 9, ~8 weeks at 5–9 hours per week

## Getting Started

```bash
pip install numpy matplotlib
```

The examples assume `import numpy as np` and use a fixed seed, so the printed output matches the book.

## How to Read This Book

1. Read each section once for the general idea.
2. Work through the example on paper without looking at the solution.
3. Run the code afterward and change the inputs.
4. Attempt the exercises before reading the solutions in Appendix D.

## Citation

If this book helps your work, please cite it:

```bibtex
@book{salahin2026linearalgebra,
  title     = {Linear Algebra for Machine Learning},
  author    = {Salahin, Md. Najmos and Sojib, Md. Abdur Rahman},
  publisher = {AR Publications},
  year      = {2026},
  edition   = {December 2026}
}
```

## Copyright

Copyright © 2026 Md. Najmos Salahin and Md. Abdur Rahman Sojib.
Statistics and Data Science, Islamic University, Bangladesh.

All rights reserved. This work is licensed under
[CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/):
you may **share** (copy and redistribute) the material in any medium or format
for **non-commercial** purposes, provided you give appropriate credit, provide a
link to the license, and indicate if changes were made. You may **not** distribute
adapted material. Classroom and personal-study reproduction of portions is
permitted with acknowledgment of the source.

The NumPy code examples in this book may be freely used with attribution.

## Authors

**Md. Najmos Salahin** · **Md. Abdur Rahman Sojib**
Statistics and Data Science, Islamic University, Bangladesh
Published by AR Publications, December 2026 edition.
