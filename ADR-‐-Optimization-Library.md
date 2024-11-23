**Author**: Aushanae Haller

## Table of Contents
* [Intro](#Intro)
* [Context](#Context)
* [Decision](#Decision)
* [Consequences](#Consequences)
* [Implementation](#Implementation)
* [References](#References)
* [Revision History](#Revision-History)

## Intro
**Goal**: Select the best-fit optimization library for our project's needs.

**Date**: 2024-11-22

**Status**: Proposed

## Context
The project focuses on optimizing the maintenance schedule and energy output of a Texas wind turbine, aiming to balance multiple objectives: minimizing internal and external maintenance costs, controlling failure rates, maximizing energy production, and ensuring revenue stability. The optimization model must also consider complex constraints, including seasonal demand fluctuations and pre-sold energy commitments. Given these requirements, the project requires an optimization library that can manage large-scale, non-linear, constraint-heavy models efficiently. 

Three primary libraries were evaluated to determine the most suitable option: SciPy, Pyomo, and Gurobi.

## Decision
After assessing the alternatives, we chose to use Pyomo with Gurobi as the primary solver for this project. Below is an overview of the tools considered and the reasons behind the final choice:

**SciPy**

* Features: Foundation for numerical computations, integrating well with NumPy and Pandas for broader scientific calculations.
* Pros: Easy to use, extensive documentation, and integration with scientific Python libraries. Suitable for simpler numerical optimization.
* Cons: Limited capabilities for large-scale optimization and advanced algorithms required for the project’s complex requirements.

**Pyomo**

* Features: General-purpose modeling language with support for defining complex mathematical programming models.
* Pros: Supports complex model formulation, with flexible integration with multiple solvers (including Gurobi). Provides an intuitive way to handle constraint-heavy, mixed-integer programming problems.
* Cons: Higher coding complexity, requires an external solver like Gurobi for large-scale, high-efficiency optimization.

**Gurobi**

* Features: High-performance solver for mathematical optimization, including Mixed-Integer Linear Programming (MILP), Linear Programming (LP), and Quadratic Programming (QP).
* Pros: Exceptional performance and scalability, powerful documentation, and academic licenses available for cost-free use.
* Cons: Proprietary software, requiring licensing management, though the academic license mitigates these costs for the project.

Based on the needs of this project, Pyomo was selected as the modeling language, with Gurobi as the solver. Pyomo provides flexibility in model formulation, while Gurobi delivers the high efficiency required to handle complex, large-scale optimization problems.

## Consequences

**Benefits**:

* Pyomo’s flexibility enables detailed problem formulation, allowing for complex constraints and mixed-integer variables.
Gurobi’s high performance addresses the project's scalability and efficiency demands, ensuring reliable solutions for large-scale, constraint-heavy models.
* Gurobi's academic license option provides access to its advanced capabilities without additional costs, a significant advantage for budget management.

**Trade-offs**:

* Using Pyomo introduces a higher level of coding complexity compared to SciPy. However, this complexity is necessary given the project’s requirements.
* Relying on a proprietary solver may require additional licensing management if the academic license is discontinued or if the project scope expands to include non-academic stakeholders.

## Implementation

The implementation will involve:

* Model Formulation: Define the optimization problem using Pyomo to capture constraints, objective functions, and decision variables for maintenance scheduling, energy output, and cost management.
* Solver Integration: Connect Pyomo to Gurobi as the solver, leveraging Gurobi’s performance capabilities to manage large-scale, constraint-rich optimization.
* Testing and Validation: Run test cases to validate that the Gurobi-Pyomo combination meets the project’s performance and accuracy requirements.

## References
[SciPy 1.0: fundamental algorithms for scientific computing in Python](https://www.nature.com/articles/s41592-019-0686-2)
[Optimizing with Pyomo: A Complete Step-by-Step Guide](https://www.datacamp.com/tutorial/pyomo)

## Revision History
2024-11-22 - Created ADR - Optimization Library