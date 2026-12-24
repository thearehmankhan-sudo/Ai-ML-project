# PROTECT-90 Fault Analysis Using Deep Learning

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

**Dataset files:**

- `hv_double_line_90kv_labels.csv`
- Preprocessed waveform data (`.pkl` files)
- Processed input arrays and metadata generated during preprocessing

Note: The original waveform dataset is not necessarily included in this repository. Refer to the dataset source and its access instructions before running the experiments.

## 4. Repository Structure

```text
PROTECT-90-Fault-Analysis/
│
├── README.md
├── requirements.txt
├── AiMl Project.py
├── AiMl Project.ipynb
├── data/
│   └── dataset files
├── results/
│   ├── raw/
│   └── processed/
├── figures/
├── tables/
└── src/
```

The actual repository structure may be updated as the code and experiment outputs are organised.

## 5. Requirements

The project uses Python and deep learning libraries.

Install the required dependencies using:

```bash
pip install -r requirements.txt
```

The original notebook was developed in Google Colab. Some commands and file paths may need modification to run it locally.

## 6. Running the Project

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Then open `AiMl Project.ipynb` and execute the notebook cells in sequence.

Before execution, configure the dataset path and ensure that all required dependencies are installed.

## 7. Results and Reproducibility

The repository should contain the raw experimental result files and the scripts used to generate the tables and figures presented in the report.

The following commands are intended to be added after the analysis code is organised into reproducible scripts:

```bash
python scripts/generate_tables.py
python scripts/generate_figures.py
```

Each table and figure should have a corresponding script or documented command.

| Output | Reproduction command |
|---|---|
| Comparison tables | To be specified |
| Multi-task results | To be specified |
| Model performance figures | To be specified |
| Localization figures | To be specified |

**Important:** Replace the placeholder commands above with the actual commands and scripts before the final submission.

## 8. Experimental Evaluation

The models are evaluated using classification and localization performance metrics, along with computational training time.

The experimental analysis includes:

- Five-fold cross-validation.
- Multiple random seeds for selected experiments.
- Comparison of individual and multi-task architectures.
- Analysis of performance trade-offs associated with loss weighting.

## 9. Limitations

The experiments use a selected subset of the available PROTECT-90 episodes. Results should therefore be interpreted within the scope of the evaluated subset and experimental configuration.

## 10. Author

**Abdul Rehman Khan**  
CS877 – AI/ML Project  
Electrical Engineering

## 11. Citation

If you use this repository or its experimental methodology, please cite the associated project report or manuscript once its publication details are available.
