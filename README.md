# 🧩 MLMC with Graph Metamodel

> **Status:** This repository is **no longer actively maintained**.
> It is preserved for **reference purposes only**, demonstrating the use of **graph neural network (GNN)** surrogates (metamodels) and their incorporation within the **Multilevel Monte Carlo (MLMC)** framework.

---

## 📘 Overview

This project explores how **graph-based neural surrogates** can be integrated into MLMC simulations to accelerate uncertainty quantification workflows.  
The implementation is built using **TensorFlow** and **Spektral** libraries.

---

## ⚙️ Core Components

### 🎯 Surrogate Training Entry Point

The main entry point for training graph-based surrogates is:

```bash
test/metamodels/metamodel_test.py
```

### 🧠 Neural Network Training

The actual neural network training is managed by:

```bash
metamodel/analyze_nn.py:run_GNN()
```

It utilizes the **ChebConv** graph convolutional layer implemented in:
```bash
metamodel/own_cheb_conv.py
```

### 📊 Analysis of Trained Models

After training, model performance and statistics can be analyzed using:

```bash
metamodel/analyze_nn.py:analyze_statistics()
```

