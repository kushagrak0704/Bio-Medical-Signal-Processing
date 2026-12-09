# Stroke Prediction Index (SPI)

An interpretable machine learning framework that predicts ischemic stroke lesion volume and classifies lesion-burden severity from multimodal MRI (DWI, ADC, FLAIR), using the ISLES-2022 dataset.

> Paper: *Interpretable multimodal MRI framework for stroke lesion volume and severity prediction: Stroke Prediction Index (SPI)*, Department of Electronics and Communication Engineering, Netaji Subhas University of Technology.

## Overview

Lesion-level features are extracted from DWI, ADC and FLAIR scans using the lesion mask. Five compact features are balanced and fed to:

- **Ridge Regression** to predict log(1 + lesion volume). Its output is the **Stroke Prediction Index (SPI)**.
- **Gradient Boosting Classifier** to classify patients into Mild, Moderate and Severe lesion-burden groups (30th and 70th percentile cut-offs of log volume).

The Mild/Moderate/Severe groups are imaging-derived lesion-burden categories. They do not replace clinical stroke-severity scales.

## Features used

| Feature | Description |
|---|---|
| `spread_norm` | Lesion bounding-box volume divided by its dataset mean |
| `intensity_ratio` | DWI mean divided by the FLAIR/ADC ratio |
| `dwi_mean` | Mean DWI intensity inside the lesion |
| `heterogeneity` | ADC standard deviation divided by DWI mean |
| `flair_adc_ratio` | Mean FLAIR divided by mean ADC inside the lesion |

Features are weighted by inverse standard deviation, then standardized, so each contributes in a balanced way.

## Results (80:20 split, `random_state=42`, 30 test patients)

| Task | Metric | Value |
|---|---|---|
| Regression (SPI) | R² | 0.3875 |
| Regression (SPI) | RMSE | 1.6090 |
| Classification | Accuracy | 66.67% |
| Classification | Weighted precision | 72.06% |

Feature importance (absolute Ridge coefficients): `spread_norm` 1.131, `intensity_ratio` 0.499, `dwi_mean` 0.396, `heterogeneity` 0.345, `flair_adc_ratio` 0.111.

## Repository structure

```
Stroke_Prediction_Index-main/
├── csvcreate.py              # Extracts features from the ISLES-2022 scans into a CSV
├── mlmodelfinal.py           # Final model: SPI (Ridge) + severity classifier + plots
├── stroke_dataset_final.csv  # Extracted features (149 patients)
├── README.md
└── old_experiments/          # Earlier drafts, not used in the paper
```

## How to run

1. Install the requirements:

   ```
   pip install numpy pandas scikit-learn matplotlib
   ```

2. Run the final model (uses the included CSV):

   ```
   python mlmodelfinal.py
   ```

   This prints the metrics and feature importances, and shows the plots.

### Optional: rebuild the CSV from the raw scans

This needs the ISLES-2022 data and extra packages:

```
pip install nibabel scipy
```

Edit the `base` path at the top of `csvcreate.py` to point to your local ISLES-2022 folder, then run:

```
python csvcreate.py
```

## Dataset

[ISLES-2022](https://isles22.grand-challenge.org/): ischemic stroke lesion segmentation challenge data with DWI, ADC and FLAIR scans plus expert lesion masks. The raw scans are not included in this repository.

## Limitations

- Small sample (149 patients); results may not generalize.
- Only imaging features are used. Time-to-treatment, aetiology and collateral circulation are not included.
- `volume` is a lesion voxel count, not a physical volume (voxel spacing is not applied).

## Future work

- Larger datasets and external validation.
- Clinical features alongside imaging features.
- Deep learning-based feature extraction.