# 🚀 Advanced Multi-Task BERT Optimization

An advanced Natural Language Processing (NLP) framework demonstrating the implementation and systematic optimization of a Multi-Task Learning (MTL) BERT model. This project tackles key MTL challenges—such as negative transfer, gradient interference, and computational overhead—using state-of-the-art deep learning techniques.

## 🧠 Methodology & Phased Implementation

The project is structured into four progressive optimization phases, highlighting a rigorous engineering approach:

1. **Baseline Architecture:** Initial setup using a standard BERT architecture for benchmarking.
2. **Siamese Architecture & Mean Pooling:** Transitioned to a Siamese network structure using Mean Pooling. This generates efficient, dense sentence embeddings and significantly reduces inference latency compared to standard Cross-Encoders.
3. **Parameter-Efficient Fine-Tuning (PEFT):** Integrated Low-Rank Adaptation (**LoRA**) to drastically reduce the number of trainable parameters and memory footprint while preserving model performance across multiple tasks.
4. **Gradient Surgery (PCGrad):** Addressed the "Conflict of Objectives" in multi-task environments by implementing Projecting Conflicting Gradients (**PCGrad**) alongside dynamic loss weighting to effectively mitigate negative transfer.

## 📂 Repository Structure
- `nlp.ipynb` / `nlp - bert.ipynb`: Baseline model definitions and initial EDA.
- `nlp - multi task bert.ipynb`: Core Multi-Task Learning architecture and training loops.
- `nlp - siamese.ipynb`: Implementation of the Siamese network and embedding strategies.
- `nlp - pcgrad and lora.ipynb`: Advanced training workflows incorporating LoRA and PCGrad logic.

## 💻 Installation & Usage

1. Clone this repository:
   ```bash
   git clone [https://github.com/Momath2881/Multi-Task-BERT-Optimization.git](https://github.com/Momath2881/Multi-Task-BERT-Optimization.git)