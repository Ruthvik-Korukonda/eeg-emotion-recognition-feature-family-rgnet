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

P. Huy-Tung, E. Im, M. Oh, and G. Gim
