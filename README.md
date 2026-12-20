# Sleep stage classification on the HMC dataset

Final project for Deep Learning in Python (University of Amsterdam, 2026) by Anna, Deniz and Lorna.

We replicate the 9-layer 1D CNN of Satapathy & Loganathan (2023) on the HMC Sleep Staging Database (151 nights) and test it on patients it has never seen. We then give the CNN context from neighboring 30 second epochs with an LSTM, a BiLSTM and a Transformer, and compare all networks with a general vision-language model (Qwen3-VL 8B) that classifies images of the signals.

## Files

| File | Contents |
|---|---|
| `dlip-sleep-model.ipynb` | The main notebook and our submission. It runs from top to bottom on Kaggle. |
| `results/` | CSV files saved by the notebook, such as the patient split, the 5-patient protocol and Qwen's answers |
| `efficientnet-cnn-lstm-unfiltered-data.ipynb` | Exploratory notebook with a CNN-LSTM on unfiltered data and an EfficientNet on images. Both runs were stopped early and are not used in the results. |
| `isruc-data-converted.ipynb` | Converts ISRUC-Sleep subgroup III, the healthy subjects used in the paper |
| `isr-sg-iii-dlip-sleep-staging.ipynb` | The main notebook run on ISRUC-Sleep subgroup III, as an extra check |

## How to run

Open the [notebook on Kaggle](https://www.kaggle.com/code/annamschenk/dlip-sleep-model) and click Copy & Edit. The converted data comes attached as a Kaggle dataset ([hmc-npz-100hz-dataset](https://www.kaggle.com/datasets/atadenizkaplan/hmc-npz-100hz-dataset)). Set Accelerator to GPU T4 x2 and Internet to on, then click Run All. A full run takes about 7 hours. Set `QUICK_TEST = True` in the settings cell for a short test run.

## Data

Alvarez-Estevez, D., & Rijsman, R. (2022). Haaglanden Medisch Centrum sleep staging database (version 1.1). PhysioNet. https://doi.org/10.13026/t79q-fr32

## AI use

We used AI assistants to write and debug code. The notebook's "AI use and code sources" section explains how.
