A serving API endpoint is provided for model inference. This endpoint can be used for inference of any model after its pipeline run is complete. This endpoint's specification is analyzed below:

## Endpoint Overview

- **URL:** `/serving/get_result`
- **Method:** `POST`
- **Tags:** Model Serving

**Description:**  
This endpoint serves predictions using an MLflow PyFunc model. It accepts a JSON payload containing model run details, time series data, and optional covariates. The endpoint processes the input data, performs datetime conversions, invokes the prediction function, and returns the forecast as a JSON response.

---

## Request Model: ForecastRequest

The endpoint expects a JSON body conforming to the structure defined by the `ForecastRequest` model. Below are the details for each field:

- **run_id** (`str`):  
  The MLflow run id of the training stage of the model. It is used to retrieve the path to the PyFunc model.

- **timesteps_ahead** (`int`):  
  Number of time steps to predict ahead.

- **multiple_file_type** (`Optional[bool]`, default: `False`):  
  Whether the input inference dataset is of multiple series file format. Does not refer to covariates, if any present.

- **weather_covariates** (`Optional[bool]`, default: `False`):  
  Flag to specify if automatic weather covariates are required to be used in the forecast by the model. Experimental feature

- **resolution** (`Optional[str]`, default: `"1h"`):  
  Time resolution for the time series and covariate data.

- **ts_id_pred** (`Optional[str]`, default: `"None"`):  
  Time series id of the series of the input to be used as history for prediction. This field is required if `multiple_file_type` is `True`.

- **series** (`Optional[Dict]`):  
  JSON object containing the series data. If provided, this is converted to a Pandas DataFrame. Its format is similar to that of the series_csv files that DeepTSF can accept, and depends on the value of the `multiple_file_type` flag:

  - **If `multiple_file_type` is `False`:**  
    The `series` object should have a single key `"Value"` with a nested dictionary mapping datetime strings to numerical values.  
    **Example:**
    ```json
    "series": {
      "Value": {
        "2015-04-09 23:00:00": 30400.0,
        "2015-04-10 00:00:00": 27148.0,
        "2015-04-10 01:00:00": 25257.0,
        "2015-04-10 02:00:00": 24309.0
      }
    }
    ```

  - **If `multiple_file_type` is `True`:**  
    The `series` object should represent a multiple time series file. The exact structure of this object depends on the format chosen. If the format is long, this objects is structured with the following keys: `"Datetime"`, `"Value"`, `"ID"`, and `"Timeseries ID"`.  
    Each key maps to a dictionary with string indices representing row numbers.  
    **Example:**
    ```json
    "series": {
      "Datetime": {
        "0": "2015-04-09 23:00:00",
        "1": "2015-04-10 00:00:00",
        "2": "2015-04-10 01:00:00",
        "3": "2015-04-10 02:00:00"
      },
      "Value": {
        "0": 10797.0,
        "1": 10141.0,
        "2": 9462.0,
        "3": 0
      },
      "ID": {
        "0": "BE",
        "1": "BE",
        "2": "BE",
        "3": "BE"
      },
      "Timeseries ID": {
        "0": 0,
        "1": 0,
        "2": 0
      }
    }
    ```
Similar json format is supported if format=long, for more info see the long file type format.

- **series_uri** (`Optional[str]`):  
  Minio URI for the time series data if theseries data is not directly provided using the previous field. In this case the file format must be the same as indicated by the `format` and `multiple_file_type` fields. 

- **past_covariates** (`Optional[Dict]`):  
  JSON object for past covariate data. If provided, it is also converted to a Pandas DataFrame. It must follow the multiple_file_type format described for the series field. Also, it must be provided if and only if the model was trained using past covariates

- **past_covariates_uri** (`Optional[str]`):  
  Minio URI for the past covariates data if the previous field is None. 

- **future_covariates** (`Optional[Dict]`):  
  JSON object for future covariate data. If provided, it is converted to a Pandas DataFrame. It must follow the multiple_file_type format described for the series field. Also, it must be provided if and only if the model was trained using future covariates

- **future_covariates_uri** (`Optional[str]`):  
  Minio URI for the future covariates data if the previous field is None. 

- **roll_size** (`Optional[int]`, default: `24`):  
  Specifies the rolling window size used during prediction.

- **batch_size** (`Optional[int]`, default: `16`):  
  Batch size for processing predictions.

- **format** (`Optional[str]`, default: `"long"`):  
  Format of the input data. Supported values are `"long"` and `"short"`, which affect datetime parsing. This applies to all fields of series, past and future covariates, both for files (uris) and json objects. 

### Example JSON Request using Italy.csv file

```json
{
    "run_id": "da15d4065247468ab8107b8382d00832",
    "timesteps_ahead": 24,
    "series_uri": null,
    "multiple_file_type": false,
    "weather_covariates": false,
    "resolution": "1h",
    "ts_id_pred": "1",
    "series": {
        "Value": {
            "2015-04-09 23:00:00": 30400.0,
            "2015-04-10 00:00:00": 27148.0,
            "2015-04-10 01:00:00": 25257.0,
            "2015-04-10 02:00:00": 24309.0,
            "2015-04-10 03:00:00": 23802.0,
            "2015-04-10 04:00:00": 24146.0,
            "2015-04-10 05:00:00": 25654.0,
            "2015-04-10 06:00:00": 29802.0,
            "2015-04-10 07:00:00": 35116.0,
            "2015-04-10 08:00:00": 39439.0,
            "2015-04-10 09:00:00": 40609.0,
            "2015-04-10 10:00:00": 39957.0,
            "2015-04-10 11:00:00": 39389.0,
            "2015-04-10 12:00:00": 36787.0,
            "2015-04-10 13:00:00": 36425.0,
            "2015-04-10 14:00:00": 37056.0
        }
    },
    "past_covariates": null,
    "past_covariates_uri": null,
    "future_covariates": null,
    "future_covariates_uri": null,
    "roll_size": null,
    "batch_size": null,
    "format": "long"
}
```

## Response

### Successful Response

**Content:**  
A JSON object where each key is a timestamp and each value is the prediction.

**Example Successful Response:**

```json
{
  "2025-03-10 00:00:00": 110,
  "2025-03-10 01:00:00": 115,
  "2025-03-10 02:00:00": 120
}
```

### Error Response
If an error occurs (e.g., during model loading or prediction), the endpoint returns an error with the following structure:

```
HTTP Status Code: 415 Unsupported Media Type
```

**Content Example:**

```json
{
  "detail": "There was an error in inference of series: <error message>"
}
```
