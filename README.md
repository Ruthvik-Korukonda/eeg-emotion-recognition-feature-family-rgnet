# Efficient Deep Learning Framework for EEG Emotion Recognition with Low Computational Overhead

A lightweight deep learning framework for fine-grained EEG emotion recognition using the **EEGEmotions-27 dataset** and a Feature-Family Reliability-Gated Network.

## Overview

This project presents a structured deep learning approach for classifying 27 fine-grained emotional categories using electroencephalography (EEG)-derived features.

The proposed **Feature-Family Reliability-Gated Network (FFRGN)** learns representations from different EEG feature families and adaptively combines them using a reliability-gating mechanism.

The framework is designed to capture complementary information across EEG channels and feature groups while maintaining a compact model architecture.

## Key Features

- 27-class EEG emotion classification.
- Feature-family-based EEG representation.
- Reliability-aware feature fusion.
- Channel-level information processing.
- Multi-scale feature processing.
- Prototype-guided learning.
- Participant-independent data splitting.
- Compact architecture with 62,874 trainable parameters.

## Dataset

The project uses the EEGEmotions-27 dataset.

| Dataset characteristic | Value |
|---|---:|
| Total samples | 11,235 |
| Participants | 88 |
| Emotion categories | 27 |
| EEG channels | 14 |
| Features per channel | 33 |
| Total EEG input features | 462 |
| Classification target | Emo_Label_Cowen(27) |
| Group identifier | ParticipantID |

**Dataset reference:**

P. Huy-Tung, E. Im, M. Oh, and G. Gim, "EEGEmotions-27: A Large-Scale EEG Dataset Annotated With 27 Fine-Grained Emotion Labels," IEEE Access, vol. 13, pp. 176915–176932, 2025.

DOI: https://doi.org/10.1109/ACCESS.2025.3620677

The dataset CSV is not included in this repository. Obtain the dataset from its original publication or the dataset provider, subject to its access and usage conditions.

## Proposed Methodology

### 1. Data Preprocessing
- Separation of EEG features and metadata.
- Label encoding for 27 emotion classes.
- RobustScaler-based feature normalization.
- Training-only scaler fitting to prevent data leakage.
- Reshaping of EEG features into a 14 × 33 representation.

### 2. Participant-Based Data Splitting

GroupShuffleSplit is used with ParticipantID to separate training, validation, and test participants.

This approach prevents the same participant from appearing across multiple partitions.

### 3. Feature-Family Organization

The 33 extracted features per channel are organized into five families:

| Feature family | Features per channel |
|---|---:|
| Statistical | 6 |
| Autoregressive | 4 |
| Entropy | 8 |
| Complexity-related | 9 |
| Frequency-band | 6 |
| **Total** | **33** |

### 4. Proposed Network

The Feature-Family Reliability-Gated Network incorporates:

- Feature-family encoders
- Multi-scale feature processing
- Channel-level information processing
- Prototype-guided learning
- Feature-family reliability gating
- 27-class classification layer

The reliability gate learns the relative contribution of different feature families during feature fusion.

## Experimental Results

The proposed model achieved the following results on the recorded held-out test partition:

| Evaluation metric | Result |
|---|---:|
| Validation accuracy | 72.63% |
| Test accuracy | 76.03% |
| Test balanced accuracy | 75.66% |
| Test macro-F1 | 74.65% |
| Test weighted-F1 | 75.00% |
| Trainable parameters | 62,874 |

**Important evaluation note:** The reported final test metrics correspond to one participant-grouped held-out evaluation using random seed 42. Results from earlier experiments varied across participant splits. Therefore, further repeated-split evaluation is required to establish performance stability.

### Baseline Experiment

A preliminary CatBoost experiment achieved 42.21% test accuracy. Its preprocessing and evaluation configuration differed from the proposed model, so this result should not be interpreted as a controlled, directly comparable benchmark.

A TabPFN experiment was also explored but did not complete evaluation.

## Technology Stack

- Python
- PyTorch
- NumPy
- Pandas
- Scikit-learn
- CatBoost
- Jupyter Notebook
- CUDA

## Repository Structure

```text
eeg-emotion-recognition-feature-family-rgnet/
│
├── README.md
├── eeg_emotion_recognition.ipynb
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/Ruthvik-Korukonda/eeg-emotion-recognition-feature-family-rgnet.git

cd eeg-emotion-recognition-feature-family-rgnet
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Obtain the dataset

Download or obtain access to the EEGEmotions-27 extracted-feature CSV and place it in your preferred working directory.

### 4. Configure the dataset path

Update the CSV path in the notebook to point to your local dataset location.

The original notebook uses a Google Colab/Google Drive path, which must be adjusted when running in another environment.

### 5. Run the notebook

Open `eeg_emotion_recognition.ipynb` using Jupyter Notebook, JupyterLab, or Google Colab and execute the cells in sequence.

A CUDA-enabled GPU is recommended for accelerated training. CPU execution may also be possible but could take longer.

## Reproducibility and Limitations

- The dataset is not redistributed through this repository.
- The model checkpoint files are not included.
- The notebook contains the training and evaluation implementation.
- The final reported test performance is based on a single held-out participant-grouped split.
- Repeated participant-grouped evaluation and controlled baseline comparisons remain important future work.
- The original dataset and experiment configuration should be retained when reproducing the reported results.

## Future Work

- Evaluation across multiple participant-grouped splits.
- Fair comparison with conventional machine learning baselines.
- Inference latency and computational efficiency analysis.
- Class-wise error and confusion matrix analysis.
- Model interpretability through feature-family reliability weights.
- Robustness testing and improved cross-participant generalization.
- Exploration of raw EEG and multimodal emotion recognition.

## Research Information

**Project Title:** Efficient Deep Learning Framework for EEG Emotion Recognition with Low Computational Overhead

**Proposed Architecture:** Feature-Family Reliability-Gated Network

**Institution:** VIT-AP University, School of Computer Science and Engineering

**Project Guide:** Dr. Renita Raymond

**Project Team:**
- Balaji Asawa
- Boddu Sai Ram
- Viswanadhapalli Kamalakar
- Korukonda Ruthvik

**Academic Year:** 2026

## Author

**Korukonda Ruthvik**

- GitHub: https://github.com/Ruthvik-Korukonda
- LinkedIn: https://linkedin.com/in/ruthvik-korukonda-3223452b5

---

This repository contains the implementation associated with the capstone project. Please refer to the original dataset publication for dataset details and access conditions.
