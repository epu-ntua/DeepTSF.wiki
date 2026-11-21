# Time series foundation models
The Foundation Models page lets users conduct forecasts with an pre-trained model without starting a training run. Nothing is written to MLflow, so no experiment or artifact is produced. Users start by picking a model from the model menu (only Chronos 2 is supported for now), and setting how many timesteps ahead they want predicted. The horizon is counted at the resolution of the series, so 24 on hourly data means one day ahead. Then, users upload their target series as a csv file in the standard DeepTSF single time series format, meaning a Datetime column followed by a Value column, in chronological order and with no duplicate datetimes or Nan values. Once the file is read, the page confirms how many rows it found and the period they cover. Past covariates and future covariates are optional. Past covariates must span the same period as the target, while future covariates must cover only the forecast horizon, with exactly as many rows per series as the timesteps ahead, starting right after the target series ends.

The advanced parameters section is optional. Batch size sets how many series are sent to the model at once, quantile levels set the probabilistic bounds returned by the model as comma separated values between 0 and 1, and the cross learning checkbox lets the model use information from all uploaded series together. When users are ready, they can press Make Predictions. The Forecasted Time Series chart then shows them actual values in red next to the forecast in blue, and the History points to display field controls how much of the past is drawn. Finally, the Download forecast button saves the predicted values as a csv file.

