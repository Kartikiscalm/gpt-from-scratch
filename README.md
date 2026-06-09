# GPT from Scratch

A hands-on implementation and exploration of Generative Pre-trained Transformers (GPT), inspired by Andrej Karpathy's "Let's build GPT: from scratch, in code, spelled out."

## Overview

This repository contains a step-by-step walkthrough of building a character-level language model. It covers data processing, tokenization, and the architectural components of a Transformer-based LLM.

## Key Features

- **Data Loading:** Utilizing the Tiny Shakespeare dataset for training.
- **Tokenization:** Implementation of character-level mapping (`stoi` and `itos`).
- **Interactive Learning:** Documented Jupyter Notebook with detailed explanations of the code logic.
- **Educational Focus:** Clear breakdowns of complex concepts for better intuition.

## Getting Started

### Prerequisites

- Python 3.x
- Jupyter Notebook / Lab
- PyTorch

### File Structure

- `understand_the_code_KJ.ipynb`: The core notebook containing the implementation and training logic.

## Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/kartikjayant/gpt_from_scratch.git
   ```
2. Navigate to the directory:
   ```bash
   cd gpt_from_scratch
   ```
3. Open the notebook:
   ```bash
   jupyter notebook understand_the_code_KJ.ipynb
   ```

## References

- [Andrej Karpathy's YouTube Tutorial](https://www.youtube.com/watch?v=kCc8FmEb1nY)
- [Neural Machine Translation by Jointly Learning to Align and Translate (Attention is All You Need)](https://arxiv.org/abs/1706.03762)
