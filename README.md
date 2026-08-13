# FAU-Guided ViT Reproducibility Configuration

Configuration-only reproducibility package for the manuscript.

Pipeline:
MTCNN -> OpenFace 2.0 (17 FAUs) -> ResNet50 -> 16x16 ViT patches
-> 12-layer ViT -> 20-frame sequences -> 2-layer LSTM -> classifier.

The YAML files document only settings supported by the manuscript. Values not specified there are marked null rather than invented.

The package intentionally does not redistribute benchmark datasets, complete implementation source, extracted FAU data, frame-level lists, or model checkpoints. Dataset access remains subject to the respective official terms.

Files:
- model.yaml
- preprocessing.yaml
- training.yaml
- data_splits.yaml
- frame_sampling.yaml
- evaluation.yaml
- environment.yaml
- ablation.yaml
- reproducibility.yaml
