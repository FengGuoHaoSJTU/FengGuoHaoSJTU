# Data-Efficient Correction of Neural Density Functionals for Coupled-Cluster Atomization Energies

This repository contains the companion analysis package `Feng_NeuralDFTCorrection_Data.zip`. The package supports a comparison of the pretrained Skala neural density functional, Δ-learning corrections, and a multi-fidelity stack for molecular atomization energies. Download the source snapshot from the [GitHub Releases page](https://github.com/FengGuoHaoSJTU/FengGuoHaoSJTU/releases) to get the original ZIP together with its license notices.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24716634.svg)](https://doi.org/10.5281/zenodo.24716634)

## Archived release

- Version 1.0.0 DOI [10.5281/zenodo.24716634](https://doi.org/10.5281/zenodo.24716634)
- Concept DOI for all versions `10.5281/zenodo.24716633`
- [Zenodo archive record](https://zenodo.org/records/24716634)
- [Download the archived repository snapshot](https://zenodo.org/records/24716634/files/FengGuoHaoSJTU/FengGuoHaoSJTU-v1.0.0.zip?download=1)
- [GitHub Release v1.0.0](https://github.com/FengGuoHaoSJTU/FengGuoHaoSJTU/releases/tag/v1.0.0)

Extract the repository snapshot to find the original `Feng_NeuralDFTCorrection_Data.zip`, the README, and the accompanying license notices.

## Archive contents

All paths are relative to `JCTC_analysis_data/`, the top-level directory in the original ZIP.

| Path | Contents |
| --- | --- |
| `data/` | Compact training and validation tables with 71,871 and 730 rows, respectively. Also includes the 703 common test IDs, the training IDs excluded by the formula-disjoint protocol, and the upstream MSR-ACC/TAE25 license text. |
| `results/` | Individual results and summaries for 770 primary runs and 420 descriptor-ablation runs, plus the analysis metadata and training-pool within-formula result. The primary run records include model-selection settings and aggregate errors. |
| `protocol.json` | Feature order, training-set sizes, random seeds, model settings, split conventions, and units. |
| `scripts/` | Preserved primary analysis source and scripts to verify the package, reconstruct a training draw, repeat one selected-model draw, and reconstruct the W4-17 learning fits. |
| `w417/` and `w417_summary/` | W4-17 reference data and geometries, computed energies and descriptors, reconstructed splits and predictions for 192 learning fits, and an original figure and summary table. |
| `archive_2025/` | Historical exploratory scripts, archived results, parity predictions, and available computed outputs, including selected Skala and PBE outputs. The scripts use historical server paths and require the original inputs and environment. |

The MSR-ACC/TAE25 tables contain descriptors and electronic-structure values. The full upstream molecular geometry archives are available from the source records below. Skala model weights are distributed by the model developers.

## Verify and reproduce

Extract the ZIP and run the following commands from the `JCTC_analysis_data/` directory. Use Python 3.12 in a virtual environment. The dependency list allows installation on supported platforms and does not pin the historical environment.

```sh
python -m pip install numpy pandas pyarrow scipy scikit-learn matplotlib
python scripts/reproduce_primary.py verify
python scripts/reproduce_primary.py split --method 'revDSD-D3/TZVP' --regime formula-disjoint --N 100 --seed 20260901 --output draw.json
python scripts/verify_w417.py w417 w417_new_verification
```

`verify` checks the SHA-256 manifest, the analysis populations, and the saved run summaries. `split` reconstructs sampled and inner-split molecule IDs without training a model. `verify_w417.py` repeats the 192 learning fits from the saved electronic-structure data and writes its results to the specified output directory. Use a new output directory for each W4-17 check.

Install PyTorch separately to rerun a selected-model draw. The following example trains models and writes a new output file. Use an unused filename for `--output`.

```sh
python scripts/reproduce_primary.py rerun --method '16-fidelity stack' --N 100 --seed 20260901 --output rerun.json
```

Run `python scripts/within_formula_train_mad.py` from a separate extraction to repeat the training-pool diagnostic. The script writes `results/within_formula_train_mad.json` at a fixed path. The included `README.md` describes the historical runs and the additional requirements for new electronic-structure calculations.

The original ZIP is 21,088,836 bytes. Its SHA-256 is `72e6085a29f86f646b4c4952a29acc7744ea22013bacadecf323c5833ec48ab1`.

## Upstream data and attribution

- The primary analysis uses the 4 February 2026 revision. [MSR-ACC/TAE25](https://doi.org/10.5281/zenodo.17629321)
- The historical exploratory analysis uses the 2025 release. [MSR-ACC/TAE25](https://doi.org/10.5281/zenodo.15783826)
- Independent benchmark: Karton, A., Sylvetsky, N., and Martin, J. M. L. *W4-17: A Diverse and High-Confidence Dataset of Atomization Energies for Benchmarking High-Level Electronic Structure Methods*. *J. Comput. Chem.* **2017**, *38*, 2063–2075. [DOI 10.1002/jcc.24854](https://doi.org/10.1002/jcc.24854).
- The 215 bundled W4-17 geometry files and the reference table match the ACCDB distribution. [ACCDB source snapshot](https://github.com/peverati/ACCDB/tree/bd1f68947daab2370edccd4339cc0390dc562c29)

See [reuse rights and upstream notices](RIGHTS.md) for the terms that apply to each component.

## About Feng Guohao

I received both my B.S. and M.S. in Materials Science and Engineering from Shanghai Jiao Tong University. My interests focus on AI applications and interdisciplinary research, and I am currently engaged in collaborative research with the Shanghai Innovation Institute.
