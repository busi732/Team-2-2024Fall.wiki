# ADR: Code Editor (VSCode) and Extension Configuration

## Table of Contents
- [Intro](#intro)
- [Context](#context)
- [Decision](#decision)
- [Consequences](#consequences)
- [Implementation](#implementation)
- [References](#references)
- [Revision History](#revision-history)

---

## Intro
To ensure efficient development, debugging, and maintenance of our optimization models, the team prioritized establishing a robust and user-friendly Integrated Development Environment (IDE). This ADR documents the decision to adopt Visual Studio Code (VSCode) as our primary code editor and configure it with essential extensions.

---

## Context
Effective development tools are vital for tackling the complexity of our wind turbine optimization project. We required an IDE that supports:
- Virtual environments (e.g., Anaconda).
- Python debugging capabilities.
- Integration with version control systems like Git/GitHub.

After evaluating multiple options, VSCode was selected for its lightweight nature, cross-platform compatibility, and extensive extension ecosystem. These features align with our goals for a streamlined, collaborative, and productive workflow.

---

## Decision
The team decided to use **VSCode** as the primary IDE, with the following extensions installed for optimal functionality:

### Extensions
1. **Python** (Official Microsoft Extension):
   - Features: IntelliSense (auto-completion), integrated debugging, linting, code formatting, and virtual environment support.
2. **Jupyter**:
   - Enables running, editing, and debugging Jupyter Notebooks within VSCode.
3. **GitLens** (optional):
   - Enhances version control with features like blame annotations, commit history, and diff visualization.
4. **Gurobi Optimization Tools** (optional):
   - Directly integrates Gurobi’s optimization tools for model testing and tuning.

---

## Consequences
### Benefits
- **Enhanced Productivity**: Features like IntelliSense and debugging reduce development time.
- **Consistent Practices**: Linting and formatting tools promote standardized code across the team.
- **Seamless Collaboration**: GitLens improves transparency and team coordination.
- **Scalability**: Support for virtual environments ensures compatibility with diverse project needs.

### Drawbacks
- Requires team members to install and configure VSCode and the necessary extensions.
- Learning curve for new team members unfamiliar with VSCode or GitLens.

---

## Implementation
### Installation Process
1. **VSCode Installation**:
   - Download and install VSCode from [https://code.visualstudio.com/](https://code.visualstudio.com/).

2. **Environment Setup**:
   - Configure virtual environments (e.g., Anaconda) by linking them through VSCode’s Python extension.

3. **Extension Installation**:
   - Install extensions via the VSCode Marketplace:
     - Search for **Python**, **Jupyter**, **GitLens**, and (if needed) **Gurobi Optimization Tools**.
   - Configure settings such as preferred linters (e.g., `flake8`) and formatters (e.g., `black`).

4. **Version Control Setup**:
   - Connect VSCode to Git/GitHub through the built-in Git tools or GitLens for advanced features.

5. **Workspace Configuration**:
   - Create a shared workspace file for consistent project settings across the team.

---

## References
- [VSCode Documentation](https://code.visualstudio.com/docs)
- [Python Extension for VSCode](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
- [Jupyter Extension for VSCode](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)
- [GitLens Documentation](https://gitlens.amod.io/)

---

## Revision History
- **Version 1.0**: Initial selection and implementation of VSCode and extensions.
- **Version 1.1**: Added optional Gurobi tools for enhanced optimization capabilities.

---
