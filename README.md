# Deep Learning Playbook 🧠

**A systematic journey through deep learning fundamentals: 8 architectures implemented from scratch.**

This repository documents my structured approach to learning deep learning by implementing core architectures from first principles. Starting with linear regression and progressing to Transformers, each notebook builds on the previous one, creating a complete understanding of modern neural networks

---

## Contents

The repository includes cleaned and well-documented notebooks covering:

1. Linear Regression
2. Logistic Regression
3. Multi-Layer Perceptron (MLP)
4. Convolutional Neural Networks (CNNs)
5. Modern CNN Architectures  
   - ResNet  
   - DenseNet  
   - ResNext
   - Batch Normalization
6. Recurrent Neural Networks (RNNs)
7. Modern RNNs  
   - LSTM  
   - GRU
   - Sequence to Sequence 

8. Attention & Transformer
   **Attention is all you need**
    - Complete Transformer architecture from the landmark paper (vaswani et el.)
    - Multi-head self-attention from scratch
    - Trained on a english --> Hindi dataset to translate English to Hindi


All models are implemented manually to reinforce architectural understanding.

The final implementation (#8) is a working English→Hindi translator deployed on [Hugging Face Spaces](https://huggingface.co/spaces/Sudh1853/transformer-eng-hindi).

---

## Goals

- Build deep intuition for how neural network architectures work internally
- Practice implementing models without relying on high-level abstractions
- Understand training behavior, optimization, and common pitfalls
- Create a reusable reference for core deep learning concepts

---


## 🛠️ Technical Approach

**Implementation Philosophy:**
- Built using **PyTorch primitives** (nn.Module, autograd)
- No high-level APIs or pre-built architectures
- Focus on understanding mathematical foundations
- Clean, readable code with educational comments

## Notes

- These notebooks are intended for learning and experimentation
- They are not optimized for production or large scale training

---

## References

- *Dive into Deep Learning* — Aston Zhang et al.
