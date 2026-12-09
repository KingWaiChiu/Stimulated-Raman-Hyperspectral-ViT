# Label-Free Lymphocyte Subtype and State Classification by Stimulated Raman Scattering Microscopy

**King Wai Chiu, Paul J. Leanza, Ziang Li, Bryce Manifold, Hao Yuan Kueh, and Dan Fu**

University of Washington, Seattle, WA, USA

**Preprint:** [bioRxiv (2026)](https://doi.org/10.64898/2026.11.16.766877)

**Dataset:** [Figshare](https://doi.org/10.6084/m9.figshare.35262859)

## Overview

This repository accompanies our study on label-free lymphocyte classification using hyperspectral stimulated Raman scattering (SRS) microscopy and deep learning.

We develop a hyperspectral Vision Transformer (ViT) that integrates spatial and spectral information from SRS images to identify lymphocyte subtypes, differentiation states, and functional states without fluorescent labeling during inference.

Our approach enables the classification of:

- **T-cell subtypes:** CD4+ and CD8+ T cells.
- **T-cell differentiation states:** naive, effector memory, and central memory T cells.
- **T-cell functional states:** naive, activated, and exhausted T cells.

By leveraging intrinsic biomolecular contrast and attention-based feature learning, this framework provides a potential platform for non-destructive immune cell profiling and longitudinal investigations of immune cell dynamics.

## Dataset Availability

The hyperspectral SRS imaging datasets used in this study are deposited on Figshare:

**Dataset DOI:** [10.6084/m9.figshare.35262859](https://doi.org/10.6084/m9.figshare.35262859)

The data are organized in an HDF5 file (`immune_cells.h5`) containing hyperspectral single-cell images, classification labels, filenames, and dataset split assignments.

The HDF5 file contains two experimental datasets:

| Dataset | Number of cells |
| --- | ---: |
| Lymphocyte subtype classification | 30,951 |
| T-cell functional state classification | 1,827 |
| Total | 32,778 |

The lymphocyte subtype dataset supports hierarchical classification into 2, 3, and 7 classes.

## Data Extraction

The Jupyter notebook [`data extractor.ipynb`](data%20extractor.ipynb) is provided to regenerate the individual hyperspectral TIFF images and corresponding dataset directory structures from the HDF5 file.

### 1. Install Dependencies

Install the required Python packages:

```bash
pip install h5py numpy tifffile notebook
```

### 2. Download the Dataset

Download `immune_cells.h5` from [Figshare](https://doi.org/10.6084/m9.figshare.35262859).

Place the HDF5 file in the same directory as the data extraction notebook:

```text
Hyperspectral-ViT/
├── README.md
├── data extractor.ipynb
└── immune_cells.h5
```

Alternatively, the HDF5 file can be placed in the `public_dataset/` directory or its location can be specified manually by modifying `H5_PATH` in the notebook.

### 3. Run the Data Extraction Notebook

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `data extractor.ipynb` and execute all cells sequentially.

The notebook performs the following operations:

1. Loads the required libraries and locates the HDF5 dataset.
2. Displays image dimensions, data types, classification labels, and dataset split statistics.
3. Extracts individual hyperspectral images from the HDF5 file.
4. Regenerates the dataset folders according to the stored classification labels and split assignments.
5. Verifies the expected number of exported images.

### 4. Full Export or Demonstration

By default, the notebook is configured to export the complete dataset:

```python
RUN_FULL_EXPORT = True
```

To perform a small demonstration before extracting the complete dataset, change this setting to:

```python
RUN_FULL_EXPORT = False
```

The demonstration exports two images per classification task.

### 5. Output Directory Structure

The extracted datasets are saved in the `regenerated_datasets/` directory alongside the HDF5 file.

```text
regenerated_datasets/
├── DataSet_BTcell/
├── Modelling_3TypeClassification/
├── Modelling_7Type/
└── DataSet_exT/
```

Each classification directory is organized according to the original dataset split assignments and classification labels:

```text
Classification_Task/
└── Split/
    └── Class_Label/
        ├── Image_1.tif
        ├── Image_2.tif
        └── ...
```

The expected image counts for a complete export are:

| Classification task | Output directory | Number of images |
| --- | --- | ---: |
| 2-class classification | DataSet_BTcell | 30,951 |
| 3-class classification | Modelling_3TypeClassification | 30,951 |
| 7-class classification | Modelling_7Type | 30,951 |
| T-cell functional state classification | DataSet_exT | 1,827 |
| Total exported TIFF files | | 94,680 |

The 2-class, 3-class, and 7-class classification tasks use the same underlying hyperspectral images with different hierarchical classification labels.

The exported TIFF files preserve the original pixel values and data types stored in the HDF5 file, with image axes specified as `CYX` (spectral channel, height, width).

The extraction utility does not perform image normalization, augmentation, or resampling. Existing TIFF files are checked against the stored image arrays to prevent unintended overwriting of inconsistent data.

## Model Installation

Installation instructions and software dependencies for model training, inference, and evaluation will be provided with the code release.

## Citation

If you use this work in your research, please cite:

Chiu, K. W., Leanza, P. J., Li, Z., Manifold, B., Kueh, H. Y., & Fu, D. (2026). Label-Free Lymphocyte Subtype and State Classification by Stimulated Raman Scattering Microscopy. bioRxiv. https://doi.org/10.64898/2026.11.16.766877

The associated dataset is available at:

https://doi.org/10.6084/m9.figshare.35262859

## License

The code in this repository, including the training, inference, and data extraction notebooks, is released under the [MIT License](LICENSE).

The [hyperspectral SRS imaging dataset on Figshare](https://doi.org/10.6084/m9.figshare.35262859.v1) is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). If you reuse the dataset, credit the authors, link to the license, and indicate any changes you made.

## Contact

For questions about the code or dataset, contact King Wai Chiu at [kwchiuac@uw.edu](mailto:kwchiuac@uw.edu).

## Acknowledgments

This work was conducted at the University of Washington and supported by the National Institutes of Health (NIH) under grant R21AI183174.
