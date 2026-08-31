<h1 align="center">Agent-HGR: Secure AR/VR Text Entry</h1>

<p align="center">
  <a href="https://doi.org/10.1109/SMC42975.2020.9283348"><img src="https://img.shields.io/badge/Paper-IEEE_SMC-2f6f9f.svg" alt="Paper"></a>
  <a href="bushra.ipynb"><img src="https://img.shields.io/badge/Notebook-bushra.ipynb-F37626.svg" alt="Notebook"></a>
  <a href="https://www.kaggle.com/nizamuddinmaitlo"><img src="https://img.shields.io/badge/Datasets-Kaggle-20BEFF.svg" alt="Kaggle datasets"></a>
  <a href="https://scholar.google.com/citations?user=bvyKhaEAAAAJ&hl=en"><img src="https://img.shields.io/badge/Publications-Google_Scholar-4285F4.svg" alt="Google Scholar"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code_License-MIT-2ea44f.svg" alt="MIT License"></a>
</p>

<p align="center"><b>Nizamuddin Maitlo</b></p>

<p align="center">Hand-gesture recognition for secure AR/VR text entry with calibration, explainability, and decision gating.</p>

## 🔥 Overview

Agent-HGR is an experimental hand-gesture recognition workflow for AR/VR text entry. It compares compact and transfer-learning backbones, calibrates predictive confidence, visualizes model attention, and applies accept, repeat, and reject decision rules.

## ✨ Contributions

- CNN, MobileNet, and EfficientNet comparisons.
- Confidence and uncertainty calibration.
- Accept, repeat, and reject decision policy for text-entry gestures.
- Grad-CAM explanations and robustness evaluation.

## 🧪 Experimental protocol

- Images are discovered from the HGR dataset folder attached to the notebook.
- Training, validation, and test evaluation are kept separate.
- Decision gating is evaluated after model prediction and calibration.

## 📓 Notebook

The complete experiment is implemented in [bushra.ipynb](bushra.ipynb). Data discovery, preprocessing, training, evaluation, and export steps are kept together so the workflow can be reviewed and rerun from top to bottom.

## 🛠️ Installation

Create a Python environment and install the listed dependencies:

```bash
python -m pip install -r requirements.txt
```

The notebook is configured for Kaggle. A CUDA-capable GPU is recommended where GPU training is enabled.

## 📦 Datasets

Datasets, trained weights, and generated experiment outputs are not stored in this repository.

| Resource | Purpose | Link |
|---|---|---|
| HGR-Dataset | Hand-gesture recognition for text-entry experiments | [Kaggle dataset](https://www.kaggle.com/datasets/nizamuddinmaitlo/hgr-dataset) |

On Kaggle, attach the dataset through **Add Input** before running the notebook. External datasets remain subject to the licenses and terms on their source pages.

## 🚀 Running the experiment

### Kaggle

1. Upload or import [bushra.ipynb](bushra.ipynb).
2. Attach the dataset listed above through **Add Input**.
3. Enable a GPU accelerator when required by the configured model.
4. Run the notebook from top to bottom.

### Local Jupyter

```bash
python -m pip install -r requirements.txt
jupyter notebook bushra.ipynb
```

Dataset paths may need to be changed when running outside Kaggle.

## ♻️ Reproducibility

- Keep the documented train, validation, and test protocol unchanged when comparing models.
- Fit thresholds, calibration parameters, and feature transformations without using final test labels.
- Record the random seed, package versions, accelerator, and dataset version for each run.
- Treat saved tables and figures under the notebook's output directory as generated artifacts rather than source files.

## 📚 Paper information

This notebook extends the hand-gesture text-input research introduced in the IEEE SMC publication below.

| Publication | Venue | Year | Link |
|---|---|---:|---|
| HGR: Hand-Gesture-Recognition Based Text Input Method for AR/VR Wearable Devices | 2020 IEEE International Conference on Systems, Man, and Cybernetics (SMC), 744–751 | 2020 | [DOI](https://doi.org/10.1109/SMC42975.2020.9283348) |

## ⭐ Citation

For research building on this repository, cite the relevant publication or dataset descriptor:

```bibtex
@inproceedings{nooruddin2020hgr,
  title     = {HGR: Hand-Gesture-Recognition Based Text Input Method for AR/VR Wearable Devices},
  author    = {Nooruddin, Nooruddin and Dembani, Rahool and Maitlo, Nizamuddin},
  booktitle = {2020 IEEE International Conference on Systems, Man, and Cybernetics (SMC)},
  pages     = {744--751},
  year      = {2020},
  doi       = {10.1109/SMC42975.2020.9283348}
}
```

## ⚠️ Scope and limitations

Dataset-level classification does not replace an interactive AR/VR user study. End-to-end text-entry speed, fatigue, accessibility, sensor latency, and usability require evaluation with participants and target hardware.

## 📄 License

Repository code is released under the [MIT License](LICENSE). Datasets and publications retain their own licenses and terms.

## 🤝 Acknowledgements

The experiments use public datasets, open-source Python libraries, and Kaggle compute infrastructure. We thank the dataset contributors and software maintainers who support reproducible research.
