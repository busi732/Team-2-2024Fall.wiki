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
**Goal**: Establish a clear and consistent approach to managing empty directories in the project repository.

**Date**: 2024-12-14

**Status**: Proposed

## Context
Version control systems like Git do not track empty directories. However, some projects require empty directories to remain in the repository to define expected file structures or maintain configuration workflows.

Two common strategies to ensure empty directories are retained are:

* Using a `.gitkeep` file as a placeholder in empty directories.
* Adding empty directories to a `.gitignore` file with a pattern that specifies those directories.

**Key Considerations**:

* Clarity and ease of use for team members.
* Maintaining directory structures for project workflows.
* Minimizing clutter in the repository.
* Adhering to best practices for Git repository management.

## Decision
The decision is to use `.gitkeep` as the standard approach for preserving empty directories in the repository.

**Alternatives Considered**:
1. `.gitkeep`

* Features: A conventionally named file placed in an empty directory to ensure Git tracks it.

* **Pros**:
> * Clearly indicates the purpose of retaining the directory.
> * Simple and self-contained—no changes required to `.gitignore`.
> * Widely recognized in Git workflows and understood by most developers.

* **Cons**:
> * Requires an additional file in each empty directory, potentially adding minor clutter.

2. `.gitignore`

* Features: A pattern added to `.gitignore` that explicitly ignores all files except the empty directories.

* **Pros**:
> * Avoids creating placeholder files in the repository.

* **Cons**:
> * Managing `.gitignore` patterns for specific empty directories can be complex.
> * Lacks immediate clarity as it requires team members to check `.gitignore` for directory management rules.
> * Can lead to unintended consequences if `.gitignore` rules are too broad or misinterpreted.

**Final Decision**: Use `.gitkeep` because of its simplicity, clarity, and widespread acceptance in Git workflows.

## Consequences
**Benefits**
* **Clear Intent**: The presence of `.gitkeep` in an empty directory makes it obvious that the directory is intentionally preserved.
* **Ease of Management**: Team members can immediately see which directories are being retained without needing to reference `.gitignore`.
* **Best Practices**: Aligns with widely adopted Git practices, making it easier for new contributors to understand.
**Trade-offs**
* **Additional Files**: Each empty directory will contain a `.gitkeep` file, which may create minor repository clutter.
* **Conventions**: Requires team members to understand the convention of `.gitkeep` (though it’s widely known).

## Implementation
**Add `.gitkeep` to Empty Directories**:
* Place a `.gitkeep` file in each directory that must remain in the repository, but does not yet contain any files.
* Ensure `.gitkeep` files are descriptive if needed (e.g., including comments about the directory’s purpose).

**Documentation**:
* Add a note in the project’s CONTRIBUTING.md or equivalent documentation to explain the use of `.gitkeep` and how to handle empty directories.

**Code Reviews**:
* Review PRs to ensure empty directories that need to persist include `.gitkeep` files, and that unnecessary `.gitkeep` files are avoided.

## References
* Git FAQ: Why does Git ignore empty directories?
* StackOverflow: Use of `.gitkeep` vs `.gitignore`

## Revision History
2024-12-14: Initial ADR created - `.gitkeep` for managing empty directories.