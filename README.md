# Agent-HGR: Secure AR/VR Text Entry

Hand-gesture recognition for secure AR/VR text entry with calibration, explainability, and decision gating.

## Overview

Agent-HGR is an experimental hand-gesture recognition pipeline for AR/VR text entry. It compares multiple visual backbones and adds confidence calibration, a secure decision gate, robustness tests, Grad-CAM explanations, and an ablation study.

## Highlights

- CNN, MobileNet, and EfficientNet comparisons
- Confidence and uncertainty calibration
- Accept, repeat, and reject decision policy
- Grad-CAM explanations and robustness evaluation

## Notebook

The full experiment is provided in [bushra.ipynb](bushra.ipynb). It is configured for Kaggle and expects the datasets described in the notebook to be attached through the **Add Input** panel.

## Running the experiment

1. Create a Kaggle notebook or open the included notebook in Jupyter.
2. Attach the required dataset and enable a GPU accelerator where noted.
3. Install the listed dependencies.
4. Run the notebook from top to bottom.

```bash
pip install -r requirements.txt
```

Datasets, trained weights, and generated experiment outputs are not stored in this repository.

## Citation

If you use this repository in your work, please cite:

Nooruddin, N., Dembani, R., & Maitlo, N. (2020). HGR: Hand-Gesture-Recognition based text input method for AR/VR wearable devices. *2020 IEEE International Conference on Systems, Man, and Cybernetics (SMC)*, 744–751. https://doi.org/10.1109/SMC42975.2020.9283348

## License

This project is available under the MIT License.
