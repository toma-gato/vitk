# Longitudinal Study of Brain Tumor Evolution

## Objective

This project was developed in Python using ITK and VTK. It enables semi-automated processing via command-line or through an interactive interface. It provides longitudinal tracking of tumor changes from two MRI scans acquired from the same patient at different dates.
The analysis includes image registration, tumor segmentation, and quantitative change assessment.

## Project Structure

```
tumor_evolution/
│
├── Data/
│   ├── case6_gre1.nrrd                # First scan (fixed image)
│   ├── case6_gre2.nrrd                # Second scan (moving image)
│   ├── registered.nrrd                # Registered image (generated)
│   ├── fixed_brain_mask.nrrd          # Brain mask from first scan (generated)
│   ├── fixed_tumor_mask.nrrd          # Tumor mask from first scan (generated)
│   ├── registered_brain_mask.nrrd     # Brain mask from second scan (generated)
│   └── registered_tumor_mask.nrrd     # Tumor mask from second scan (generated)
│
├── src/
│   ├── registration.py         # Image registration
│   ├── segmentation.py         # Tumor segmentation
│   ├── analysis.py             # Change analysis
│   └── visualization.py        # Visualization of results
│
├── main.py                     # Main entry point
├── README.md                   # Documentation
└── requirements.txt            # Dependencies
```

## Installation

### Required Dependencies

```bash
pip install itk
pip install vtk
pip install numpy
pip install matplotlib
```

### Automatic Installation

```bash
pip install -r requirements.txt
```

## Usage

### Full Execution

```bash
python main.py
```

This runs the full pipeline automatically and produces:
- Image registration
- Tumor segmentation
- Quantitative change analysis
- Visualization of results

### Step-by-Step Execution

- Registration: --step register
- Segmentation: --step segment
- Analysis: --step analyze
- Final visualization: --step viz

Example:

```bash
python main.py --step segment --viz
```

### Interactive Visualization

During final visualization, the following keyboard shortcuts are available:

- 1: Show/hide tumor from first scan (yellow)

- 2: Show/hide tumor from second scan (blue)

- b: Show/hide brain (gray)

## Implemented Methods

### 1. Image Registration (`registration.py`)

**Chosen Algorithm** : Rigid registration

**Components** :
- **Transform** : `VersorRigid3DTransform` (6 parameters : 3 rotations + 3 translations)
- **Metric** : `MattesMutualInformationImageToImageMetricv4`
- **Optimizer** : `RegularStepGradientDescentOptimizerv4`
- **Initialization** : `CenteredTransformInitializer` with geometric centering

**Optimized parameters** :
- Learning rate : 0.2
- Iterations : 300
- Scales : [1000, 1000, 1000, 1, 1, 1] (balance rotation/translation)

**Justification** : Rigid registration is appropriate for brain MRI where differences mainly come from patient repositioning.

### 2. Tumor Segmentation (`segmentation.py`)

**Main Method** : Region growing, morphology, and connected components

**Pipeline** :
1. **Interactive seed selection**: User clicks on a voxel inside the tumor via a slice slider interface.
2. **3D region growing**: Voxels included if intensity ∈ [0.8×seed, 1.2×seed].
3. **Binary thresholding**: Generates a binary mask.
4. **Morphological opening**: Removes noise while preserving tumor shape.
5. **Connected component labeling**: Identifies disjoint tumor regions.
6. **Size filtering**: Keeps only components ≥ 100 voxels.

**Complementary Method** : Brain segmentation (segment_brain)
1. **Otsu thresholding**
2. **Morphological closing**
3. **Largest connected component extraction**

**Justification** : Region growing is effective in low-contrast cases. Manual seed selection improves accuracy.

### 3. Change Analysis (`analysis.py`)

**Computed Metrics** :

1. **Volume difference** :
    - Absolute tumor volume (mm³)
    - Absolute and relative difference
    - Growth or shrinkage indicator

2. **Dice Coefficient** :
    - Spatial similarity measure between 0 and 1
    - Assesses geometric over

3. **Intensity statistics** :
   - Mean, standard deviation, median, min, max
   - Tissue property comparison

**Formulas** :
- Volume = VoxelCount × SpacingX × SpacingY × SpacingZ
- Dice = 2 × |A ∩ B| / (|A| + |B|)

### 4. Visualization (`visualization.py`)

**2D Visualization (matplotlib)** :
- Interactive seed selection for region growing
- Axial slice slider for MRI navigation

**3D Visualization (VTK)** :
- Volume rendering with `vtkSmartVolumeMapper`
- Isosurfaces for :
   - Brain mask (transparent gray)
   - First tumor (yellow)
   - Current tumor (blue)

- Keyboard controls :
   - 1 : Toggle first tumor
   - 2 : Toggle second tumor
   - b : Toggle brain

**Justification** : 2D interface enables intuitive seed placement. 3D rendering provides spatial understanding of tumor evolution.

## Expected Results

### Example quantitative outputs

```
Volume tumeur 1 : 5454.00 mm³
Volume tumeur 2 : 6399.00 mm³
Différence : 945.00 mm³
Dice : 0.794
Moyennes d'intensité : T1=700.56 ± 67.29, T2=674.74 ± 59.59
Différence moyenne d'intensité : -25.81
```


## Challenges

### 1. Automatic segmentation
- **Issue** : Fully automatic segmentation was not robust
- **Solution** : Semi-automatic method with user interaction

### 2. ITK image types
- **Issue** : Compatibility between ITK image types
- **Solution** : Systematic conversion using `CastImageFilter`


## Credits

**Développeurs** :
- Galateau Thomas
- Sue Nathan
- Lépinay Jules-Victor

**Libraries used** :
- ITK (Insight Segmentation and Registration Toolkit)
- VTK (Visualization Toolkit)
- NumPy
- Matplotlib
