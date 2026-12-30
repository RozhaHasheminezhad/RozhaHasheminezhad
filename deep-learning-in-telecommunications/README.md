# Deep Learning in Telecommunications

**Rozha Hasheminezhad** · PyTorch coursework

These three assignments explore how the structure of the data shapes a neural network. A multilayer perceptron takes a fixed set of features, an LSTM processes observations in time order, and a convolutional network learns spatial patterns from pixels.

| Notebook | Data and task | Result |
| --- | --- | --- |
| [HW1 · Multilayer perceptron](HW1.ipynb) | Predict one of seven forest cover types from 54 features | 90.71% test accuracy in the original run |
| [HW2 · Long short-term memory](HW2.ipynb) | Forecast 12 months of wholesale sales from the preceding year | The seasonal baseline had lower error in the checkpoint replay |
| [HW3 · Convolutional network](HW3.ipynb) | Classify 64 × 64 RGB images into ten STL-10 classes | 64.70% peak validation accuracy at epoch 18 |

## Can the LSTM beat a seasonal forecast?

I trained a two-layer LSTM to predict the next month from a 12-month window. To forecast a full year, I fed each prediction back into the next window. The baseline uses the observed value from the same month one year earlier.

![Monthly sales from March 2024 to February 2025. Both forecasts follow the January drop, but overestimate the sales rebound in February.](forecast.png)

| Forecast | Mean absolute error | Root mean square error |
| --- | ---: | ---: |
| [Saved LSTM weights](AlcoholSales_LSTM_best.pth) | 899.6 | 1,078.7 |
| Same month last year | 805.2 | 968.9 |

Errors are in millions of US dollars. Both methods captured the sharp drop in January 2025. The seasonal baseline had smaller errors on average over these 12 months.

The [FRED series](https://fred.stlouisfed.org/series/S4248SM144NCEN) has been revised since the assignment. The table uses the revised observations and the original checkpoint. The original scaling bounds came from the full series, including the forecast period. Treat this as a demonstration of the saved model. For a fresh evaluation, set `retrain = True` in HW2 and run all cells. This fits the scaler on the training period only and saves new weights to `retrained.pth`.

## How to interpret the classification results

**HW1** uses the [Covertype dataset](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_covtype.html) and a stratified 90/10 split. The original notebook scaled all rows before splitting, so the test set influenced the feature ranges. To remove that leakage in a new experiment, split first and fit the scaler only on the training rows.

**HW3** uses 4,000 training and 1,000 validation images from [STL-10](https://cs.stanford.edu/~acoates/stl10/). Validation accuracy fell from 64.70% at epoch 18 to 61.90% at epoch 20. The separate 8,000-image test set was not scored. HW1 and HW3 retain the original coursework outputs.

## Run locally

Download this folder or clone the profile repository. Open a terminal in `deep-learning-in-telecommunications` and use a Python 3.12 virtual environment.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open any notebook and run its cells in order. CPU execution is supported. HW1 and HW3 use CUDA when available.

- **HW1** downloads Covertype on first use and trains for 20 epochs.
- **HW2** runs with the included weights by default. Keep the `.pth` file beside the notebook. It downloads the series from FRED unless a local `Alcohol sales.csv` is present. The CSV needs the columns `observation_date` and `S4248SM144NCEN` and uninterrupted monthly values from January 1992 through February 2025.
- **HW3** downloads the large STL-10 binary archive on first use. To reuse an existing copy, place the extracted `stl10_binary` folder under `data/`.

The public notebooks use portable paths. HW2 aligns predictions with the final 12 observed months, adds a seasonal comparison and keeps retraining separate from the uploaded checkpoint.
