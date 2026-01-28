#  Data Generation Using Modelling & Simulation for Machine Learning

> Course: Predictive Analytics (UCS654)\
> Objective: Generate synthetic data using simulation and evaluate
> machine learning models.

------------------------------------------------------------------------

## 🔍 Project Overview

This project demonstrates how simulation modeling can be used to
generate synthetic datasets for machine learning applications. A bank
queue system is modeled using the SimPy discrete-event simulation
framework. Random parameters are generated, simulations are executed,
and the resulting dataset is used to train and evaluate multiple machine
learning models.

------------------------------------------------------------------------

##  Simulation Tool Used

-   **SimPy (Python)**
-   Open-source discrete-event simulation library.
-   Used to model customer arrival, service counters, and waiting
    behavior.

------------------------------------------------------------------------

##  Parameters and Bounds

  Parameter         Description                        Lower Bound   Upper Bound
  ----------------- ---------------------------------- ------------- -------------
  Arrival Rate      Customers arriving per unit time   1             10
  Service Rate      Customers served per unit time     1             8
  Servers           Number of service counters         1             5
  Simulation Time   Total simulation duration          Fixed (100)   ---

------------------------------------------------------------------------

##  Data Generation Process

1.  Random parameter values are generated within the defined bounds.\
2.  Parameters are passed to the simulator.\
3.  Average waiting time is recorded for each simulation.\
4.  The process is repeated for **1000 simulations**.\
5.  The dataset is saved as `simulation_data.csv`.

**Dataset Features** - `arrival_rate` - `service_rate` - `servers` -
`avg_wait_time` (target)

------------------------------------------------------------------------

##  Machine Learning Models Used

A total of **10 models** were trained and evaluated:

-   Linear Regression\
-   Ridge Regression\
-   Lasso Regression\
-   Decision Tree\
-   Random Forest\
-   Extra Trees\
-   Gradient Boosting\
-   K-Nearest Neighbors (KNN)\
-   Support Vector Regression (SVR)\
-   Multi-Layer Perceptron (MLP)

------------------------------------------------------------------------

##  Evaluation Metrics

-   Mean Absolute Error (MAE)\
-   R² Score

A comparison table and performance visualization are generated to
identify the best-performing model.

------------------------------------------------------------------------

##  Results Summary

Ensemble-based models such as Random Forest, Extra Trees, and Gradient
Boosting demonstrated the highest prediction accuracy. The experiment
confirms that simulation-generated synthetic data can effectively
support machine learning model training.

------------------------------------------------------------------------

## 📁 Repository Structure

    📦 Data_Generation_Modelling_Simulation
     ├── Data_Generation_using_modelling_simulation.ipynb
     ├── simulation_data.csv
     └── README.md

------------------------------------------------------------------------

## ▶️ How to Run the Project

``` bash
pip install simpy scikit-learn pandas numpy matplotlib
```

Open the notebook and run all cells sequentially.

------------------------------------------------------------------------


