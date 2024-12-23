

## **Table of Contents**

- [Intro](#intro)
- [Context](#context)
- [Decision](#decision)
- [Consequences](#consequences)
- [Implementation](#implementation)
- [References](#references)
- [Revision History](#revision-history)

## Intro

**Goal**: Decision to Not Use DVC for Version Control

**Author**: Radhey Ruparel

**Date**: 11-05-2024

**Status**: Proposed

## Context

Data Version Control (DVC) is an open-source version control system designed to manage datasets, models, and machine learning pipelines. It integrates with Git repositories, allowing users to track changes to large files, automate data pipelines, and collaborate efficiently. DVC’s primary benefits include reproducibility, scalability, and the ability to manage data, code, and experiments in a unified environment.

DVC is commonly used in machine learning and data science projects that require structured version control for data and experiments. It supports integration with remote storage solutions (e.g., AWS S3, Google Drive) and provides commands for versioning, pipeline management, and artifact tracking. While its features can be advantageous for large-scale and complex projects, they also introduce additional setup and maintenance overhead.

Given our project’s scope and requirements, we evaluated DVC’s applicability and decided not to incorporate it.

## Decision

We decided not to use DVC for version control in this project. Instead, we will utilize a combination of folder hierarchy, Git, and explicit documentation to manage data, experiments, and models.

### Justifications for the Decision:

1. **Project Scope and Complexity**:
   - Our project datasets are relatively small to medium-sized, and their complexity is manageable without DVC.
   - Using DVC would introduce unnecessary overhead for managing data versions and pipelines for a project of this scale.

2. **Team Expertise**:
   - Not all team members are proficient in DVC, and introducing it would require significant training.
   - With tight project deadlines, prioritizing time for familiarization with DVC is not feasible.

3. **Infrastructure and Storage Requirements**:
   - DVC often requires integration with remote storage solutions for effective data management.
   - Our existing storage infrastructure is sufficient to meet project needs without the need for additional setup and integration.

4. **Sufficient Alternatives**:
   - We have implemented a well-structured folder hierarchy to separate raw, processed, and final datasets (as shown in the directory structure).
   - Git is being used to track code, configurations, and documentation.
   - Experiment results and model artifacts are manually tracked and documented in the `docs/` and `notebooks/` directories.

5. **Timeline Constraints**:
   - Integrating DVC would require additional setup and maintenance time, which could otherwise be spent on core project deliverables.

6. **Overhead vs. Benefits**:
   - For our current use case, the benefits of DVC do not outweigh the added complexity and maintenance effort.

### Comparison with Alternative Tools:

- **Git-LFS**:
  - Git-LFS (Large File Storage) is another tool for managing large files within Git repositories.
  - Compared to DVC, Git-LFS is simpler to set up but lacks pipeline and experiment tracking features.
  - For our needs, Git-LFS could have been considered, but our datasets are small enough not to warrant its use.

- **MLflow**:
  - MLflow is an alternative for managing machine learning experiments and artifacts.
  - Unlike DVC, MLflow focuses more on experiment tracking and less on dataset versioning.
  - While MLflow could be useful for tracking experiments, we opted for manual tracking given the project’s simplicity and we don't have multiple experiments runs of the experiment.

- **Manually Structured Workflows**:
  - Organizing data in structured directories and documenting changes manually is a straightforward approach.
  - This method is sufficient for small-scale projects where data versioning needs are minimal, hence we choose this method for directories control on our project.

## Consequences

### Positive Implications:

- **Simplified Workflow**:
  - By avoiding DVC, we reduce complexity and streamline the repository structure.

- **Time Efficiency**:
  - Saves time on setup, integration, and maintenance of DVC, allowing the team to focus on project deliverables.

- **Reduced Learning Curve**:
  - Eliminates the need for team members to learn a new tool within a constrained timeline.

### Negative Implications:

- **Manual Overhead**:
  - Tracking data and experiment changes manually increases the risk of human error.

- **Limited Automation**:
  - Lack of automated data and model versioning compared to DVC.

- **Scalability Constraints**:
  - If the project expands significantly in scope or complexity, the current approach may become insufficient.

## Implementation

- Maintain the structured folder hierarchy for raw, processed, and final datasets in the `data/` directory.
- Use Git for versioning code, configurations, and documentation.
- Document experiment results and model artifacts in the `docs/` and `notebooks/` directories.
- Reevaluate the decision to use DVC or similar tools if the project scope or requirements change.

## References

1. [DVC Documentation](https://dvc.org/doc)
2. [Git-LFS Documentation](https://git-lfs.github.com/)
3. [MLflow Documentation](https://mlflow.org/)
4. Team discussions and project planning documents.

## Revision History

- **12-23-2024**: Initial ADR draft created.
