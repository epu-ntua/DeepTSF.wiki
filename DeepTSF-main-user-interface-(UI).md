The DeepTSF UI runs by default at port 3000. However, this can be modified by the user. This interface allows for a completely codeless model training experience, as long as the input files respect the already described input csv file format (otherwise an error will be thrown while uploading the file). Several operations such as downsampling, outlier detection can be performed and then the user can split the dataset and perform model training by selecting the appropriate model and its respective hyperparameters. The results of the execution can be sought to the deployed MLflow server. A quick overview of the results can be also found in the experiment tracking dashboard of the front end application. Note that only purely autoregressive models can be built through the UI (with no external variables) contrary to the Workflow orchestration interface (Dagster), which is described below. The following sub-sections describe the main functionalities of the DeepTSF front-end environment. More precisely, each page of the front-end application will be presented, along with a detailed description of the inputs and the outputs, as well as the overall functionalities it offers.

## Sign-In and homepage
The Sign-In page optionally uses keycloak to provide the capability of logging into the dashboard, as illustrated below:

![image](https://github.com/user-attachments/assets/e931e39d-aac0-4c94-9e1b-0e409ca99521)

Also, in the kubernetes environment of DeployAI project, the option to log in using Virto Commerce is provided

![image](https://github.com/user-attachments/assets/eddea901-ae0c-4fad-949d-d78e076e49b5)


After signing in, the homepage displays the main capabilities of the dashboard in head titles, as illustrated below:

![image](https://github.com/user-attachments/assets/ff0ef5d8-adf5-4cfb-b19d-2aabaee4791c)


Visually, the homepage is separated in horizontal sections, one for each one of the UI’s main functionalities.

## Codeless forecast

This page enables the execution of an experiment, after uploading the
desired dataset in csv format and configuring key parameters of the
model pre-processing, training and model evaluation steps: 

![image](https://github.com/user-attachments/assets/f8aeff58-aee9-4734-9745-dfe46d9440ca)

Note that the functionalities provided here are a subset of the operations allowed by Dagster. 
More specifically, only a small part of the pipeline parameters can be set
through the UI, while the model training can be executed for purely
autoregressive setups without the inclusion of external covariates.

In the "Dataset Configuration" section, the users can either upload
their own files or choose among the already stored ones, before
selecting the time series resolution and the dataset split that contains
the start and end dates, which represent the dates defining the
experiment execution. In the "Model Training Setup" section, the users
can define the experiment name, choose between the available algorithms
and choose between a set of hyperparameters that vary depending on the
chosen algorithm. Finally, the users have to choose a forecast horizon
for backtesting the model during evaluation. After filling all the
required fields, the “EXECUTE” button becomes available. Upon clicking
the button, an experiment with the entered configuration runs and the
user is given the choice to navigate to the MLflow tracking UI to
retrieve details about the execution.

## Experiment tracking / evaluation

This page enables a brief evaluation of the experiments’ results, by
either their name or their id. It is mainly focused on users with limited modeling expertise and aims to offer them
a brief high-level overview of the results without visiting the
dedicated MLflow UI. After specifying the main evaluation metric and a
number of evaluation samples, the users can press the "DETAILS ON
MLFLOW" button, which navigates them to the MLflow instance, where they
can access a number of comprehensive experiment details. Moreover, upon
clicking the "LOAD METRICS", two charts are displayed on the bottom of
the page, as demonstrated below:

![image](https://github.com/user-attachments/assets/d1de283c-b744-4d9c-bd06-ce93aebb76b3)

![image](https://github.com/user-attachments/assets/d726fa90-4db8-4256-9b5b-5b3f4dc2873e)

The first chart presents the model evaluation metrics of the specified
experiment, while the second one offers a visual comparison of the
actual and the forecasted load series. Note here that the actual vs
forecast plot is only available for experiments / evaluation runs that
exclusively contain univariate time series models.

## System monitoring

The system monitoring page presents a user interface that showcases
real-time data pertaining to the overall memory, GPU, and CPU
utilization of the deployed infrastructure, as illustrated below:

![image](https://github.com/user-attachments/assets/7125d2c2-aab0-415b-836c-1db59cd27b68)

The displayed data are continually refreshed at a one-second interval. To prevent overloading
the backend responsible for providing this information, the live
demonstration is limited to one minute (60 reloads). This configuration
ensures that extended periods of inactivity, such as leaving the tab
open, do not strain the backend. As a result, each section includes a
"Refresh Live Feed" button, enabling users to re-engage with the live
monitoring if desired.
