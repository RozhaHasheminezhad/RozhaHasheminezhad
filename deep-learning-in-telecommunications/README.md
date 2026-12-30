# Deep learning projects

**Rozha Hasheminezhad** · Deep Learning in Telecommunications · PyTorch

### [Monthly sales forecasting with an LSTM](sales-forecasting-lstm)

I compared a recursive 12-month forecast with the same months of the previous year. The seasonal baseline had a lower mean absolute error on the revised sales data. The project includes the trained weights and a separate option for retraining.

[Notebook](sales-forecasting-lstm/sales-forecasting-lstm.ipynb) · [Forecast plot](sales-forecasting-lstm/forecast.png) · [Model weights](sales-forecasting-lstm/AlcoholSales_LSTM_best.pth)

### [Image classification on STL-10](stl10-cnn)

I trained a convolutional network on 4,000 labeled images. Validation accuracy peaked at **64.70%** in epoch 18, then fell to 61.90% by epoch 20.

[Notebook](stl10-cnn/stl10-cnn.ipynb) · [Training and validation curves](stl10-cnn/training.svg)

### [Forest cover classification with an MLP](forest-cover-mlp)

I used 54 map features to predict seven forest cover types across 581,012 observations. The project documents the **90.71%** test result and the effect of scaling features before the split.

[Notebook](forest-cover-mlp/forest-cover-mlp.ipynb) · [Training loss](forest-cover-mlp/training.svg)

## Run the projects

From this directory, install the shared dependencies in a Python 3.12 virtual environment and start JupyterLab.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open a project folder, select its notebook and run the cells in order. Each project page lists the data it needs. All three support CPU execution.
