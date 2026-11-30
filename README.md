# Dogs vs. Cats — Image Classification

A deep learning project comparing a custom convolutional neural network
(CNN) with an ImageNet-pretrained VGG16 model using 5,000 images from
the Dogs vs. Cats dataset.

For methodology, model configurations, experimental results, and
limitations, see the [Project Documentation](documents/PROJECT_DOCUMENTATION.md).

## Getting Started

### 1. Clone the Repository

```powershell
git clone https://github.com/JohnBuni/dogs_vs_cats.git
cd dogs_vs_cats
```

### 2. Create a Virtual Environment

Python 3.11 is recommended.

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

This project uses Keras with the PyTorch backend.

Choose one of the following PyTorch installation options.

**NVIDIA GPU with CUDA 12.8:**

```powershell
python -m pip install torch==2.11.0 torchvision==0.26.0 --index-url https://download.pytorch.org/whl/cu128
```

**CPU only:**

```powershell
python -m pip install torch==2.11.0 torchvision==0.26.0 --index-url https://download.pytorch.org/whl/cpu
```

Install the remaining dependencies:

```powershell
python -m pip install -r requirements.txt
```

### 4. Download the Dataset

Download the [Dogs vs. Cats dataset](https://www.kaggle.com/datasets/biaiscience/dogs-vs-cats)
and place the downloaded ZIP archive at:

```text
data/archive.zip
```

Create the `data` directory if it does not exist.

Do not extract the archive manually. The notebook automatically
extracts the prescribed subset of 5,000 images.

### 5. Run the Notebook

1. Open the project folder in VS Code with the Python and Jupyter extensions installed.
2. Open `Dogs_vs_Cats.ipynb`.
3. Select the Python kernel associated with `.venv`.
4. Run the notebook cells in order.

The pretrained VGG16 weights are downloaded automatically on the
first run. Model checkpoints are generated during training.

GPU acceleration is recommended to reduce training time.

## Troubleshooting

If the virtual environment does not appear in the notebook kernel
list, activate it and register it manually:

```powershell
python -m ipykernel install --user --name dogs-vs-cats --display-name "Python (Dogs vs Cats)"
```

Reload VS Code and select **Python (Dogs vs Cats)** from the kernel list.

## Documentation

The [notebook](Dogs_vs_Cats.ipynb) contains the complete implementation,
visualizations, experimental results, and conclusions.

Additional technical details are available in the
[Project Documentation](documents/PROJECT_DOCUMENTATION.md).