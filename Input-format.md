## Time series format 

The format of the csv files DeepTSF can accept depends on the nature of the problem it is trying to solve. More specifically, in case of a single time series file, its format is:

|Datetime | Value|
|- | -| 
|2015-04-09 00:00:00 | 7893 |
|2015-04-09 01:00:00 | 8023 |
|2015-04-09 02:00:00 | 8572 |
|... |... | 

In this table, the Datetime column simply stores the dates and times of each observation, and the Value column stores the value that has been observed.

If the user is solving a multiple and/or multivariate time series problem, then we support 2 file formats: long and short. The file formats (along with example values) are shown below:


For long format:
|Index |Datetime            | ID | Timeseries ID | Value |
|-|-|-|-|-|
|0     |2015-04-09 00:00:00 | PT | PT            | 5248  |
|1     |2015-04-09 00:00:00 | ES | ES            | 25497 |
|... | ... | ...  | ... | ... |

For short format:
|Index | Date | ID | Timeseries ID | 00:00:00 | ... |
|-|-|-|-|-|-|
0  | 2015-04-09  | PT  | PT | 5248 | ... |
1  | 2015-04-09  | ES  | ES | 25497 | ...|
... | ... | ...  | ... | ... | ...

The columns that can be present in the short format csv have the following meaning:
* Index: Simply a monotonic integer range
* Date: The Date each row is referring to
* ID: Each ID corresponds to a component of a time series in the file. 
              This ID must be unique for each time series component in the file.
* Timeseries ID (Optional): Timeseries ID column is not compulsory and shows the 
              time series to which each component belongs. If Timeseries ID is not present, it is 
              assumed that each component represents one separate series (the column is set to ID).
* Time columns: Columns that store the Value of each component.

The columns that can be present in the long format csv have the following meaning:
* Index: Simply a monotonic integer range
* Datetime: The Datetime each value is referring to
* ID: Each ID corresponds to a component of a time series in the file. 
              This ID must be unique for each time series component in the file.
* Timeseries ID (Optional): Timeseries ID column is not compulsory, and shows the 
              time series to which each component belongs. If Timeseries ID is not present, it is 
              assumed that each component represents one separate series (the column is set to ID).
* Value: The value of this component in a particular Datetime.

The following example files (for the main time series tested by DeepTSF - covariates are explained further bellow) are provided in the folder example_datasets:


