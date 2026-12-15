# EEG Spectral Biomarker & Noise-Filtering Pipeline (MNE-Python)

Reproducible computational neuroscience pipeline demonstrating automated EEG signal acquisition, bandpass filtering (1–40 Hz), and Power Spectral Density (PSD) quantification using **MNE-Python**.

## Pipeline Overview
1. **Data Ingestion:** Automated retrieval of multi-channel EEG/MEG recordings (`mne.datasets.sample`).
2. **Signal Conditioning:** Channel selection (`eeg=True`, excluding bad channels) and zero-phase FIR bandpass filtering (`1.0–40.0 Hz`) to eliminate low-frequency movement drift and 50/60 Hz powerline interference.
3. **Spectral Feature Extraction:** Computation of Power Spectral Density (`0–50 Hz`) highlighting canonical occipital/parietal Alpha-band oscillations (~8–12 Hz).

## Output
![EEG Power Spectral Density](eeg_psd_plot.png)

## Quick Start
Open `eeg_spectral_biomarker_pipeline.ipynb` in [Google Colab](https://colab.research.google.com/) and run all cells to reproduce the analysis.
