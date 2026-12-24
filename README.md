# PROTECT-90 Fault Analysis Using Deep Learning

 Author

**Abdul Rehman Khan** 
**581798**
CS877 – AI/ML Project  
SEECS, NUST

## 1. Project Overview

This project investigates deep learning-based approaches for fault analysis in electrical power systems using the public PROTECT-90 waveform benchmark.

The study evaluates nine deep learning architectures and a loss-weighted Multi-Task GRU model for four power system protection tasks:

- **Fault Detection (FD):** Determines whether a fault has occurred.
- **Fault Classification (FC):** Identifies the fault category.
- **Fault Line Identification (FLI):** Identifies the affected transmission line.
- **Fault Localization (FL):** Estimates the fault location.

The objective is to compare model performance, computational cost, and the effectiveness of multi-task learning.

## 2. Research Methodology

The project follows these main steps:

1. Load the PROTECT-90 waveform dataset.
2. Preprocess waveform signals.
3. Extract the required time windows.
4. Prepare input features and task-specific labels.
5. Train and evaluate nine deep learning architectures.
6. Develop a loss-weighted Multi-Task GRU model.
7. Compare classification, localization, and computational performance.
8. Generate result tables and figures.

### Models Evaluated

The study considers the following architectures:

1. GRU
2. LSTM
3. CNN
4. CNN-LSTM
5. RNN
6. Dilated CNN
7. TCN
8. InceptionTime
9. TFT-style model
10. Loss-weighted Multi-Task GRU

## 3. Dataset

The project uses the PROTECT-90 waveform benchmark.

The experimental subset contains 2,009 episodes selected from 9,022 available episodes.

The input signals are organised into eight relays and six channels, with a 50 ms analysis window.


## 4. Figures and Tables

Commands for all the tables and figures of report are given in the Tables and Figures files respectively.


## 5. Repository Structure

```text
AI-ML Project/
│
├── README.md
├── AiMl Project.py
├── AiMl Project.ipynb
├── results/
│   ├── raw/
│   └── processed/
├── figures
├── Tables
```

