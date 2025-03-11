# Forecasting workflow

The main ML workflow comprises 4 consecutive steps,
as illustrated below. The executed
experiments are logged to the MLflow tracking server and can be
visualized by the user using the MLflow UI.

![Experimentation_Pipeline drawio](https://github.com/user-attachments/assets/b6da3de0-1e67-4ac1-b16b-837d12b189c9)


## Data loading

DeepTSF can handle univariate, multivariate, and multiple time series,
optionally including external variables (covariates). Firstly, the
dataset is loaded from local or online sources. Currently Deep-TSF
supports csv files of specific schema. In this context, the connectors
that enable data ingestion vary depending on the use case and the schema
of the respective data source and shall be engineered by the DeepTSF
user. We provide an example of this connector, which works with MongoDB.
After that, validation is performed to ensure that the files provided by
the user respect the required schema. The files are saved on the MLflow
tracking server so that they are available for the data pre-processing
stage.

## Data pre-processing

Then, data pre-processing is performed. Specifically, for each component
of each time series, outlier detection is optionally conducted by
removing values that differ more than an arbitrary number (defined by
the user) of standard deviations from their monthly average, or that are
zero in the case of a non-negative time series. Outliers are replaced by
missing values. Subsequently, missing data may be imputed by using a method
from the following list:

* **linear**: Simple linear interpolation, the values are treated as equally spaced ignoring the index.
* **time**: Linear interpolation taking time index into account. Only supports daily resolution and higher.
* **pad**: Use last non-nan value.
* **nearest**: Use nearest non-nan value.
* **polynomial**: Calls [scipy.interpolate.interp1d](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.interp1d.html). Also requires the user to specify order.
* **spline**: Calls [scipy.interpolate.UnivariateSpline](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.UnivariateSpline.html). Also requires the user to specify order.
* **peppanen**: Weighted average of historical data and linear interpolation as proposed by Peppanen et. al. \[1\]
* **krogh**: Calls [scipy.interpolate.KroghInterpolator](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.KroghInterpolator.html).
* **piecewise_polynomial**: Calls [scipy.interpolate.PPoly](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.PPoly.html).
* **pchip**: Calls [scipy.interpolate.PchipInterpolator](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.PchipInterpolator.html).
* **akima**: Calls [scipy.interpolate.Akima1DInterpolator](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.Akima1DInterpolator.html).
* **cubicspline**: Calls [scipy.interpolate.CubicSpline](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.CubicSpline.html).
* **none**: No interpolation is applied.

## Training and validation

After the pre-processing stage, the data is scaled using min-max
scaling, and is split into training, validation, and testing data sets.
Then, the training of the model begins using only the training data set.
The currently supported models are N-BEATS, Transformer , NHiTS,
temporal convolutional networks, (block) recurrent neural networks,
temporal fusion transformers, LightGBM, ARIMA, random forest, and seasonal
naive as from the documentation of Darts forecasting models. The latter
can serve as an effective baseline depending on the seasonality of the
time series. Hyperparameter optimization can be also triggered using the
Optuna library. DeepTSF supports both exhaustive and Tree-Structured
Parzen Estimator-based \[2\] hyperparameter search. The first method
tests all possible combinations of the tested hyperparameters, while the
second one uses probabilistic methods to explore the combinations that
result to optimal values of the user-defined loss function. Ultimately,
a method based on functional analysis of variance (fANOVA) and random
forests, as proposed in \[3\], is used to calculate the importance of
each hyperparameter during optimization. In this context, a bar graph
showing the aforementioned results is produced and stored as an artifact
to MLflow.

## Evaluation and explanation

When model training is complete, evaluation is performed through
backtesting on the testing data set. Specifically, for each time series
given to the function, it consecutively forecasts time series blocks of
length equal to the forecast horizon of the model from the beginning
until the end of the test set. This operation takes place by default
with a stride equal to forecast horizon but can be changed by the user.
Then, evaluation metrics are calculated using the resulting forecasted
time series. The evaluation metrics that are supported are: mean
absolute error (MAE), root mean squared error (RMSE), min-max and mean
normalized mean squared error (NRMSE), mean absolute percentage error
(MAPE), standardized mean absolute percentage error (sMAPE), and mean
absolute scaled error (MASE). In the case of multiple time series, it is
possible for all evaluation sub-series to be tested leading to an
average value for each one of the metrics. In this case, DeepTSF stores
the results for all time series. Additionally, it is possible to analyze
the output of ML and DL models using SHapley Additive exPlanations
\[4\]. Each SHAP coefficient indicates how much the output of the model
changes, given the current value of the corresponding feature. In
DeepTSF’s implementation, the lags after the start of each sample are
considered as the features of each model. Following that, a beeswarm
plot is produced. In addition, a minimal bar graph is produced showing
the average of the absolute value of the SHAP coefficients for each
attribute. Finally, three force plot charts are produced, showing the
exact value of its SHAP coefficients for a random sample. The above
mentioned artifacts are accessible through the MLflow tracking UI.

## All methods summarized

In the table bellow, all methods supported for interpolation, outlier 
detection, and prediction (models) are summarized:

| Imputation Method    | Outlier Detection          | Prediction Method |
|----------------------|----------------------------|-------------------|
| Linear               | Variance from monthly mean | NBEATS            |
| Time                 |                            | NHiTS             |
| Pad                  |                            | Transformer       |
| Nearest              |                            | RNN               |
| Polynomial           |                            | TCN               |
| Spline               |                            | BlockRNN          |
| Peppanen             |                            | TFT               |
| Krogh                |                            | ARIMA             |
| Piecewise Polynomial |                            | LightGBM          |
| PCHIP                |                            | RandomForest      |
| Akima                |                            | Naive             |
| Cubic Spline         |                            |                   |
| None                 |                            |                   |

## References
[1]: Peppanen, J., Zhang, X., Grijalva, S., & Reno, M. J. (2016). Handling bad or missing smart meter data through advanced data imputation. 2016 IEEE Power and Energy Society Innovative Smart Grid Technologies Conference, ISGT 2016. https://doi.org/10.1109/ISGT.2016.7781213  <br>
[2]: Bergstra, J., Bardenet, R., Bengio, Y., & Kégl, B. (2011). Algorithms for Hyper-Parameter Optimization. Advances in Neural Information Processing Systems, 24. https://doi.org/https://dl.acm.org/doi/10.5555/2986459.2986743  <br>
[3]: Hutter, F., Hoos, H., & Leyton-Brown, K. (2014). An Efficient Approach for Assessing Hyperparameter Importance. In E. P. Xing & T. Jebara (Eds.), Proceedings of the 31st International Conference on Machine Learning (Vol. 32, Issue 1, pp. 754–762). PMLR.  <br>
[4]: Lundberg, S. M., & Lee, S.-I. (2017). A Unified Approach to Interpreting Model Predictions. In I. Guyon, U. von Luxburg, S. Bengio, H. Wallach, R. Fergus, S. Vishwanathan, & R. Garnett (Eds.), Advances in Neural Information Processing Systems (Vol. 30). Curran Associates, Inc. https://proceedings.neurips.cc/paper_files/paper/2017/file/8a20a8621978632d76c43dfd28b67767-Paper.pdf 
