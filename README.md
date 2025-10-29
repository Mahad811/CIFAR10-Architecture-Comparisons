<h1 align="center">CIFAR-10 Neural Network Architecture Comparisons</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python" />
  <img src="https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Computer%20Vision-blue?style=for-the-badge" alt="CV" />
</p>

> An analytical deep learning study implementing and isolating the representational capacity of three distinct neural architectures from scratch on the CIFAR-10 dataset. This repository evaluates the spatial inductive biases of Convolutional Networks (CNNs) against primitive Fully-Connected Artificial Neural Networks (ANNs), demonstrating massive compression efficiency and precision gains.

## 🔥 Key Technical Implementations

* **Architectural Baselines from Scratch:** Designed complex vision networks completely without pre-trained transfer learning weights or framework templates (like ResNet or VGG), forcing custom optimization of gradient landscapes natively.
* **Primitive ANN Failure Analysis:** Built a 60M parameter Deep Feedforward fully-connected network with primitive residual skip connections. Evaluated structural spatial destruction to highlight why flattening massive images results in poor (~55%) accuracy despite extreme weight bloat.
* **Hybrid CNN + ANN Structure:** Engineered a modular, hybrid visual classifier (5.7M parameters) splitting continuous edge feature-extraction and final classification logic.
* **Custom Convolutional Network (The "Champion"):** Developed a highly efficient 1.2M parameter standard CNN utilizing rigorous batch normalization, Kaiming parameter initialization, Label Smoothing, and Mixup/Cutout augmentations, exceeding human baselines by reaching **~90% validation accuracy** at 50x smaller parametric scale than the ANN.

---

## 🏗️ Repository Architecture

```text
📦 CIFAR10-Architecture-Comparisons
 ┣ 📂 notebooks                                 
 ┃ ┣ 📜 01_Fully_Connected_ANN_Baseline.ipynb     # 60M Parameter Failure Benchmark
 ┃ ┣ 📜 02_Convolutional_Neural_Network.ipynb     # 1.2M Parameter "Champion" (90% Acc)
 ┃ ┗ 📜 03_Hybrid_CNN_ANN_Architecture.ipynb      # Modular 5.7M Parameter Combination
 ┣ 📂 docs                                    
 ┃ ┗ 📜 CIFAR10_Architecture_Analysis.pdf         # Scientific comparative analysis
 ┣ 📂 data                                        # Evaluation traces and saved checkpoints
 ┣ 📜 .gitignore
 ┗ 📜 README.md
```

## 🚀 Quick Start (Running Notebooks)

1. **Environment Setup:** Ensure active installations for CUDA and PyTorch.
   ```bash
   pip install torch torchvision matplotlib
   ```
2. **Launch Jupyter:**
   ```bash
   jupyter notebook notebooks/02_Convolutional_Neural_Network.ipynb
   ```
3. **Execution:** The custom CNN model will sequentially download CIFAR-10 subsets (if missing locally), construct data augmentation graphs, and initialize training over 100 scalable GPU iterations.

---
*Created by [Muhammad Mahad Khan](https://github.com/Mahad811)*
