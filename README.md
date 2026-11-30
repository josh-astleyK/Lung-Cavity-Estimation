# Lung Cavity Estimation

Trained deep learning model that estimates the whole lung cavity from paired hyperpolarised 129Xe MRI and proton (1H) MRI.

## Paper

If you use this model, please cite:

Astley JR, Biancardi AM, Marshall H, Hughes PJC, Collier GJ, Smith LJ, Eaden JA, Hughes R, Wild JM, Tahir BA. **A Dual-Channel Deep Learning Approach for Lung Cavity Estimation From Hyperpolarized Gas and Proton MRI**. *Journal of Magnetic Resonance Imaging*, 2023. [https://doi.org/10.1002/jmri.28519](https://doi.org/10.1002/jmri.28519)

The model runs with NiftyNet and TensorFlow 1.15, which are no longer maintained. Use **Linux (x86_64)**.

## 1. Install

You need [conda](https://docs.conda.io) and [Git LFS](https://git-lfs.com) (the trained model is stored with Git LFS).

```bash
git lfs install
git clone https://github.com/josh-astleyK/Lung-Cavity-Estimation.git
cd Lung-Cavity-Estimation
conda env create -f environment.yml
conda activate lung-cavity-estimation
```

## 2. Prepare your images

Each participant needs one 129Xe scan and one corresponding proton scan, as 3D NIfTI files, named like this:

```
input/
    VENT/   vent_<subject>.nii.gz      (129Xe MRI)
    H1/     <subject>_anat2.nii.gz     (1H MRI)
```

The `<subject>` part must be the same for both files. To use other names, change `filename_contains` in the `[VENT]`
and `[H1]` sections of `config_inference.ini`.

## 3. Run inference

From the repository folder:

```bash
bash run_inference.sh
```

Each result is saved as `output/window_seg_<subject>__niftynet_out.nii.gz` (1 = lung cavity, 0 = background).

Before running on a different set of images, delete the file lists left by the previous run:

```bash
rm -f model/*.csv
```

## Troubleshooting

If a result looks poor, for example with very anisotropic or unusually formatted images, try changing these
settings in the configuration file: `border` (for example `(8, 8, 8)`), `spatial_window_size`, `axcodes` or
`volume_padding_size`. Each image must be at least as large as the inference window after resampling to 1 mm.

## Testing

Installation and inference were tested on Linux (CPU) using synthetic images.

## Intended use

Research use only. This is not a medical device and must not be used for clinical decision-making.
