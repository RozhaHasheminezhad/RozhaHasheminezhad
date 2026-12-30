# Image classification on STL-10

[Open the PyTorch notebook](stl10-cnn.ipynb) · [Setup](../README.md#run-the-projects)

I trained a convolutional neural network to distinguish ten image classes and tracked when extra training stopped improving accuracy on unseen validation images.

## Model and evaluation

I resized the RGB images to 64 × 64 pixels. Three convolutional blocks with batch normalization, ReLU and max pooling produce 128 feature maps of size 8 × 8. A fully connected classifier with dropout converts those maps into ten class scores.

![Training and validation accuracy over 20 epochs. Validation peaks at 64.70% at epoch 18.](training.svg)

| Epoch | Training accuracy | Validation accuracy |
| ---: | ---: | ---: |
| 18 | 68.42% | 64.70% |
| 20 | 69.38% | 61.90% |

Training accuracy rose over the last two epochs while validation accuracy fell by 2.8 percentage points. This suggests that saving the model at the highest validation score would be useful in a future run. The split used 4,000 images for training and 1,000 for validation. The separate 8,000-image test set remains unscored.

## Run

Open [stl10-cnn.ipynb](stl10-cnn.ipynb) and run all cells. Torchvision downloads the large [STL-10 archive](https://cs.stanford.edu/~acoates/stl10/) on first use. To reuse a local copy, place the extracted `stl10_binary` folder under `data/` beside the notebook.
