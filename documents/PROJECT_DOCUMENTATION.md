# Project Documentation — Dogs vs. Cats

## 1. Project Overview

This project investigates binary image classification through a
comparison of a custom convolutional neural network and a pretrained
VGG16 architecture.

The objective is to examine the effectiveness of transfer learning
and fine-tuning when training data is limited.

## 2. Dataset

The project uses the Asirra Dogs vs. Cats dataset from Kaggle.
Following the instructor's prescribed partitioning methodology,
5,000 labeled images are selected from the original dataset.

| Partition | Cats | Dogs | Total |
|---|---:|---:|---:|
| Training | 1,000 | 1,000 | 2,000 |
| Validation | 500 | 500 | 1,000 |
| Testing | 1,000 | 1,000 | 2,000 |
| Total | 2,500 | 2,500 | 5,000 |

The dataset is balanced across both classes. All selected images
were verified to be readable, with no overlapping filenames
between partitions.

## 3. Exploratory Data Analysis

The exploratory analysis examines:

- Class distribution
- Sample images
- Image dimensions and aspect ratios
- Image formats and color modes
- Brightness and contrast
- Low-resolution images
- Potential image quality issues

The analysis identified substantial variation in image dimensions,
lighting, backgrounds, animal poses, and visual composition.

These findings informed the preprocessing and augmentation strategy.

## 4. Image Preprocessing

Images are converted to RGB and resized to 128 × 128 pixels
using aspect-ratio-preserving padding.

Cats are encoded as class 0 and dogs as class 1.

Training augmentation includes horizontal flipping, rotation,
zoom, and contrast adjustment.

The custom CNN scales pixel values to the range [0, 1], while
VGG16 uses ImageNet-specific preprocessing.

Random augmentation is disabled during validation and testing.

## 5. Model Development

### Custom CNN

The custom CNN contains three convolutional blocks with
progressively increasing filter counts of 32, 64, and 128.

Batch normalization, max pooling, global average pooling,
and dropout are incorporated into the architecture.

The model contains 110,561 parameters.

### VGG16 Transfer Learning

VGG16 is initialized with pretrained ImageNet weights.
Its original classification layers are replaced with a
binary classification head.

Training is performed in two phases:

1. Freeze the convolutional base and train the classification head.
2. Unfreeze the fifth convolutional block and fine-tune using a
   reduced learning rate.

Both VGG16 configurations contain 14,780,481 parameters.

### Training Configuration

| Configuration | Learning Rate | Maximum Epochs |
|---|---:|---:|
| Custom CNN | 0.001 | 50 |
| VGG16 Feature Extraction | 0.001 | 20 |
| VGG16 Fine-Tuning | 0.00001 | 20 |

All models use the Adam optimizer, binary cross-entropy loss,
and a batch size of 16.

ModelCheckpoint, EarlyStopping, and ReduceLROnPlateau callbacks
monitor validation loss and preserve the best-performing
checkpoints.

## 6. Model Evaluation

The saved model checkpoints are evaluated using the same
held-out test dataset of 2,000 images.

Evaluation includes accuracy, confusion matrices, precision,
recall, F1-score, precision-recall curves, average precision,
and misclassification analysis.

### Experimental Results

| Metric | Custom CNN | VGG16 Feature Extraction | VGG16 Fine-Tuned |
|---|---:|---:|---:|
| Test Accuracy | 72.60% | 94.80% | 95.30% |
| Test Loss | 0.5519 | 0.1477 | 0.1591 |
| Macro F1-Score | 0.7258 | 0.9480 | 0.9530 |
| Average Precision | 0.8113 | 0.9917 | 0.9930 |
| Incorrect Predictions | 548 | 104 | 94 |
| Training Time (Minutes) | 15.56 | 10.35 | 18.40 |

The fine-tuned VGG16 model achieved the highest observed test
accuracy, reducing classification errors by approximately 82.85%
relative to the custom CNN.

The feature extraction checkpoint achieved the lowest validation
loss and remains the preferred model under the established
validation-loss-based selection criterion.

The complete fine-tuning duration includes both VGG16 training phases.

## 7. Limitations

- Limited training dataset size.
- Reduced image resolution.
- Potential image artifacts and non-photographic content.
- High-confidence incorrect predictions.
- Evaluation using a single prescribed dataset partition and seed.
- No independent external dataset evaluation.
- Computational constraints associated with available hardware.

## 8. Reproducibility

The experiment was conducted using:

- Python 3.11.3
- Keras 3.15.1
- PyTorch 2.11.0 with CUDA 12.8
- NVIDIA GeForce GTX 1650 Ti with 4 GB of video memory
- Random seed: 42

Results and execution times may vary across software versions
and hardware configurations.

The dataset, virtual environment, and generated model checkpoints
are excluded from version control.

## 9. Conclusion

Transfer learning substantially improved image classification
performance compared with training a custom CNN from scratch.

Fine-tuning provided an additional improvement in classification
accuracy, although feature extraction achieved lower validation
and test loss.

These results illustrate the importance of evaluating both
predictive performance and computational trade-offs when
selecting a deep learning model.

For the complete implementation, visualizations, analysis, and
references, see [Dogs_vs_Cats.ipynb](../Dogs_vs_Cats.ipynb).

## References

- [Dogs vs. Cats Dataset](https://www.kaggle.com/datasets/biaiscience/dogs-vs-cats)
- [VGG16 Research Paper](https://arxiv.org/abs/1409.1556)
- [Keras Transfer Learning Guide](https://keras.io/guides/transfer_learning/)
- [PyTorch Installation Documentation](https://pytorch.org/get-started/previous-versions/)