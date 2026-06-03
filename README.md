# Anode Heel Effect Model

## Overview

This Python module implements a machine learning-based model for predicting the **anode heel effect** in X-ray tubes. The anode heel effect describes the spatial variation in X-ray intensity across the beam profile, which is critical for accurate medical imaging simulations.

## What is the Anode Heel Effect?

In X-ray tubes, the anode target is positioned at an oblique angle. This causes:
- **Higher intensity** on the cathode side of the beam
- **Lower intensity** on the anode side of the beam
- This variation affects dose distributions in medical imaging

The model captures this behavior using a pre-trained **Gradient Boosting Regressor** that predicts intensity weights based on the X-ray tube operating voltage (kVp). The repository also includes a notebook for adapting a Siemens/Platimed-trained model to Philips/Cavale measurements using PTW semiconductor detector readings.

## Features

- ✅ Pre-trained ML model (Gradient Boosting Regressor)
- ✅ Energy-dependent intensity prediction (50-120 kVp range)
- ✅ High-resolution angular interpolation (0.1° steps)
- ✅ Siemens-to-Philips fine-tuning notebook using measured Excel datasets
- ✅ PTW semiconductor detector measurement files for Siemens and Philips machines
- ✅ Integration-ready for GGEMS and OpenGATE 10 simulations
- ✅ Minimal dependencies

## Installation

### Requirements
- Python 3.7+
- numpy
- pandas
- scipy
- scikit-learn
- joblib
- matplotlib, seaborn, openpyxl, notebook/jupyter for the fine-tuning notebook

### Setup

```bash
git clone https://github.com/husseinharb124-code/anode_heel_effect_model.git
cd anode_heel_effect_model
pip install -r requirements.txt
```

## Fine-Tuning Notebook

`Model_GradientBoostingRegressor_Fine_Tuning_github.ipynb` documents the model adaptation workflow:

1. Load Siemens/Platimed and Philips/Cavale anode heel effect measurements from Excel files.
2. Prepare shared features: `Distance`, `Energy`, `Theta`, and `ThetaDegrees`.
3. Train the Siemens base Gradient Boosting Regressor.
4. Fine-tune the Siemens model on Philips residuals.
5. Compare the adapted transfer model with a Philips-only model.
6. Evaluate energy-wise accuracy and sampling strategies for Philips fine-tuning.

The measurement files are stored in `data/`:

- `all_energies_weights_siemens.xlsx`: Siemens/Platimed measurement-derived weights.
- `all_energies_weights_philips.xlsx`: Philips/Cavale measurement-derived weights from PTW semiconductor detector readings.

Run the notebook with:

```bash
jupyter notebook Model_GradientBoostingRegressor_Fine_Tuning_github.ipynb
```

The notebook uses relative paths by default and writes optional artifacts to `outputs/` when `SAVE_ARTIFACTS = True`.

## Usage

### Basic Example

```python
from anode_heel_effect_model import get_phi_distribution

# Get intensity distribution for 100 kVp X-ray tube
kvp = 100
phi_weights, phi_angles = get_phi_distribution(kvp)

print(f"Number of angles: {len(phi_angles)}")
print(f"Weight shape: {phi_weights.shape}")
print(f"Angle range: {np.degrees(phi_angles[0]):.1f}° to {np.degrees(phi_angles[-1]):.1f}°")
```

### Output

- **phi_weights** (array, shape (190,)): Relative X-ray intensity at each angle
  - Values normalized to represent intensity distribution
  - Higher values = higher intensity at that angle
  
- **phi_angles** (array, shape (190,)): Angular positions in radians
  - Approximately -90° to +90° (adjusted for simulation coordinates)
  - 0.1° angular resolution

### Integration with GGEMS

```python
from anode_heel_effect_model import get_phi_distribution

# Inside your GGEMS simulation setup
tube_kvp = 100
phi_weights, phi_angles = get_phi_distribution(tube_kvp)

# Use these for beam definition in GGEMS
# (implementation depends on GGEMS version)
```

