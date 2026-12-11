# Kim-style CNN for Sentence Classification (SST-2)

A PyTorch **educational implementation** of the CNN approach described by Yoon Kim in *Convolutional Neural Networks for Sentence Classification* (EMNLP 2014). The notebook studies sentiment classification on SST-2 using a one-dimensional convolutional network with several embedding modes.

This is **not a claim to reproduce the exact paper's reported scores**. Training details, data preprocessing, and evaluation conventions may differ from the original experiments. The current project has not been end-to-end re-run for this publication review.

## What is included

- Data download and train-only vocabulary creation
- Random, static, non-static, and multichannel embedding configurations
- Convolutional filter widths and max-over-time pooling
- Training/validation split and best-validation checkpoint selection *in memory*
- Final test evaluation, learning curves and simple inference examples

## Getting started

1. Create a Python 3.10+ environment.
2. Install dependencies: `python -m pip install -r requirements.txt`.
3. Open `Kim_Sentence_CNN_SST2.ipynb` in Jupyter or Google Colab and run cells from top to bottom.
4. The default `MODEL_TYPE = "rand"` does not require pretrained word vectors. For the other modes, supply the Google News word2vec binary separately and set `VECTOR_FILE` to its local path. The pretrained file is not included.
5. An internet connection is required the first time SST-2 data is downloaded.

## Reproducibility and caveats

The notebook specifies a seed and records train/validation history in memory, but external data availability, library versions and accelerator kernels can affect results. The notebook output cells are cleared. Please report empirical metrics only after executing it in a controlled environment.

The code is provided for learning and review; no publication, peer-reviewed results, or original architecture contribution is asserted.

## Reference

Yoon Kim (2014). [Convolutional Neural Networks for Sentence Classification](https://arxiv.org/abs/1408.5882), EMNLP.
