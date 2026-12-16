# NeuroAI EEG Signal Processing & ERP Topographic Mapping (MNE-Python)

Reproducible computational neuroscience pipelines demonstrating automated EEG preprocessing, spectral biomarker quantification, and stimulus-locked Event-Related Potential (ERP) scalp mapping using **MNE-Python**.

## Repository Contents
1. **`eeg_spectral_biomarker_pipeline.ipynb`** — Multi-channel EEG ingestion (`mne.datasets.sample`), bad-channel exclusion, zero-phase FIR bandpass filtering (`1.0–40.0 Hz`), and Power Spectral Density (PSD) analysis isolating canonical Alpha-band oscillations (`~8–12 Hz`).
2. **`eeg_stimulus_erp_topomap.ipynb`** — Event-triggered epoching (`-0.2 s` to `+0.5 s`), baseline correction, trial averaging for left-ear auditory stimuli, and 2D spatial scalp topographic mapping (`50–250 ms`) capturing the canonical N100–P200 cortical response.

## Visual Outputs

### 1. Power Spectral Density (1–40 Hz Filtered)
![EEG Power Spectral Density](eeg_psd_plot.png)

### 2. Auditory Evoked Potential Scalp Topomaps (50–250 ms)
![EEG Scalp Topomap](eeg_scalp_topomap.png)

## Quick Start
Open either `.ipynb` notebook in [Google Colab](https://colab.research.google.com/) and run all cells to reproduce the figures from scratch.