For more detailed information about the permitted file formats, visit the [input format](https://github.com/epu-ntua/DeepTSF/wiki/Input-format#foundation-models-time-series-format) page. 

<img width="2936" alt="Foundation Models page" src="https://github.com/user-attachments/assets/3d464166-8fc0-447c-955a-ed4e6d237471" title="Foundation Models page" />

## Chronos-2 model

### Authentication

Chronos-2 runs in all three deployments of DeepTSF and uses one static API token, sent as a bearer token. In the [local deployment](https://github.com/epu-ntua/DeepTSF#set-up-locally-using-docker) the token is optional and off by default: set `CHRONOS_API_TOKEN` in `.env` to turn it on. In the Keycloak deployment and on the [AI on Demand Platform](https://chronos2-inference-server.aiodp.ai/docs), it is required.

```
Authorization: Bearer <API_TOKEN>
```

| Endpoint | Auth |
| --- | --- |
| `POST /forecast` (JSON) | `Authorization: Bearer <API_TOKEN>` |
| `POST /forecast_file` (DeepTSF-format CSV upload) | `Authorization: Bearer <API_TOKEN>` |
| `GET /health` | None (always public, used by the Kubernetes probes) |
| `GET /docs` (Swagger UI) | None to open. Click **Authorize** and paste the token to try the endpoints. |

The examples below use `$BASE_URL` and `$API_TOKEN` to refer to a deployment of Chronos-2 with authentication.

### Status codes (both `/forecast` and `/forecast_file`)

| Code | Meaning |
| --- | --- |
| 200 | Forecast returned |
| 400 | `series` empty, or all its series empty (`/forecast`) |
| 401 | Missing or wrong API token |
| 415 | Input file failed DeepTSF validation, or contains NaN (`/forecast_file`) |
| 422 | Request doesn't match the schema (missing field, `timesteps_ahead <= 0`, non-numeric `quantile_levels`) |
| 500 | Chronos-2 prediction failed, including bad future covariates and `quantile_levels` outside 0–1. `detail` holds `error`, `exception` and `message`. |

Example 500 for bad future covariates:
```json
{"detail": {"error": "Prediction failed", "exception": "ValueError",
            "message": "future_df cannot contain columns not present in df. Extra columns: ['temperature']"}}
```

### Endpoint: POST /forecast

**Auth:** `Authorization: Bearer <API_TOKEN>` (see [Authentication](#authentication)).

Generates forecasts for one or more time series, optionally conditioned on covariates.

#### Request body schema
| Field               | Type         | Required |           Default | Notes |
| ------------------- | ------------ | -------: | ----------------: | ----- |
| `timesteps_ahead`   | int          |        ✅ |                 — | Forecast horizon (must be `> 0`). |
| `series`            | object       |        ✅ |                 — | The target series. Format: **series_id → {timestamp → value}**. |
| `past_covariates`   | object       |        ❌ |            `null` | The past covariates. Format: **cov_name → {timestamp → value}**. Left-joined into the context by timestamp, for all series. |
| `future_covariates` | object       |        ❌ |            `null` | The future covariates. Format: **cov_name → {timestamp → value}**. |
| `batch_size`        | int          |        ❌ |               `1` | Batch size of Chronos-2 `predict_df`. |
| `cross_learning`    | bool         |        ❌ |           `false` | Enables cross-learning across series (see [Chronos-2 option](https://github.com/amazon-science/chronos-forecasting/blob/main/notebooks/chronos-2-quickstart.ipynb)). |
| `quantile_levels`   | array[float] |        ❌ | `[0.1, 0.5, 0.9]` | Quantiles to return (values between 0 and 1). |

The resolution is inferred from the timestamps.

#### Series format

`series` is a dictionary. Each key is a series identifier, and each value is a timestamp→float map:
```json
"series": {
  "series_a": {
    "2015-04-09 23:00:00": 30400.0,
    "2015-04-10 00:00:00": 30510.0
  },
  "series_b": {
    "2015-04-09 23:00:00": 1200.0,
    "2015-04-10 00:00:00": 1210.0
  }
}
```

Timestamps are parsed with `pandas.to_datetime(...)`, so any standard timestamp string that pandas can process is accepted. A series with an empty map is skipped.

#### Covariates format
##### Past covariates

Past covariates are merged into the context by timestamp. They are shared across all series at a given timestamp.
```json
"past_covariates": {
  "temperature": {
    "2015-04-09 23:00:00": 18.2,
    "2015-04-10 00:00:00": 17.9
  },
  "holiday_flag": {
    "2015-04-09 23:00:00": 0,
    "2015-04-10 00:00:00": 0
  }
}
```
Give a value for every timestamp in `series`. The merge is a left join, so a missing timestamp becomes NaN. Unlike `/forecast_file`, this endpoint doesn't reject NaN.

##### Future covariates

Future covariates are used to build `future_df`, which is copied to every series id.

```json
"future_covariates": {
  "temperature": {
    "2015-04-10 01:00:00": 17.6,
    "2015-04-10 02:00:00": 17.1
  }
}
```
Chronos-2 rejects the request with a 500 unless both of these hold:
- **Every future covariate also appears in `past_covariates`**, with its historical values. Otherwise the error is `future_df cannot contain columns not present in df`.
- **Each future covariate has exactly `timesteps_ahead` timestamps**, starting one step after the last `series` timestamp. Otherwise the error is `future_df must contain prediction_length=N rows per item`.

#### Example request

```bash
curl -X POST "$BASE_URL/forecast" \
  -H "Authorization: Bearer $API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "timesteps_ahead": 3,
    "series": {
      "load_gr": {
        "2025-01-01 00:00:00": 5200.0,
        "2025-01-01 01:00:00": 5100.0,
        "2025-01-01 02:00:00": 5050.0
      },
      "load_it": {
        "2025-01-01 00:00:00": 6100.0,
        "2025-01-01 01:00:00": 6200.0,
        "2025-01-01 02:00:00": 6150.0
      }
    },
    "past_covariates": {
      "temperature": {
        "2025-01-01 00:00:00": 12.3,
        "2025-01-01 01:00:00": 12.1,
        "2025-01-01 02:00:00": 11.8
      }
    },
    "future_covariates": {
      "temperature": {
        "2025-01-01 03:00:00": 11.6,
        "2025-01-01 04:00:00": 11.5,
        "2025-01-01 05:00:00": 11.4
      }
    },
    "quantile_levels": [0.1, 0.5, 0.9],
    "batch_size": 2,
    "cross_learning": false
  }'
```
#### Response schema

```json
{
  "predictions": [
    { "id": "load_gr", "timestamp": "2025-01-01T03:00:00", "target_name": "target",
      "predictions": 5032.1, "0.1": 4950.3, "0.5": 5032.1, "0.9": 5120.8 }
  ]
}
```

`predictions` is a list of rows from `Chronos2Pipeline.predict_df(...)`, serialized with `pred_df.to_dict(orient="records")`. There is one row per series and timestamp. Each row has the point forecast (`predictions`, equal to the 0.5 quantile) and one column per requested quantile. Timestamps are ISO format (`YYYY-MM-DDTHH:MM:SS`). `/forecast_file` uses `YYYY-MM-DD HH:MM:SS` instead.


### Endpoint: POST /forecast_file (DeepTSF-format CSV upload)

**Auth:** `Authorization: Bearer <API_TOKEN>` (see [Authentication](#authentication)).

This endpoint forecasts like `/forecast`, but takes **DeepTSF-format CSV files** instead of JSON. Each file goes through the **same checks DeepTSF runs**. If a check fails, the endpoint returns **HTTP 415** with DeepTSF's error message. Valid data is passed to Chronos-2 exactly as in `/forecast`.

This is a `multipart/form-data` request.

#### Files
| Field                   | Required | Notes |
| ----------------------- | :------: | ----- |
| `series_file`           |    ✅    | The target series. **Exactly ONE series**, in DeepTSF **single-series** format (see below). |
| `past_covariates_file`  |    ❌    | Past covariates. **Single-series**, or **multiple-series with a single `Timeseries ID`** (see below). |
| `future_covariates_file`|    ❌    | Future covariates. Same rules as past covariates. |

> **Covariates are shared across the single target series.** A multiple-series covariate file must therefore use **one static `Timeseries ID`**, with each `ID` being a covariate name. This is the layout of DeepTSF's `future_covs_single_long.csv`. Each `ID` becomes one covariate column. A covariate file with more than one `Timeseries ID` is rejected with **415**.
>
> **NaN or missing values are rejected** with 415, in the target and in the covariates, so Chronos never gets gaps.
>
> The same Chronos-2 rules as `/forecast` apply. **A future covariates file needs a matching past covariates file** with the same covariate names. Future covariates must also cover exactly `timesteps_ahead` steps after the series ends. Otherwise the request fails with 500.

#### Form fields
| Field                        | Type   | Default         | Notes |
| ---------------------------- | ------ | --------------- | ----- |
| `timesteps_ahead`            | int    | —               | Forecast horizon (`> 0`). Required. |
| `past_covariates_multiple`   | bool   | `false`         | Set `true` if the past covariates file is a multiple-series file. |
| `future_covariates_multiple` | bool   | `false`         | Set `true` if the future covariates file is a multiple-series file. |
| `past_covariates_format`     | str    | `long`          | `long` or `short` (only relevant for a multiple-series file). |
| `future_covariates_format`   | str    | `long`          | `long` or `short` (only relevant for a multiple-series file). |
| `batch_size`                 | int    | `1`             | Chronos-2 `predict_df` batch size. |
| `cross_learning`             | bool   | `false`         | Enable cross-learning across series. |
| `quantile_levels`            | str    | `0.1,0.5,0.9`   | **Comma-separated** floats between 0 and 1. |

#### File formats (per DeepTSF)

**Single-series** format is used for the target `series_file`, and optionally for covariates. The target's value column must be named `Value`. A covariate's single value column can have any name; that name is the covariate's name:
```
Datetime,Value
2015-04-09 00:00:00,5248
2015-04-09 01:00:00,5109
```

**Multiple-series** format is for covariates only. In long format it has **one static `Timeseries ID`**, and each `ID` is a covariate name that becomes one covariate column:
```
Index,Datetime,ID,Timeseries ID,Value
0,2015-04-09 00:00:00,month_cos,Timeseries,-0.5
1,2015-04-09 00:00:00,month_sin,Timeseries,0.866
```
The `short` format (a `Date` column plus one column per time of day) is also accepted. Files with more than one `Timeseries ID` are rejected (see above).

#### Validation

The checks are the same as DeepTSF's:
- the file is not empty and has more than one row
- the column names are correct
- datetimes are valid and use a consistent format
- `Value` can be converted to float
- there are no duplicate dates
- rows are in chronological order
- the index is a contiguous integer index (multiple-series files)
- all time series have the same number of components (multiple-series files)
- there is a single, consistent inferred resolution

This endpoint adds two rules for Chronos:
- no NaN or missing values
- covariate files must have a single `Timeseries ID`

A failing check returns:
```json
{ "detail": "There was an error validating the series file: <message>" }
```
For a covariate file, the message starts with `There was an error validating the covariates file:`.

#### Response

The response matches DeepTSF's single-series inference output, a "simple series file". That is a flat `{timestamp: value}` mapping, where the point forecast is the **0.5 median**. Chronos-2's own point forecast (`predictions`) and the per-quantile series are included too:

```json
{
  "forecast": {
    "2015-07-01 00:00:00": 30976.54,
    "2015-07-01 01:00:00": 28908.03
  },
  "predictions": {
    "2015-07-01 00:00:00": 30976.54,
    "2015-07-01 01:00:00": 28908.03
  },
  "quantiles": {
    "0.1": { "2015-07-01 00:00:00": 30563.40, "2015-07-01 01:00:00": 28589.99 },
    "0.5": { "2015-07-01 00:00:00": 30976.54, "2015-07-01 01:00:00": 28908.03 },
    "0.9": { "2015-07-01 00:00:00": 31421.48, "2015-07-01 01:00:00": 29311.40 }
  }
}
```

- `forecast`: the point series in DeepTSF format (the 0.5 median). If `0.5` is not among `quantile_levels`, Chronos-2's point forecast is used instead.
- `predictions`: Chronos-2's point forecast.
- `quantiles`: one `{timestamp: value}` series per requested quantile level.

#### Example request
```bash
curl -X POST "$BASE_URL/forecast_file" \
  -H "Authorization: Bearer $API_TOKEN" \
  -F "timesteps_ahead=24" \
  -F "series_file=@series.csv" \
  -F "past_covariates_file=@past_covs.csv" \
  -F "future_covariates_file=@future_covs.csv" \
  -F "future_covariates_multiple=true" \
  -F "quantile_levels=0.1,0.5,0.9"
```