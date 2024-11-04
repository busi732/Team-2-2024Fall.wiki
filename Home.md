# Welcome to the Team-2-2024Fall wiki!

## Overview
This project aims to analyze IIOT data from EnergyCo’s wind turbines to uncover opportunities for optimizing operations. By focusing on performance efficiency, predictive maintenance, and cost reduction, the project seeks to develop a data science framework that provides actionable insights to enhance turbine uptime and productivity.

## Features
- Feature 1
- Feature 2
- Feature 3

## Project Documentation

- [Home](Home.md) - Overview of the project
- [Setup Guide](README.md#project-setup-instructions) - Steps to set up the project
- [Usage Instructions](README.md#environment-usage) - How to use the project
- [Contributing](#Contributing) - How to contribute to the project
- [FAQ](FAQ.md) - Frequently asked questions

### Project Structure

```plaintext
├── config/             # Configuration files (e.g., environment variables, parameters)
├── data/               # Data storage
│   ├── external/       # Data from third-party sources
│   ├── interim/        # Intermediate data that has been transformed
│   ├── processed/      # Final, cleaned data for modeling
│   └── raw/            # Original, untouched data
├── docs/               # Project documentation
├── models/             # Serialized model files or model outputs
├── notebooks/          # Jupyter notebooks for analysis and exploration
├── references/         # Reference materials such as research papers and articles
├── reports/            # Reports and generated output
│   └── figures/        # Generated plots and figures for reports
├── src/                # Source code for the project
│   ├── data/           # Scripts for data loading and processing
│   ├── features/       # Scripts for creating features
│   ├── models/         # Scripts for defining and evaluating models
│   └── visualization/  # Scripts for generating visualizations
├── tests/              # Unit tests and other tests for code
├── .gitignore          # Git ignore file to exclude files and directories
├── README.md           # Project overview and usage instructions
└── requirements.txt    # Required Python packages
```

## Contributing

### Branching Name Conventions

To maintain a clear and organized repository, we follow specific naming conventions for our branches. This helps us understand the purpose of each branch at a glance and facilitates collaboration among team members. Below are the conventions we use:

#### Branch Types
- **Feature Branches**: Used for developing new features.
  - **Naming Convention**: `feature/<feature-name>`
  - **Example**: `feature/user-authentication`

- **Bugfix Branches**: Used for fixing bugs or issues in the code.
  - **Naming Convention**: `bugfix/<issue-description>`
  - **Example**: `bugfix/fix-login-error`

- **Hotfix Branches**: Used for urgent fixes that need to be applied directly to production.
  - **Naming Convention**: `hotfix/<issue-description>`
  - **Example**: `hotfix/correct-api-key`

- **Chore Branches**: Used for routine tasks or maintenance that do not affect the application’s features.
  - **Naming Convention**: `chore/<task-description>`
  - **Example**: `chore/update-dependencies`

#### General Guidelines
- Use lowercase letters and hyphens to separate words for readability.
- Be concise but descriptive; branch names should clearly indicate their purpose.
- If the branch relates to an issue or ticket, consider including the issue number in the branch name.
  - **Example**: `feature/123-add-payment-integration` (where `123` is the issue number)

By following these conventions, we can ensure a more organized workflow and easier navigation of the project’s branches.

## Community and Support
For questions or support, reach out via [GitHub Issues](https://github.com/busi732/Team-2-2024Fall/issues).
