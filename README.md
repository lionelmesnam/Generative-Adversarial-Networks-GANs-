# Handwritten Digit Generation: GAN vs. CGAN

This repository contains the implementation and comparative analysis of **Generative Adversarial Networks (GAN)** and **Conditional GAN (CGAN)** using the MNIST dataset. This project was developed as part of the Computer Vision coursework at **Ton Duc Thang University (TDTU)**.

---

## 📌 Project Overview
The project explores the fundamental concepts of generative modeling by comparing two architectures:
1.  **Vanilla GAN:** Generates random handwritten digits from noise.
2.  **Conditional GAN (CGAN):** Generates specific handwritten digits by conditioning the model on class labels (0-9).

## 📂 Repository Structure
* `gan-mnist.ipynb`: Implementation of the standard Unconditional GAN.
* `cgan-mnist.ipynb`: Implementation of the Conditional GAN with label embedding.
* `GAN.pdf`: Technical presentation and theoretical background of the project.

## 🛠️ Technical Specifications
* **Framework:** PyTorch
* **Dataset:** MNIST (Handwritten digits 0-9)
* **Architectures:**
    * **Generator:** Fully connected layers with BatchNorm and LeakyReLU/ReLU activations.
    * **Discriminator:** Deep neural network designed to classify real vs. fake samples.
* **Key Techniques:** Label Embedding (for CGAN), Binary Cross-Entropy Loss, Adam Optimizer.

## 📊 Comparison Summary

| Aspect | Vanilla GAN (Unconditional) | Conditional GAN (CGAN) |
| :--- | :--- | :--- |
| **Input** | Noise vector $z$ only | Noise $z$ + Class Label $y$ |
| **Output Control** | Random digits | Specific requested digits |
| **Learning Goal** | Overall distribution $p(x)$ | Class-conditional $p(x|y)$ |
| **Complexity** | Simple | Higher (requires label handling) |

## 🚀 Getting Started

### Prerequisites
Install the required dependencies:
```bash
pip install torch torchvision matplotlib numpy pandas tqdm
