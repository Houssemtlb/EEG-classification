# Copilot Instructions for EDC2 Project

## Project Overview

This is a neuroimaging/EEG analysis project focused on cognitive impairment classification. The project analyzes brain wave patterns across different frequency bands to distinguish between:

- **AD**: Alzheimer's Disease
- **MCI**: Mild Cognitive Impairment
- **SCI**: Subjective Cognitive Impairment (control group)

## Data Organization

### Directory Structure

```
data/
├── ALPHA/      # Alpha waves (8-13 Hz)
├── BETA/       # Beta waves (13-30 Hz)
├── DELTA/      # Delta waves (0.5-4 Hz)
└── THETA/      # Theta waves (4-8 Hz)
    ├── AD/     # Alzheimer's Disease subjects
    ├── MCI/    # Mild Cognitive Impairment subjects
    └── SCI/    # Subjective Cognitive Impairment (control)
```

### Data Files

- All data files are MATLAB format (`.mat`)
- Files are numbered sequentially (1.mat, 2.mat, etc.) representing individual subjects
- **Sample counts**:
  - AD: 28 subjects
  - MCI: 40 subjects
  - SCI: 22 subjects
- Each frequency band (ALPHA/BETA/DELTA/THETA) contains the same subject structure

## Development Patterns

### Working with MATLAB Data

- Use `scipy.io.loadmat()` to read `.mat` files
- Common imports: `numpy`, `scipy`, `pandas`, `matplotlib`, `scikit-learn`
- Data processing typically involves:
  1. Loading connectivity matrices from .mat files
  2. Feature extraction from brain wave patterns
  3. Classification using ML models (SVM, Random Forest, Neural Networks)

### Notebook Workflow

- Primary development in Jupyter notebooks (`first_try.ipynb`)
- Iterative analysis: load data → preprocess → extract features → train models → evaluate

### Class Balance Considerations

- **Important**: Dataset is imbalanced (MCI=40, AD=28, SCI=22)
- Use stratified splitting for train/test sets
- Consider class weighting in models or resampling techniques

## Common Tasks

### Loading Data Pattern

```python
import scipy.io as sio
import numpy as np
from pathlib import Path

# Load single subject
data = sio.loadmat('data/ALPHA/AD/1.mat')

# Load all subjects from a category
base_path = Path('data/ALPHA/AD')
all_data = [sio.loadmat(f) for f in sorted(base_path.glob('*.mat'), key=lambda x: int(x.stem))]
```

### Multi-Band Analysis

When analyzing multiple frequency bands, iterate through ALPHA, BETA, DELTA, THETA directories systematically.

## Key Considerations

- This is a medical/research project - results should be reproducible
- Use random seeds for reproducibility: `np.random.seed(15)`, `random_state=15`
- Typical ML pipeline: data loading → normalization/standardization → feature selection → cross-validation → model evaluation
- Performance metrics: accuracy, sensitivity, specificity, F1-score, AUC-ROC (especially important for medical classification)
