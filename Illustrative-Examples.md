## Train and tune a LightGBM model using the workflow orchestration interface.

In this section, an illustrative example of the usage of the workflow
orchestrator (Dagster) within DeepTSF is provided. Dagster provides a web user interface including, among others, information regarding the defined jobs and their runs, the defined schedules, the produced assets, as well as providing the ability to configure and execute these jobs.
The steps that data scientists should follow to run the pipeline or set up scheduled executions using Dagster will be outlined. 
At first, to execute the pipeline, the user should navigate as follows:

  1.  By selecting "Jobs" tabs the user is able to see the
      defined job as well as its schedule.
  
![image](https://github.com/user-attachments/assets/413b7fad-706b-4326-893b-ee5c6a0b699a)  
    
  2.  Select the job from the list.
  
  3.  On the job’s page choose "Open Launchpad" from the dropdown menu.

![image](https://github.com/user-attachments/assets/1b0626f5-d2a7-4098-87b5-d89af2944e3b)  
  
  4.  There you can pass the appropriate configuration option and select "Launch Run".

![image](https://github.com/user-attachments/assets/1e318e8e-44c8-4699-9d67-e03e38bf9833)

The config file we are going to pass is as follows:

```
resources:
  config:
    config:
      a: 0.3
      analyze_with_shap: false
      convert_to_local_tz: true
      country: IT
      cut_date_test: "20210101"
      cut_date_val: "20200101"
      darts_model: LightGBM
      database_name: rdn_load_data
      device: gpu
      eval_method: ts_ID
      eval_series: eval_series
      evaluate_all_ts: true
      experiment_name: dagster_test
      forecast_horizon: 24
      format: long
      from_database: false
      future_covs_csv: None
      future_covs_uri: None
      grid_search: true
      hyperparams_entrypoint:
        lags: ["list", 1, 2, 4, 8, 16, 24, 48, 72, 96, 120, 144, 168, 192, 216, 240]
        random_state: 0 
      trial_name: Default
      ignore_previous_runs: true
      imputation_method: linear
      loss_function: mape
      m_mase: 1
      max_thr: -1
      min_non_nan_interval: 24
      multiple: false
      n_trials: 100
      num_samples: 1
      num_workers: 4
      opt_test: true
      order: 1
      parent_run_name: dagster_test
      past_covs_csv: None
      past_covs_uri: None
      pv_ensemble: false
      resampling_agg_method: averaging
      resolution: 1h
      retrain: false
      rmv_outliers: true
      scale: true
      scale_covs: true
      series_csv: dataset-storage/Italy.csv
      series_uri: None
      shap_data_size: 2
      shap_input_length: -1
      std_dev: 4.5
      stride: -1
      test_end_date: None
      time_covs: false
      ts_used_id: None
      wncutoff: 0.000694
      ycutoff: 3
      ydcutoff: 30
      year_range: None
```

This command trains a LightGBM on the Italy.csv dataset. It also performs hyperparameter tuning on the model, using the grid specified on hyperparams_entrypoint.

We chose to perform an exhaustive search (grid_search=true), as the possible combinations that we are going to test are very few (15). The rest of the parameters of the command are explained above.  

After launching the run, we are redirected to the "Runs" tab, where we can see our current run being executed. Information about
the current stage of the pipeline being executed, the time it took for each stage to run, as well as the output of each stage
is included.

![image](https://github.com/user-attachments/assets/5ab281f7-5d3e-4125-8e1d-773dce504b4c)

Selecting any stage of the pipeline that has been already executed, or that is currently being executed, allows the user to 
look at its logs, as well as any possible errors that might occur.

![image](https://github.com/user-attachments/assets/48b839b7-5ae9-4469-908d-803db4e0c62b)

The user can also visualize the history of all runs and their logs. The can do that by 
visiting the "Runs" tab, accessible from the UI’s navigation bar, where they can preview the different runs.
    
![image](https://github.com/user-attachments/assets/4ace46cf-80ab-4bd2-8b51-4719aa82d6ed)

After we start executing the pipeline, the various stages of the pipeline start to be executed. These stages are all logged on mlflow, as illustrated in the image bellow:

![image](https://github.com/epu-ntua/DeepTSF/assets/75016524/9d47d388-51f2-46c3-b594-4c1266793519)

### Data loading (load_data)
First, the load_data stage is executed which performs all validation checks on the dataset, and uploads in on mlflow as an artifact:

![image](https://github.com/user-attachments/assets/d57e0c0f-a086-4a4d-9709-8f3dc7b5f852)

### Data pre-processing (etl)
Then, the etl stage is executed, which performs outlier detection and imputation, as well as resampling (if needed, so not here). 

![image](https://github.com/epu-ntua/DeepTSF/assets/75016524/ef44227a-f7f1-4c89-9701-6873411f4fef)

The uploaded artifacts after the execution include an interactive diagram of the imputation results:

![image](https://github.com/epu-ntua/DeepTSF/assets/75016524/109f7242-588c-475b-b81d-0fd47ef838c2)

Also, similar diagrams are included for outlier detection

![image](https://github.com/epu-ntua/DeepTSF/assets/75016524/43bf0ac4-022a-460b-b6ad-cba7a8e13115)
In this example, no outliers were found, so the diagram has no red circles. csvs that show the imputation and outlier detection performed are also produced. 

### Training and validation (optuna, with Hyperparameter tuning)
After that, the optuna stage is initiated which runs the hyperparameter tuning 

![image](https://github.com/epu-ntua/DeepTSF/assets/75016524/ccdaf357-bbb9-4326-aa23-bdc7032542cf)

Various plots and results are produced, including a history plot that shows the trials that were run and their resulting validation metric (here this is mape)

![image](https://github.com/epu-ntua/DeepTSF/assets/75016524/83416611-d38a-4a64-9035-bcad260a32e1)

Also, a plot showing the importance of the hyperparameters is produced. This example's plot is trivial (as we are only testing one parameter), so we will show an example from a different NBEATS run:

![image](https://github.com/epu-ntua/DeepTSF/assets/75016524/87b28bc7-c87f-4114-bb75-e63435c626ee)

Finally, a slice plot is produced were all parameters are plotted in diagrams showing their value, and the resulting validation metric

![image](https://github.com/epu-ntua/DeepTSF/assets/75016524/d36b1033-9316-48b9-8cd2-9419007a594c)

### Evaluation and explanation (eval)
In the last step of the pipeline, evaluation of the model is performed. In the metrics section, we upload various metrics tested on the test dataset:

![image](https://github.com/epu-ntua/DeepTSF/assets/75016524/9ffb1c96-3be7-46bf-bd83-90d231a90532)

Also, a csv with the predictions is uploaded (predictions.csv), along with an interactive graph showing the results.

![image](https://github.com/epu-ntua/DeepTSF/assets/75016524/36bb933d-65a3-4e0e-8172-c91df00cea29)

## Using the front-end to train a LightGBM without hyperparameter tuning

We can execute a similar ML pipeline to the aforementioned LightGBM one, with the limitation that we can't perform hyperparameter tuning using the frontend.

We first upload the time series we wish to apply DeepTSF to. The series is checked and validated before being accepted to make sure
that the rest of the pipeline runs smoothly. In case there was some error with the validation, DeepTSF would specify it, along with the line it occurred in. After that, the user chooses other parameters of the training such as the imputation and the train/test/val split.

![image](https://github.com/user-attachments/assets/6b1d7cdc-e74f-4dca-bd51-4fc71077d9d3)

Then, the user must choose the experiment name they wish to store their pipeline run in. Also, they choose the model they wish to train along with its hyperparameters. In this example we also choose LightGBM.

![image](https://github.com/user-attachments/assets/39d3eb00-3bcf-4e35-a8cd-e4d56a221b60)

Afterwards, we choose the forecast horizon in time steps (the exact time of the forecast horizon depends on the resolution of the dataset), and then we press the "EXECUTE" button to start running the pipeline. Pressing "VISIT MLFLOW SERVER" will redirect the user to mlflow to see the results

![image](https://github.com/user-attachments/assets/8d9f7565-e85a-4bcf-acca-481ce6723653)

The resulting pipeline is similar to the one from the previous example, with the exception that hyper-parameter tuning happens instead of training
 
![image](https://github.com/user-attachments/assets/68d9ba3f-db86-44be-8e76-8246c419cf98)
