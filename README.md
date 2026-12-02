<h1 align="center">Apply SSP projectors</h1>

<p align="center">
  Applies precomputed signal-space projection (SSP) projectors (for example ECG or EOG) to continuous MEG/EEG data with MNE-Python and saves the cleaned raw FIF.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.674"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.674-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Applies precomputed signal-space projection (SSP) projectors (for example ECG or EOG) to continuous MEG/EEG data with MNE-Python and saves the cleaned raw FIF.**

Reads the continuous data with `mne.io.read_raw_fif` and the projector file with `mne.read_proj`, adds the projectors with [`Raw.add_proj`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.add_proj), applies them with [`Raw.apply_proj`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.apply_proj) and saves the result as `out_dir/raw.fif`. For quality control it also builds an ECG-evoked response ([`mne.preprocessing.create_ecg_epochs`](https://mne.tools/stable/generated/mne.preprocessing.create_ecg_epochs.html)) and plots the projectors against it with [`mne.viz.plot_projs_joint`](https://mne.tools/stable/generated/mne.viz.plot_projs_joint.html) (`out_figs/joint-plot.png`, also shown in `product.json`). Use it after an App that computes SSP projectors to remove the artefact components from the data. The App accepts continuous (raw) FIF data only, not epoched data.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` · `neuro/meeg/mne/projection` |
| **Outputs** | `neuro/meg/fif` (tag `ssp-applied`) · `generic/image/png` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 8 CPUs · 0.17 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.674](https://doi.org/10.25663/brainlife.app.674) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `mne` | `neuro/meeg/mne/raw` | yes | Continuous MEG/EEG data (MNE raw FIF) to which the projectors are applied. |
| `projection` | `neuro/meeg/mne/projection` | yes | Precomputed SSP projector file (`.fif`), for example from an ECG/EOG SSP App. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meg/fif` (tag `ssp-applied`) | Raw data with the SSP projectors applied (`raw.fif`). |
| `out_figs` | `generic/image/png` | Joint plot of the projectors and the ECG-evoked response (`joint-plot.png`). |

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.674](https://doi.org/10.25663/brainlife.app.674), choose the continuous data (`mne`, `neuro/meeg/mne/raw`) and the projector file (`projection`, `neuro/meeg/mne/projection`) from your project and press **Execute**. The cleaned data (`neuro/meg/fif`, tag `ssp-applied`) and the joint plot (`generic/image/png`) are saved to your project.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/) (the App runs in `brainlifemeeg/mne:1.12.1`).

1. Clone this repository:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/ssp-apply.git
   cd ssp-apply
   ```

2. Create `config.json` with the paths to your inputs:

   ```json
   {
       "mne": "/path/to/sub-01_task-example_raw.fif",
       "projection": "/path/to/sub-01_task-example_proj.fif"
   }
   ```

3. Run `./main`. The outputs are written to `out_dir/` and `out_figs/`.

## Configuration Parameters

The App reads two configuration keys, both required input paths; it has no other parameters. A missing or empty key makes the App stop with an error message in `product.json`.

| key | type | default | description |
|---|---|---|---|
| `mne` | string (path) | required | Continuous MEG/EEG data (raw FIF) to which the projectors are applied. |
| `projection` | string (path) | required | SSP projector file (`.fif`) to add to the data and apply. |

## Limitations

- Only continuous data is read (`mne.io.read_raw_fif`); an epoched FIF file is not accepted.
- The quality-control plot calls `create_ecg_epochs` on the input data, which needs an ECG channel or MEG channels from which MNE can reconstruct one.
- As currently written, the joint plot traces the channel `MEG 0111` and shows the projectors from the fourth one onward (the first three are skipped); the saved `raw.fif` always has all projectors in the file applied.
- Consequence of those two hard-coded choices: if the data has no channel named `MEG 0111` (EEG-only or non-Neuromag data), `plot_projs_joint` raises a `ValueError`; if the projector file holds three or fewer projectors, nothing is left to plot and it raises `ValueError: max() arg is an empty sequence`. Both happen after `out_dir/raw.fif` has been saved, but `main` stops on the error (`set -e`), so no `product.json` and no `out_figs/joint-plot.png` are produced.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Apply SSP projectors. brainlife.io App. [doi:10.25663/brainlife.app.674](https://doi.org/10.25663/brainlife.app.674)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Saeed Zahran (https://github.com/zahransa)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
