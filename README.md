# NeRF: Neural Radiance Fields in TensorFlow

This project is a simple implementation of Neural Radiance Fields (NeRF) in TensorFlow. NeRF uses a neural network to represent 3D scenes and can create realistic new views from a few input images.

![NeRF Example Animation](output.gif)

## Features
- Minimal, readable implementation of NeRF
- Volume rendering for realistic scene synthesis
- Positional encoding and MLP-based scene representation
- Training and rendering pipeline

## Getting Started
1. Install dependencies (see requirements or use conda for TensorFlow, numpy, matplotlib, etc.)
2. Place your dataset in the workspace (see `nerf_data.npz` for example format)
3. Run the notebook `main.ipynb` to train and render novel views

## Usage
- Open `main.ipynb` in Jupyter or VS Code
- Follow the notebook cells to load data, train the model, and visualize results

## Reference
This implementation is inspired by the original NeRF paper:

**NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis**  
[arXiv:2003.08934](https://arxiv.org/abs/2003.08934)

## Acknowledgements
- The original authors of NeRF
- TensorFlow and open-source contributors

---
For more details, see the original paper and project page linked above.