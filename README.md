# Lung Cavity Estimation

Lung cavity estimation from paired hyperpolarised 129Xe MRI and proton MRI with a dual-channel network. This repository contains the trained model and the configuration needed to run inference.

> **Legacy software.** The model uses [NiftyNet](https://github.com/NifTK/NiftyNet) with TensorFlow 1.15, both of
> which are no longer maintained. Use Linux x86_64. Installation from `environment.yml` and CPU inference were
> checked on Linux using synthetic images; GPU inference has not been re-tested. The standard TensorFlow 1.15
> package does not run on Apple silicon.

## Installation

```bash
git lfs install
git clone https://github.com/josh-astleyK/Lung-Cavity-Estimation.git
cd Lung-Cavity-Estimation
conda env create -f environment.yml
conda activate lung-cavity-estimation
```

A CPU is used by default. For GPU inference install `tensorflow-gpu==1.15.*` with a matching CUDA toolkit and set
`num_gpus` in `config_inference.ini`.

## Usage

Paired scans as NIfTI files: 129Xe MRI in `input/VENT/` and proton MRI in `input/H1/`. In `config_inference.ini`, set `filename_contains` in `[VENT]` and `[H1]` to the prefix or suffix that identifies each file, so that the two scans of one subject share a common name. With the supplied settings, name them `input/VENT/vent_<subject>.nii.gz` and `input/H1/<subject>_anat2.nii.gz`.

```bash
bash run_inference.sh
```

Segmentations are written to `output/` as `window_seg_<subject>__niftynet_out.nii.gz` (1 = segmented region).
NiftyNet also writes file lists and logs into `model/`; delete `model/*.csv` before running on a new set of files.

## Troubleshooting

For anisotropic or unusually formatted images, try changing `border` (for example `(8, 8, 8)`),
`spatial_window_size`, `axcodes` or `volume_padding_size` in `config_inference.ini`.

## Intended use

Research use only. Not a medical device and not for clinical decision-making. The model was trained at the
University of Sheffield; check the paper for the data it was developed on.

## Paper

Astley JR, Biancardi AM, Marshall H, Hughes PJC, Collier GJ, Smith LJ, Eaden JA, Hughes R, Wild JM, Tahir BA. **A Dual-Channel Deep Learning Approach for Lung Cavity Estimation From Hyperpolarized Gas and Proton MRI**. *Journal of magnetic resonance imaging : JMRI*, 2023. https://doi.org/10.1002/jmri.28519
