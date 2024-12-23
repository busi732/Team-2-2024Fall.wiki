# ADR‐ Use of Conda for Environment and Dependency Management

**Goal:**  
Adopt Conda as the primary environment and package management tool for the Wind Turbine Optimization project.

**Date:**  
2024-10-23

**Status:**  
Accepted

---

## Context

In the Wind Turbine Optimization project, our data science and development team needs a consistent, reliable way to manage project dependencies and environments across multiple platforms and team members. Conda offers flexibility in handling complex dependencies and simplifies the process of creating isolated, reproducible environments, which is crucial for this project.

The environment specifications for this project are outlined in the `environment.yml` file, which includes libraries such as Python 3.8, Jupyter, Pandas, NumPy, and Matplotlib, among others.

## Decision

The team has decided to use Conda for managing environments and dependencies due to its robustness in handling multiple dependencies, cross-platform compatibility, and ease of environment reproduction. Alternative tools, like pip with virtualenv, were considered but lacked the same level of dependency resolution and isolation capabilities, especially for complex scientific computing libraries.

## Comparison with Alternatives

### pip with Virtualenv
- **Functionality**:
  - pip is the standard Python package manager, while Virtualenv provides isolated environments.
  - pip with Virtualenv is lightweight and suitable for smaller projects with straightforward dependency requirements.
- **Advantages**:
  - Widely used and familiar to most Python developers.
  - Faster installation times for smaller libraries compared to Conda.
- **Disadvantages**:
  - Lacks robust dependency resolution, often leading to conflicts in complex scientific projects.
  - Does not support non-Python dependencies (e.g., C/C++ libraries) as effectively as Conda.
  - No built-in support for cross-platform reproducibility through an `environment.yml` equivalent.

### pip-tools
- **Functionality**:
  - pip-tools enhances pip by providing tools like `pip-compile` and `pip-sync` to manage dependency versions and lock files.
  - It improves reproducibility compared to plain pip.
- **Advantages**:
  - Lightweight and integrates seamlessly with pip.
  - Generates a `requirements.txt` file that lists pinned dependency versions for reproducibility.
- **Disadvantages**:
  - Similar to pip, it does not handle non-Python dependencies well.
  - Requires additional setup and does not offer a unified environment management solution.

### pyenv
- **Functionality**:
  - pyenv focuses on managing multiple Python versions, allowing users to switch between versions easily.
- **Advantages**:
  - Useful for projects requiring specific Python versions.
  - Lightweight and easy to set up.
- **Disadvantages**:
  - Does not provide dependency management or isolated environments.
  - Would need to be combined with pip, Virtualenv, or another tool for full functionality.

### Comparison of Functionality
- **Dependency Management**:
  - Conda provides robust dependency resolution, including non-Python libraries, making it ideal for scientific projects.
  - pip and pip-tools are limited to Python libraries and have weaker dependency resolution.
- **Environment Management**:
  - Conda excels in creating fully isolated environments that include Python versions and non-Python dependencies.
  - Virtualenv and pyenv handle only Python environments, requiring additional tools for full functionality.
- **Cross-Platform Reproducibility**:
  - Conda supports consistent environments across platforms via the `environment.yml` file.
  - pip-tools and Virtualenv lack built-in cross-platform reproducibility mechanisms.

### Justification for Conda
Conda’s ability to handle complex dependencies, non-Python packages, and cross-platform reproducibility makes it the superior choice for this project. While pip-tools and Virtualenv offer lightweight alternatives, they lack the robust features needed for scientific computing workflows. pyenv, though useful for managing Python versions, does not address dependency or environment management comprehensively.

## Consequences

### Benefits:
- **Dependency Management**: Conda’s package manager supports a wide range of scientific libraries and manages dependencies effectively.
- **Environment Reproducibility**: The `environment.yml` file allows consistent environment replication across different systems, minimizing "works on my machine" issues.
- **Cross-Platform Compatibility**: Conda environments are easy to set up on various platforms, which is essential for team members using different operating systems.

### Trade-offs:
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

- **2024-10-23**: Initial ADR created and accepted for the use of Conda as the environment manager.

---

This ADR provides a formal record of the decision to use Conda, supporting consistent and reproducible development environments across the team.
