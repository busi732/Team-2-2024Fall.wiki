# Welcome to the Team-2-2024Fall wiki!

## Overview
This project aims to analyze IIOT data from EnergyCo’s wind turbines to uncover opportunities for optimizing operations. By focusing on performance efficiency, predictive maintenance, and cost reduction, the project seeks to develop a data science framework that provides actionable insights to enhance turbine uptime and productivity.

## Features

- **Data Integration and Feature Engineering**:  
  Incorporates data from multiple sources, performs exploratory data analysis (EDA) to uncover fault distributions, seasonality, operational metrics, and revenue implications. Creates additional features from raw data to support effective decision-making processes.

- **Class-Based Maintenance Framework**:  
  Implements multiple classes to model and optimize maintenance strategies:  
  - **Cost Minimization**: Compares internal fixed maintenance costs against variable external costs using `MaintenanceStrategies_cost`.  
  - **Linear Optimization**: Uses linear programming to minimize costs under various parameters (`MaintenanceStrategy_LinearOpt_cost`).  
  - **Revenue Maximization**: Evaluates trade-offs between repair times, downtime, and operational revenue with `MaintenanceStrategies_revenue`.

- **Scenario Analysis**:  
  Simulates maintenance outcomes under different scenarios, including:  
  - **Without Preventative Maintenance**: Considers full fault counts for maintenance decisions.  
  - **With Preventative Maintenance**: Models reduced fault counts (e.g., 60% reduction) to evaluate preventative measures' impact on cost and revenue.  

- **Results Visualization and Insights**:  
  Provides comparative analyses of strategies, visualizing key metrics like total cost, revenue, downtime, and maintenance allocation. Highlights consistent patterns in decision-making and actionable insights for balancing cost efficiency and revenue generation.

- **Data-Driven Decision-Making**:  
  Leverages EDA and derived features to ground strategies in realistic operational scenarios. Demonstrates how data can guide optimal maintenance strategies to maximize performance and productivity.  

## Project Documentation

- [Home](Home.md) - Overview of the project
- [Setup Guide](../README.md#project-setup-instructions) - Steps to set up the project
- [Usage Instructions](../README.md#environment-usage) - How to use the project
- [Contributing](../README.md#contributing-to-the-project) - How to contribute to the project
- [Branching Name Conventions](Branching-Conventions.md) - Guidelines for naming branches to maintain consistency and clarity in version control.
- [Current Modeling Approaches](Modeling-Approaches.md) - Summary of the machine learning and optimization approaches being used in the project.
### Architectural Decision Records
- [ADR ‐ .gitkeep](ADR‐.gitkeep.md) - Explanation of the use of `.gitkeep` files to ensure empty directories are tracked in Git.
- [ADR ‐ Code Editor (VSCode) and Extension Configuration](ADR‐VSCode-Extensions.md) - Details on the recommended VSCode editor setup and essential extensions for the project.
- [ADR ‐ EDA Tools](ADR‐EDA-Tools.md) - Justification for selected tools and libraries used during Exploratory Data Analysis (EDA).
- [ADR ‐ ERD Tools](ADR‐ERD-Tools.md) - Overview of tools used for creating Entity-Relationship Diagrams (ERD) and their role in understanding data relationships.
- [ADR ‐ Optimization Library](ADR‐Optimization-Library.md) - Rationale behind the choice of optimization libraries for maintenance and cost minimization strategies.
- [ADR ‐ Pandas](ADR‐Pandas.md) - Discussion on using Pandas for efficient data manipulation and analysis.
- [ADR ‐ Use of Conda for Environment and Dependency Management](ADR‐Conda-Environment.md) - Why Conda was chosen to manage dependencies and maintain reproducible environments.
- [ADR ‐ Decision to Not Use DVC for Version Control](ADR‐No-DVC.md) - Explanation of why DVC was not adopted for version control and alternative approaches implemented.


### Project Structure

```plaintext
├── data/               # Data storage
│   ├── processed/      # Final, cleaned data for modeling
│   └── raw/            # Original, untouched data
├── docs/               # Project documentation
├── eda/                # Exploratory data analysis files
├── models/             # Serialized model files or model outputs
├── notebooks/          # Jupyter notebooks for analysis and exploration
├── src/                # Source code for the project
├── .DS_Store           # macOS system file
├── README.md           # Project overview and usage instructions
└── environment.yml     # Conda environment configuration file
```

## Community and Support
For questions or support, reach out via [GitHub Issues](https://github.com/busi732/Team-2-2024Fall/issues).
