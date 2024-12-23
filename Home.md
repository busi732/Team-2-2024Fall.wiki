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
- [Setup Guide](https://github.com/busi732/Team-2-2024Fall?tab=readme-ov-file#project-setup-instructions) - Steps to set up the project
- [Usage Instructions](https://github.com/busi732/Team-2-2024Fall?tab=readme-ov-file#environment-usage) - How to use the project
- [Contributing](https://github.com/busi732/Team-2-2024Fall?tab=readme-ov-file#environment-usage) - How to contribute to the project
- [Branching Name Conventions](https://github.com/busi732/Team-2-2024Fall/wiki/Branching-Name-Conventions) - Guidelines for naming branches to maintain consistency and clarity in version control.
- [Current Modeling Approaches](https://github.com/busi732/Team-2-2024Fall/wiki/Current-Modeling-Approches) - Summary of the machine learning and optimization approaches being used in the project.
### Architectural Decision Records
- [ADR ‐ .gitkeep](https://github.com/busi732/Team-2-2024Fall/wiki/ADR-%E2%80%90-.gitkeep) - Explanation of the use of `.gitkeep` files to ensure empty directories are tracked in Git.
- [ADR ‐ Code Editor and Extension Configuration](https://github.com/busi732/Team-2-2024Fall/wiki/ADR-%E2%80%90-Code-Editor-(VSCode)-and-Extension-Configuration) - Details on the recommended VSCode editor setup and essential extensions for the project.
- [ADR ‐ EDA Tools](https://github.com/busi732/Team-2-2024Fall/wiki/ADR-%E2%80%90-EDA-Tools) - Justification for selected tools and libraries used during Exploratory Data Analysis (EDA).
- [ADR ‐ ERD Tools](https://github.com/busi732/Team-2-2024Fall/wiki/ADR-%E2%80%90-ERD-Tools) - Overview of tools used for creating Entity-Relationship Diagrams (ERD) and their role in understanding data relationships.
- [ADR ‐ Optimization Library](https://github.com/busi732/Team-2-2024Fall/wiki/ADR-%E2%80%90-Optimization-Library) - Rationale behind the choice of optimization libraries for maintenance and cost minimization strategies.
- [ADR ‐ Pandas](https://github.com/busi732/Team-2-2024Fall/wiki/ADR-%E2%80%90-Pandas) - Discussion on using Pandas for efficient data manipulation and analysis.
- [ADR ‐ Use of Conda for Environment and Dependency Management](https://github.com/busi732/Team-2-2024Fall/wiki/ADR%E2%80%90-Use-of-Conda-for-Environment-and-Dependency-Management) - Why Conda was chosen to manage dependencies and maintain reproducible environments.
- [ADR ‐ Decision to Not Use DVC for Version Control](https://github.com/busi732/Team-2-2024Fall/wiki/ADR%E2%80%90Decision-to-Not-Use-DVC-for-Version-Control) - Explanation of why DVC was not adopted for version control and alternative approaches implemented.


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