* [single_sample_series.csv](https://github.com/epu-ntua/DeepTSF/blob/master/deeptsf_backend/docs/example_files/single_sample_series.csv) is a single time series
* [single_sample_series.csv](https://github.com/epu-ntua/DeepTSF/blob/master/deeptsf_backend/docs/example_files/single_sample_series.csv) is a single time series.

* [multiple_sample_series_long.csv](https://github.com/epu-ntua/DeepTSF/blob/master/deeptsf_backend/docs/example_files/multiple_sample_series_long.csv) and [multiple_sample_series_short.csv](https://github.com/epu-ntua/DeepTSF/blob/master/deeptsf_backend/docs/example_files/multiple_sample_series_short.csv) contain the same multiple time series in both accepted formats.

* [multivariate_sample_series_long.csv](https://github.com/epu-ntua/DeepTSF/blob/master/deeptsf_backend/docs/example_files/multivariate_sample_series_long.csv) and [multivariate_sample_series_short.csv](https://github.com/epu-ntua/DeepTSF/blob/master/deeptsf_backend/docs/example_files/multivariate_sample_series_short.csv) contain the same multivariate time series in both accepted formats.

* [multiple_and_multivariate_sample_series_long.csv](https://github.com/epu-ntua/DeepTSF/blob/master/deeptsf_backend/docs/example_files/multiple_and_multivariate_sample_series_long.csv) and [multiple_and_multivariate_sample_series_short.csv](https://github.com/epu-ntua/DeepTSF/blob/master/deeptsf_backend/docs/example_files/multiple_and_multivariate_sample_series_short.csv) contain multiple and multivariate time series in both accepted formats.


Also we have [Italy.csv](https://github.com/epu-ntua/DeepTSF/blob/master/deeptsf_backend/uc2/user_datasets/Italy.csv), which is a csv file of the energy consumption of Italy


## Time series file validation checks 

The checks that are performed when validating a file are the following:

Checks for non-multiple timeseries (single timeseries):
* The dataframe cannot be empty or have just one row (that would make it impossible to infer frequency).
* The 'Datetime' column must be used as the index.
* If the timeseries is the main dataset, 'Load' must be the only other column in the dataframe.
* If the timeseries is a covariate timeseries, there must be only one column in the dataframe named arbitrarily.
* The 'Datetime' index must have the correct format ('YYYY-MM-DD HH:MM:SS' or 'YYYY-MM-DD', all indeces must have the same format) and be of type pd.Timestamp.
* The 'Value' column must be of type float.
* There should be no duplicate dates in the index.
* All dates must be sorted in chronological order.

Checks for multiple timeseries:
* The dataframe cannot be empty
* Timeseries ID column is set equal to ID if it doesn't exist
* The dataframe index must be of integer type and an increasing sequence starting from 0 with no missing values.
* Only the permitted column names exist in the dataframe:
    * For the short format, 'Date', 'ID', (optionally 'Timeseries ID') must exist in any order, and the rest should 
        be time columns (they must have names convertible to pd.Timestamp. They are not checked for chronological order.)
    * For the long format, 'Datetime', 'ID', 'Timeseries ID', 'Value' must exist in any order.
    If the columns are not in the order presented above, the will be internally converted in the correct order. Time columns will
    be left as is.
* The 'Date' or 'Datetime' column must have the correct format
    * For the long format 'YYYY-MM-DD HH:MM:SS' or 'YYYY-MM-DD', all indices must have the same format and be convertible to type pd.Timestamp.
    * For the short format only 'YYYY-MM-DD' is allowed
* All columns must have the correct types or be able to be converted to them ('datetime64[ns]' for date columns, str for ID columns, and float for value and time columns).
    Specifically for ID columns, if the have any numerical value that is not strictly an integer, an error will be raised. 
* Then, the following checks are performed for each timeseries component individually:
    * There should be no duplicate dates.
    * All dates must be sorted in chronological order.
    * Every component must have at least 2 samples, for its frequency to be able to be inferred 
* All components must have the same resolution.
* All timeseries in the dataframe must have the same number of components.


## Covariate series format
In this section we are going to go into more detail about the format of the covariates that can be 
provided to DeepTSF. 

More specifically, darts has a limitation that the number of covariate
time series (past or future, if present) must be equal to the number of time series fed to the model.
So, for example, if the user wishes to train a model with 5 time series (the number of components
of each time series is irrelevant), then both the past and the future covariates must either not be used
at all or be 5. The number of components of each time series used in the covariates can be anything the user
wishes. The format that DeepTSF accepts is the same as for multiple time series (both long and short). 

If the covariate time series provided by the user is one with a single component, then the user has the option to provide
that in the single time series file format, and then DeepTSF will use this as a covariate for all the main time series provided by
the user to follow the limitation of the above paragraph. In this case, the main time series can be in any format (multiple or single), and the number of time series given to the model can be anything the user wants.

If the user chooses, time covariates can be added internally. Those are considered as future covariates, and they are added
at the end of each covariate time series provided by the user as extra components. They are computed by taking into account 
each time series' calendar. If the user does not provide extra future covariates, then the time covariates that are produced are multiple time series (the same number as the main time series).

Example files are provided for future covariates in the folder example_datasets. For past covariates, the format is the same:
* future_covs_single_long.csv and future_covs_single_short.csv contain future covariates suitable for a single (with one or many components) time series
* future_covs_multiple_long.csv and future_covs_multiple_short.csv contain future covariates suitable for a problem with 2 timeseries (for multiple_and_multivariate_sample_series.csv).
