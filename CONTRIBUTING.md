# Contributing to UVASIC

## 1. Development Workflow

1. Identify or create a GitHub issue.
2. Assign the issue and update its project status.
3. Create a development branch from main.
4. Implement and test the changes.
5. Open a pull request referencing the issue.
6. Obtain peer review and resolve feedback.
7. Merge the approved pull request.

Direct commits to main are prohibited.

## 2. Branch Naming

Use descriptive branch names that reference the relevant issue.

Examples:
- feat/12-fifo-implementation
- fix/15-reset-behavior
- dv/18-uart-verification
- pd/21-floorplan
- docs/24-installation-guide

## 3. Commit Messages

Use concise, descriptive commit messages.

Recommended prefixes:
- feat: new functionality
- fix: bug fixes
- test: verification and testing
- docs: documentation
- refactor: implementation improvements
- build: build systems and EDA infrastructure
- ci: continuous integration

Example:
feat: implement synchronous FIFO

## 4. RTL Coding Standard

UVASIC adopts the lowRISC Verilog and SystemVerilog
Coding Style Guide:

https://github.com/lowRISC/style-guides/blob/master/VerilogCodingStyle.md

Exceptions must be documented and justified by toolchain,
fabrication, or educational requirements.

## 5. Pull Requests

Every pull request should include:

- A summary of the changes.
- A reference to the associated issue.
- Relevant verification or testing results.
- Known limitations or unresolved concerns.

Keep pull requests focused and reasonably sized.

## 6. Code Review

All changes to main require at least one independent
approving reviewer.

Reviewers should evaluate:

- Functional correctness.
- Readability and maintainability.
- Compliance with engineering standards.
- Adequacy of testing and verification.
- Reproducibility of results.

All review conversations must be resolved before merging.

## 7. Repository Hygiene

- Do not commit credentials or confidential information.
- Do not commit unnecessary generated files or build artifacts.
- Document tool dependencies and reproduction instructions.
- Respect third-party intellectual property and licenses.
- Keep technical documentation current.

## 8. Issue Completion

An issue is complete when its acceptance criteria are met,
its changes are reviewed, and relevant documentation and
verification results are available.