## Model Details

### Architecture
- **Algorithm**: Gradient Boosting Regressor (scikit-learn)
- **Training Data**: Medical imaging simulations with various tube energies
- **Input Features**:
  - Distance (cm from beam axis)
  - Dose Rate
  - Energy (kVp)
  - Theta (angle in radians)
  - ThetaDegrees (angle in degrees)

### Predictions
- **Output**: Relative X-ray intensity weights at 19 discrete angles
- **Resolution**: Interpolated to 190 fine-resolution angles (0.1° steps)
- **Range**: Typically valid for 40-150 kVp (medical imaging range)

### Model Files

The module uses two pre-trained scikit-learn models stored in `data/`:

1. **scaler.pkl**: StandardScaler for normalizing input features
2. **gbr_model.pkl**: Trained Gradient Boosting Regressor

These are loaded automatically from the module directory.

## File Structure

```
anode_heel_effect_model/
├── anode_heel_effect_model.py    # Main module
├── Model_GradientBoostingRegressor_Fine_Tuning_github.ipynb
│                                  # Siemens-to-Philips fine-tuning workflow
├── data/
│   ├── scaler.pkl               # Pre-trained feature scaler
│   ├── gbr_model.pkl            # Pre-trained ML model
│   ├── all_energies_weights_siemens.xlsx
│   │                             # Siemens/Platimed measured weights
│   └── all_energies_weights_philips.xlsx
│                                 # Philips/Cavale measured weights
├── requirements.txt              # Python dependencies
└── README.md                     # This file
```

## Parameters & Constants

### Hardcoded Values
These are based on the training dataset and should be consistent with your simulation geometry:

```python
SOURCE_DISTANCE_CM = 70  # Distance from source to angle calculation baseline
MEAN_DOSERATE = 0.004181104805128205  # Dataset mean (for feature scaling)
```

If your simulation uses different geometry, retrain the model or update these constants consistently.

## Troubleshooting

### FileNotFoundError
```
FileNotFoundError: [Errno 2] No such file or directory: '.../data/gbr_model.pkl'
```
**Solution**: Ensure model files are in `anode_heel_effect_model/data/` directory.

### Model Prediction Fails
```
RuntimeError: Model prediction failed
```
**Solution**: Check input kVp is in valid range (typically 40-150 kVp).

## Performance Notes

- **Speed**: <1ms per prediction (very fast)
- **Memory**: Minimal (model fits in ~1-10 MB)
- **Accuracy**: Depends on training data quality (±5-10% typical)

## Measurement Data

The Excel files contain machine-specific anode heel effect readings derived from PTW semiconductor detector measurements. They are used for training, fine-tuning, and comparing Siemens/Platimed and Philips/Cavale beam intensity profiles.

## References

- Anode Heel Effect in X-ray Tubes: Evans, P. M. (1991). "Anatomy of the heel effect."
- GGEMS Documentation: [https://github.com/GGEMS/GGEMS](https://github.com/GGEMS/GGEMS)
- https://iopscience.iop.org/article/10.1088/1361-6560/ae2cdf/meta
## License

No license file is included yet. Add one before publishing this repository as open-source software.

## Author & Contact

For questions, bug reports, or model retraining requests, use the GitHub Issues page.

## Citation

If you use this model in your research, please cite:

```bibtex
@article{harb2026machine,
  title={Machine learning-based modeling of the anode heel effect in x-ray Beam Monte Carlo simulations},
  author={Harb, Hussein and Benoit, Didier and Rannou, Axel and Pham, Chi-Hieu and Tissot, Valentin and Nasr, Bahaa and Bert, Julien},
  journal={Physics in Medicine \& Biology},
  volume={71},
  number={1},
  pages={015007},
  year={2026},
  publisher={IOP Publishing}
}
```
