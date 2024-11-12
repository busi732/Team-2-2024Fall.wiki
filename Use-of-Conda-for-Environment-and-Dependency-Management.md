**Goal:**  
Adopt Conda as the primary environment and package management tool for the Wind Turbine Optimization project.

**Date:**  
2024-11-12

**Status:**  
Accepted

---

## Context

In the Wind Turbine Optimization project, our data science and development team needs a consistent, reliable way to manage project dependencies and environments across multiple platforms and team members. Conda offers flexibility in handling complex dependencies and simplifies the process of creating isolated, reproducible environments, which is crucial for this project.

The environment specifications for this project are outlined in the `environment.yml` file, which includes libraries such as Python 3.8, Jupyter, Pandas, NumPy, and Matplotlib, among others.

## Decision

The team has decided to use Conda for managing environments and dependencies due to its robustness in handling multiple dependencies, cross-platform compatibility, and ease of environment reproduction. Alternative tools, like pip with virtualenv, were considered but lacked the same level of dependency resolution and isolation capabilities, especially for complex scientific computing libraries.

## Consequences

- **Benefits**:
  - **Dependency Management**: Conda’s package manager supports a wide range of scientific libraries and manages dependencies effectively.
  - **Environment Reproducibility**: The `environment.yml` file allows consistent environment replication across different systems, minimizing "works on my machine" issues.
  - **Cross-Platform Compatibility**: Conda environments are easy to set up on various platforms, which is essential for team members using different operating systems.
  
- **Trade-offs**:
  - **Resource Usage**: Conda environments can be large and may consume more disk space than virtual environments created with `pip`.
  - **Learning Curve**: Team members unfamiliar with Conda may require initial guidance, although the benefits outweigh this short-term challenge.

## Implementation

1. **Environment Setup**:
   - Team members should create the environment by running `conda env create -f environment.yml`.
   - Use `conda activate turbine_env` to activate the environment as specified in the `environment.yml` file.

2. **Documentation**:
   - The environment setup steps, along with troubleshooting tips, will be documented in the project’s README file for easy reference.

## References

- `environment.yml` file containing environment specifications for this project.
- Conda documentation on environment and dependency management: [https://docs.conda.io](https://docs.conda.io).

## Revision History

- **2024-11-12**: Initial ADR created and accepted for the use of Conda as the environment manager.

---

This ADR provides a formal record of the decision to use Conda, supporting consistent and reproducible development environments across the team.
