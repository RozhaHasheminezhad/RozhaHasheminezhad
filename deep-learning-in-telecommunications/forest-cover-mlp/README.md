# Predicting forest cover from terrain and soil

[Open the PyTorch notebook](forest-cover-mlp.ipynb) · [Setup](../README.md#run-the-projects)

How much can a map tell us about the trees growing in a location? I used a multilayer perceptron to classify forest cover from elevation, slope, soil type and other geographic features in [Covertype](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_covtype.html).

## Model and evaluation

I split 581,012 observations into 90% training and 10% testing, preserving the proportions of the seven cover types. The model passes 54 features through two 128-unit ReLU layers and predicts one score per class. I trained it with Adam and cross-entropy loss in batches of 64.

![Mean training loss decreases from 0.2553 to 0.2289 over 20 epochs.](training.svg)

The model classified **90.71%** of test examples correctly in the recorded run. Overall accuracy can hide errors on rare classes. The scaler also used feature ranges from the full dataset before the split. A stricter evaluation would fit it on the training rows alone and report recall for each class.

## Run

Open [forest-cover-mlp.ipynb](forest-cover-mlp.ipynb) and run all cells. Scikit-learn downloads the dataset on first use. The split uses a fixed seed, while the initial weights and batch order can vary.
