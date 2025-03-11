The DeepTSF workflow orchestration interface is a direct way of handling and triggering the workflow stages easily, automating the argument passing process and linking the execution of each step in a sequential order, passing the proper arguments from one to another. In this interface, Dagster acts as a workflow orchestration engine, where data processing and ML model training pipelines, are defined as jobs. Therefore, the execution of these jobs can be scheduled in fixed intervals, serving the needs of periodic training. This pipeline can be executed by running the job "deeptsf_dagster_job". Each stage of the pipeline is defined as a dagster multi-asset.

![image](https://github.com/user-attachments/assets/4f3d125c-122b-4ecd-8ffa-0dd9453edc05)

More specifically, the defined assets are the following:
* start_pipeline_run: Responsible for starting the run, and initializing MLflow parameters.
* load_raw_data_out: For loading the raw dataset to MLflow
* etl_out: For imputation, scaling, and other preprocessing
* training_and_hyperparameter_tuning_out: For training the model and / or hyperparameter tuning
* evaluation_out: For evaluation of the results

Each asset requires specific parameters to be set, which are provided using Launchpad config. The user needs to set
up this (single) config before the execution of the pipeline. 

![image](https://github.com/user-attachments/assets/9f8bdf15-4d8e-4a1b-b75e-1bea79d70426)

The stages (assets) of the pipeline, along with the parameters that are related to each one are presented below. Note here that this extensive documentation only refers to DeepTSF Dagster UI usage and not the DeepTSF UI whose functionalities are more limited. 

![Experimentation_Pipeline drawio](https://github.com/user-attachments/assets/0c3cfb73-c9b3-4ffa-a71c-01fde478e999)

## Starting the pipeline
Firstly, the pipeline is started. This first stage creates the parent run, and checks that all compulsory variables are present.

### Parameters of the pipeline
* ```experiment_name``` (type: str, default: Default) The name of the MLflow experiment this run will belong to

* ```parent_run_name``` (type: str, default: None) The name of the parent run in MLflow.
If left None, the name will be set to <model_name>_pipeline.

## Data loading
Firstly, the dataset is loaded from s3 storage or online sources. This means that in order for Dagster to access a user's files, they first need to upload them to minio, either using the frontend (every file uploaded to the frontend is also uploaded to minio's dataset-storage bucket), or uploading them to minio's dataset-storage bucket directly. Currently Deep-TSF supports csv files of the schema that is discussed in section File format. In this context, the connectors that enable data ingestion vary depending on the use case and the schema of the respective data source and shall be engineered by the DeepTSF user. We provide an example of this connector, which works with MongoDB (function load_data_to_csv in load_raw_data.py for each use case). After that, validation is performed to ensure that the files provided by the user respect the required schema. The files are saved on the MLflow tracking server so that they are available for the data pre-processing stage.

### Parameters of the pipeline

* ```from_database``` (type: bool, default: false), whether to read the dataset from the database (mongodb in our case), or from other sources. If this is true, it overrides all other options (series_csv, series_uri)

* ```database_name``` (type: str, default: rdn_load_data), which database file to read

* ```series_uri``` (type: str, default: series_uri), the uri of the online time series file to use. If series_uri is not None, and from_database is false, then this is the time series DeepTSF will use.

* ```series_csv``` (type: str, default: series_csv, mandatory if series_uri is None and from_database is false), the path to the s3 time series file to use. Must start with the name of the bucket that the time series was uploaded to. So, it should start with dataset-storage/ if using time series uploaded from the frontend. If series_uri has a non-default value, or if from_database is true, then series_csv has no effect.

* ```past_covs_csv``` (type: str, default: None), the path to the s3 time series file to use as past covariates. Must start with the name of the bucket that the time series was uploaded to. If past_covs_uri is not None, then this has no effect.

* ```past_covs_uri``` (type: str, default: None), the uri of the online time series file to use as past covariates. If past_covs_uri is not None, then this is the file DeepTSF will use as past covariates.

* ```future_covs_csv``` (type: str, default: None), the path to the s3 time series file to use as future covariates. Must start with the name of the bucket that the time series was uploaded to. If future_covs_uri is not None, then this has no effect.

* ```future_covs_uri``` (type: str, default: None), the uri of the online time series file to use as future covariates. If future_covs_uri is not None, then this is the file DeepTSF will use as future covariates.

* ```multiple``` (type: bool, default: false), whether the file used to extract the main series uses multiple file format. If true, the user could use multiple and / or multivariate series. This applies to the main time series. Covariates can be multivariate, but the number of time series must be the same as the main time series. They must follow the multiple time series file format.

* ```format``` (type: str, default: long), which file format to use. Only for multiple time series. 

## Data pre-processing

For each component of each time series, outlier detection is optionally conducted by removing values that differ more than an arbitrary number (defined by the user) of standard deviations from their monthly average, or that are zero in the case of a non-negative time series. Outliers are replaced by missing values. After this process is complete, a csv is produced showing the outliers that have been removed. Also, an interactive graph is made, showing the resulting time series, along with the outliers that were removed.

<figure id="fig:removed_outliers_example">
<img src="https://github.com/epu-ntua/DeepTSF/blob/master/deeptsf_backend/docs/figures/outliers_detection_graph.png?raw=true" style="width:15cm" />
</figure>

Subsequently, missing data may be imputed by using a multitude of imputation methods analyzed above. One of those methods (peppanen) is a weighted average of historical data and simple interpolation. This imputation method is analyzed below in more detail.

### Imputation method
This method imputes the time series using a weighted average of historical data
and simple interpolation. The weights of each method are exponentially dependent on the distance to the nearest non-NaN value. More specifically, with increasing distance, the weight of simple interpolation decreases, and the weight of the historical data increases. The imputation result is calculated based on the following formulas:  

$w = e^{a d_i}$

 $result = w L + (1 - w) H$

 where $L$ is the simple interpolation, $H$ the historical data and $d_i$ the distance. $a$ is a constant that determines how quickly simple interpolation will lose its significance to the result. 
 
 The historical data that imputes a particular datetime (we will refer to it as $current$) is calculated using the average values of datetimes that fulfil all of the following conditions:

 * They have at most wncutoff distance to the current null value's
    week number (WN), where $WN = week + hour/24 + minute/(24\cdot60)$. $week$ is the day of the week (0-6) of $current$, $hour$ is the hour (0-23), and minute is the minute (0-59). wncutoff's default value (0.000694) is a little less than a minute. This means that we take into account the datetimes that have the same week, hour and minute as $current$. Holidays are handled as
    either Saturdays (if the real day is a Friday) or Sundays (in every other case).

 * They have at most ycutoff distance (in years) from the $current$'s year. 

 * They have at most ydcutoff distance (in days) from the $current$'s yearday, where yearday is the number of days that have passed since January 1st of $current$'s year. We also use mod to include the datetimes of the previous or next year that are still at most ydcutoff days away from current's yearday. The exact formula that is used is presented below:

    $(yearday - currentYearday) \mod (daysInYear) < ydcutoff$ 

    or

    $(yearday + currentYearday) \mod (daysInYear) < ydcutoff$

    where $yearday$ is the yearday of the datetime to be included in the historical forecast, $daysInYear$ are the days in the year of that datetime, and $currentYearday$ is $current$'s yearday  

* If $current$ is before cut_date_val, it is imputed using historical data
from dates which are also before cut_date_val.

Other implemented imputation methods are the ones supported by pandas. Arguments max_thr and min_non_nan_interval are supported for these also. After imputation is finished, a csv is produced with the imputed values, as well as an interactive graph that shows the resulting series, along with its values that are the result of imputation, and its values that have been deleted due to min_non_nan_interval.

<figure id="fig:impute_graph_example">
<img src="https://github.com/epu-ntua/DeepTSF/blob/master/deeptsf_backend/docs/figures/impute_graph.png?raw=true" style="width:15cm" />
</figure>

The parameters of the pipeline associated with this method are presented below, along with all parameters of data pre-processing:

### Parameters of the pipeline
* ```resolution``` (type: str, default: None), the resolution that all datasets will use. If this is not the resolution of a time series, then it is resampled to use that resolution. The resolution is inferred from load_raw_data. All preprocessing is done using the inferred resolution and then afterwards resampling is performed. The resolution format that is understood is (optionally) a number (x) followed by the string showing the time unit (seconds, minutes, hours and days). This means that the resolution parameter should be xs, xmin, xh, or xd. Maximum supported resolution is 1 second. 

* ```year_range``` (type: str, default: None), the years to use from the datasets (inclusive). All values outside of those dates will be dropped. If none, this has no effect on the series.

* ```time_covs``` (type: bool, default: false), whether to add time covariates to the time series. If true, then the following time covariates will be added as future covariates:
    * The month
    * The day of the year
    * The hour
    * The day of the week
    * The week of the year
    * Whether its a holiday or not

* ```convert_to_local_tz``` (type: bool, default: true), whether to convert to local time. If we have a multiple time series file, ID column is considered as the country to transform each time series' time to. If this is not a country code, then country argument is used.

* ```min_non_nan_interval``` (type: int, default: 24), If after imputation there exist continuous intervals of non nan values that are smaller than min_non_nan_interval time steps, these intervals are all replaced by nan values

* ```country``` (type: str, default: PT), the country code this dataset belongs to. Used to obtain holidays in case of single time series, or if id is not a valid country in case of multiple time series. Holidays are used in the imputation method, and to produce time covariates.

* ```std_dev``` (type: float, default: 4.5), argument of the outlier detection method. It is the number to be multiplied with the standard deviation of each 1 month period of the dataframe. The result is then used as a cut-off value.

* ```max_thr``` (type: int, default: -1), argument of the imputation method. If there is a consecutive subseries of NaNs longer than max_thr, then it is not imputed and returned with NaN values. If it is -1, every value will be imputed regardless of how long the consecutive subseries of NaNs it belongs to is.

* ```a``` (type: float, default: 0.3), argument of the imputation method.
It is the weight that shows how quickly simple interpolation's weight decreases as the distance to the nearest non NaN value increases. For more information see the section about our imputation method above.

* ```wncutoff``` (type: float, default: 0.000694), argument of the imputation method. Historical data will only take into account dates that have at most wncutoff distance from the current null value's WN (Week Number). 

* ```ycutoff``` (type: int, default: 3), argument of the imputation method. Historical data will only take into account dates that have at most ycutoff distance from the current null value's year.

* ```ydcutoff``` (type: int, default: 30), argument of the imputation method. Historical data will only take into account dates that have at most ydcutoff distance from the current null value's yearday.

* ```imputation_method``` (type: str, default: "linear"), selects the imputation method to use. Available choices are 'linear', 'time', 'pad', 'nearest', 'polynomial', 'spline', 'peppanen', 'krogh', 'piecewise_polynomial', 'pchip', 'akima', 'cubicspline', and 'none'.

* ```order (type: int, default: 1)```, sets the order of the method. This is applicable only to polynomial and spline imputation methods.

* ```rmv_outliers``` (type: bool, default: true), whether to remove outliers or not

* ```resampling_agg_method```(type: str, default: averaging), Method to use for resampling. Choice between averaging, summation and downsampling

## Training and validation

After the pre-processing stage, the data is scaled using min-max scaling, and is split into training, validation, and testing data sets. Then, the training of the model begins using only the training data set. The currently supported models are N-BEATS , Transformer, NHiTS, temporal convolutional networks, (block) recurrent neural networks, temporal fusion transformers, LightGBM, ARIMA, random forest, and seasonal naive. The latter can serve as an effective baseline depending on the seasonality of the time series.

 Hyperparameter optimization can be also triggered using the Optuna library. DeepTSF supports both exhaustive and Tree-Structured Parzen Estimator-based (TPE-based) hyperparameter search. The first method tests all possible combinations of the tested hyperparameters, while the second one uses probabilistic methods to explore the combinations that result to optimal values of the user-defined loss function. Ultimately, a method based on functional analysis of variance (fANOVA) and random forests, is used to calculate the importance of each hyperparameter during optimization. It is important to note that all trials of optuna are saved locally. So, if the run of the tool is interrupted, the pipeline can be restarted with the same parameters, and optuna will resume from the last successful trial. 

### Providing the model's hyperparameters to DeepTSF

The user can provide hyperparameters for the model they want to train using the config parameter "hyperparams_entrypoint". The parameters of the model must be provided in a json
format as shown below:
    
    hyperparams_entrypoint:
        parameter1: value1
        parameter2: value2
        ...

Where parameter and value are each model's hyperparameter, and its desired value respectively. All model parameters not specified by the user take their default values according to Darts argument specifications.

In case the user wishes to perform hypeparameter tuning, the parameters that have to be tested must have their values in a list format as follows:
* Format ["range", start, end, step]: a list of hyperparameter values is considered ranging from value "start" till "end" with the step being defined by the last value of the list. 
* Format ["list", value_1, ..., value_n]: All the listed parameters (\{value_1, ..., value_n\}) are considered in the grid. 

```
hyperparams_entrypoint:
    parameter_not_to_be_tested: value1
    parameter_range:  ["range", start, end, step]
    parameter_list: ["list", value_1, ..., value_n]
    ...
 ```
A more specific example of this case is the following:

<figure id="fig:hyperparams">
<div class="sourceCode" id="cb1" data-fontsize="\footnotesize"
data-linenos="False" data-frame="lines" data-framesep="2mm"><pre
class="sourceCode yaml"><code class="sourceCode yaml"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a><span class="fu">hyperparams_entrypoint</span><span class="kw">:</span></span>
<span id="cb1-2"><a href="#cb1-2" aria-hidden="true" tabindex="-1"></a><span class="at">    </span><span class="fu">input_chunk_length</span><span class="kw">:</span><span class="at"> </span><span class="kw">[</span><span class="st">&quot;range&quot;</span><span class="kw">,</span><span class="at"> </span><span class="dv">48</span><span class="kw">,</span><span class="at"> </span><span class="dv">240</span><span class="kw">,</span><span class="at"> </span><span class="dv">24</span><span class="kw">]</span></span>
<span id="cb1-3"><a href="#cb1-3" aria-hidden="true" tabindex="-1"></a><span class="at">    </span><span class="fu">output_chunk_length</span><span class="kw">:</span><span class="at"> </span><span class="dv">24</span></span>
<span id="cb1-4"><a href="#cb1-4" aria-hidden="true" tabindex="-1"></a><span class="at">    </span><span class="fu">num_stacks</span><span class="kw">:</span><span class="at"> </span><span class="kw">[</span><span class="st">&quot;range&quot;</span><span class="kw">,</span><span class="at"> </span><span class="dv">1</span><span class="kw">,</span><span class="at"> </span><span class="dv">10</span><span class="kw">,</span><span class="at"> </span><span class="dv">1</span><span class="kw">]</span></span>
<span id="cb1-5"><a href="#cb1-5" aria-hidden="true" tabindex="-1"></a><span class="at">    </span><span class="fu">num_blocks</span><span class="kw">:</span><span class="at"> </span><span class="kw">[</span><span class="st">&quot;range&quot;</span><span class="kw">,</span><span class="at"> </span><span class="dv">1</span><span class="kw">,</span><span class="at"> </span><span class="dv">10</span><span class="kw">,</span><span class="at"> </span><span class="dv">1</span><span class="kw">]</span></span>
<span id="cb1-6"><a href="#cb1-6" aria-hidden="true" tabindex="-1"></a><span class="at">    </span><span class="fu">num_layers</span><span class="kw">:</span><span class="at"> </span><span class="kw">[</span><span class="st">&quot;range&quot;</span><span class="kw">,</span><span class="at"> </span><span class="dv">1</span><span class="kw">,</span><span class="at"> </span><span class="dv">5</span><span class="kw">,</span><span class="at"> </span><span class="dv">1</span><span class="kw">]</span></span>
<span id="cb1-7"><a href="#cb1-7" aria-hidden="true" tabindex="-1"></a><span class="at">    </span><span class="fu">generic_architecture</span><span class="kw">:</span><span class="at"> </span><span class="ch">True</span></span>
<span id="cb1-8"><a href="#cb1-8" aria-hidden="true" tabindex="-1"></a><span class="at">    </span><span class="fu">layer_widths</span><span class="kw">:</span><span class="at"> </span><span class="dv">64</span></span>
<span id="cb1-9"><a href="#cb1-9" aria-hidden="true" tabindex="-1"></a><span class="at">    </span><span class="fu">expansion_coefficient_dim</span><span class="kw">:</span><span class="at"> </span><span class="dv">5</span></span>
<span id="cb1-10"><a href="#cb1-10" aria-hidden="true" tabindex="-1"></a><span class="at">    </span><span class="fu">n_epochs</span><span class="kw">:</span><span class="at"> </span><span class="dv">300</span></span>
<span id="cb1-11"><a href="#cb1-11" aria-hidden="true" tabindex="-1"></a><span class="at">    </span><span class="fu">random_state</span><span class="kw">:</span><span class="at"> </span><span class="dv">0</span></span>
<span id="cb1-12"><a href="#cb1-12" aria-hidden="true" tabindex="-1"></a><span class="at">    </span><span class="fu">nr_epochs_val_period</span><span class="kw">:</span><span class="at"> </span><span class="dv">2</span></span>
<span id="cb1-13"><a href="#cb1-13" aria-hidden="true" tabindex="-1"></a><span class="at">    </span><span class="fu">batch_size</span><span class="kw">:</span><span class="at"> </span><span class="kw">[</span><span class="st">&quot;list&quot;</span><span class="kw">,</span><span class="at"> </span><span class="dv">256</span><span class="kw">,</span><span class="at"> </span><span class="dv">512</span><span class="kw">,</span><span class="at"> </span><span class="dv">1024</span><span class="kw">,</span><span class="at"> </span><span class="dv">1280</span><span class="kw">,</span><span class="at"> </span><span class="dv">1536</span><span class="kw">,</span><span class="at"> </span><span class="dv">2048</span><span class="kw">]</span></span></code></pre></div>
</figure>

Finally, the user can set whether to scale or not the data by including the hyperparameter
```
scale: ["list", "True", "False"]
``` 
### Parameters of the pipeline

* ```darts_model``` (type: str, default: None, mandatory), the base architecture of the model to be trained. The possible options are:
    * NBEATS
    * NHiTS
    * Transformer
    * RNN
    * TCN
    * BlockRNN
    * TFT
    * LightGBM
    * RandomForest
    * Naive
    * ARIMA

* ```hyperparams_entrypoint``` (type: dict, default: {"insert key": "insert value"}
, mandatory), the dictionary containing the desired hyperparameters for the selected model. More info for the required format above.

* ```cut_date_val``` (type: str, default: None, mandatory), the validation set start date (if cut_date_val=YYYYMMDD, then the validation set starts at YYYY-MM-DD 00:00:00). All values before that will be the training series. Format: str, 'YYYYMMDD'

* ```cut_date_test``` (type: str, default: None, mandatory), the test set start date (if cut_date_test=YYYYMMDD, then the test set starts at YYYY-MM-DD 00:00:00). Values between that (non inclusive) and cut_date_val (inclusive) will be the validation series. If cut_date_test = cut_date_val, then the test and validation sets will be the same (from cut_date_test to test_end_date, both inclusive). Format: str, 'YYYYMMDD'

* ```test_end_date``` (type: str, default: None), the test set ending date (if test_end_date=YYYYMMDD, then the test set ends at the last datetime of YYYY-MM-DD). Values between that and cut_date_test (both inclusive) will be the testing series. All values after that will be ignored. If None, all the timeseries from cut_date_test will be the test set. Format: str, 'YYYYMMDD'

* ```device``` (type: str, default: gpu), whether to run the pipeline on the gpu, or just use the cpu. 

* ```retrain``` (type: bool, default: false), whether to retrain model during backtesting.

* ```ignore_previous_runs``` (type: bool, default: true), whether to ignore previous step runs while running the pipeline. If true, all stages of the pipeline will be run again. If false, and there are mlflow runs with exactly the same parameters saved on the tracking server, the pipeline will use these results instead of executing the run again.  

* ```scale``` (type: bool, default: true), whether to scale the target series

* ```scale_covs``` (type: bool, default: true), whether to scale the covariates

* ```n_trials``` (type: int, default: 100), how many trials hyperparameter optimization will run. If we run a simple grid search, this might be bigger than the possible number of parameter combinations to be tested. In this case, DeepTSF will only run the maximum possible number of combinations.

* ```opt_test``` (type: bool, default: false), whether we are running hyperparameter optimization or not.

* ```num_workers``` (type: int, default: 4), number of threads that will be used by pytorch

* ```loss_function``` (type: str, default: mape), loss function to use as objective function for optuna. Possible options are:
    - mape
    - smape
    - mase 
    - mae
    - rmse
    - nrmse_min_max
    - nrmse_mean

* ```grid_search``` (type: bool, default: false), whether to run an exhaustive grid search (if true) or use the tpe method in optuna.

* ```pv_ensemble``` (type: bool, default: false), determines whether to subtract PV production forecasts from the training series and add it again during testing or not. Only applicable to time series of UC6. 

## Evaluation and explanation

Evaluation is performed through backtesting on the testing data set. Specifically, for each time series given to the function, it consecutively forecasts time series blocks of length equal to the forecast horizon of the model from the beginning until the end of the test set. This operation takes place by default with a stride equal to forecast horizon but can be changed by the user. 

Then, evaluation metrics are calculated using the resulting forecasted time series. The evaluation metrics that are supported are: mean absolute error (MAE), root mean squared error (RMSE), min-max and mean normalized mean squared error (NRMSE), mean absolute percentage error (MAPE), standardized mean absolute percentage error (sMAPE), and mean absolute scaled error (MASE). In the case of multiple time series, it is possible for all evaluation sub-series to be tested leading to an average value for each one of the metrics. In this case, DeepTSF stores the results for all time series. The evaluation results of each time series is stored in mlflow, along with an interactive diagram showing the prediction of each component of the target series, along with the ground truth values.

<figure id="fig:plot_final_graph">
<img src="https://github.com/epu-ntua/DeepTSF/blob/master/deeptsf_backend/docs/figures/plot_final_graph.png" style="width:15cm" />
</figure>

Additionally, it is possible to analyze the output of ML and DL models using SHapley Additive exPlanations. Each SHAP coefficient indicates how much the output of the model changes, given the current value of the corresponding feature. In DeepTSF's implementation, the lags after the start of each sample are considered as the features of each model. Following that, a beeswarm plot is produced. In addition, a minimal bar graph is produced showing the average of the absolute value of the SHAP coefficients for each attribute. Finally, three force plot charts are produced, showing the exact value of its SHAP coefficients for a random sample. The above mentioned artifacts are accessible through the MLflow tracking UI.

### Parameters of the pipeline

* ```forecast_horizon``` (type: int, default: -1, mandatory) the number of timesteps that the model being evaluated is going to predict in each step of backtesting.

* ```stride``` (type: int, default: -1), the number of time steps between two consecutive steps of backtesting. If it is -1, then stride = forecast_horizon

* ```shap_data_size``` (type: int, default: 100), The size of shap dataset in samples. The SHAP coefficients are going to be computed for this number of random samples of the test dataset. 

* ```analyze_with_shap``` (type: bool, default: false), whether to do SHAP analysis on the model.

* ```eval_series``` (type: str, default: None, mandatory if multiple=True, and evaluate_all_ts=False), on which timeseries to run the backtesting. Only for multiple timeseries. 

* ```eval_method``` (type: str, default: ts_ID, only possible options are ts_ID and ID), what ID type is specified in eval_series: if ts_ID is specified, then we look at Timeseries ID column. Else, we look at ID column. In this case, all components of the timeseries that has the component with eval_series ID are used in the evaluation step. 

* ```evaluate_all_ts``` (type: bool, default: false), whether to validate the models for all timeseries, and return the mean of their metrics as a result. Only applicable for multiple time series. In this case, a file is produced (evaluation_results_all_ts) showing detailed results for all metrics and timeseries.  

* ```shap_input_length``` (type: int, default: -1), The length of each sample of the dataset used during SHAP analysis. Is taken into account only if not evaluating a model with input_chunk_length as one of its parameters. In the latter case, shap_input_length=input_chunk_length

* ```ts_used_id``` (type: str, default: None), if not None, only time series with this id will be used for training and evaluation. Applicable only on multiple time series files

* ```m_mase``` (type: int, default: 1), the forecast horizon of the naive method used in MASE metric

* ```num_samples``` (type: int, default: 1), number of samples to use for evaluating/validating a probabilistic model's output
