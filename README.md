# autotest-harness

A comprehensive suite of tools and scripts designed for orchestrating virtualized systems, ensuring comprehensive testing workflows, and automating performance benchmarking.

This harness provides a complete environment and framework for testing, validating, and benchmarking complex distributed systems deployed within virtualized infrastructure. It automates tasks from environment setup and artifact handling to performance measurements and result aggregation, ensuring robust and reproducible testing workflows.

## Features

*   **Virtualization Orchestration:** Tools for managing and configuring virtualized systems (e.g., IOMMU guides, QEMU snapshot management).
*   **Automated Testing Workflows:** Extensive set of shell and script-based utilities to define and execute complex testing patterns (CRUD testing, pattern enforcement).
*   **Performance Benchmarking:** Frameworks and scripts for automated performance metrics collection (e.g., SPDK Vhost Block testing, profile compilation analysis).
*   **System Setup and Provisioning:** Scripts designed to handle the entire lifecycle of infrastructure setup, including installing control planes, configuring load balancing layers, and setting up fixture trees.
*   **CI/CD Integration:** Workflow scripts to manage the build, artifact validation, quality control, and comprehensive result aggregation.
*   **Distributed System Validation:** Specific scripts focused on verifying Kubernetes deployments, service mesh configurations, and artifact integrity.

## Setup

The `autotest-harness` repository is designed to be utilized in conjunction with a consistent infrastructure environment (virtualized systems).

### Prerequisites

*   A system capable of virtualization (e.g., using QEMU/KVM environments).
*   Necessary dependencies for Linux scripting environments.

### Installation

All operational workflows are defined through a series of custom shell scripts and YAML configuration files. Follow the standard workflow definitions detailed in the project guides to initialize the test environment.

1.  **Review Project Guides:** Consult the `project_guide.md` for the architectural flow.
2.  **Environment Setup:** Utilize setup scripts (e.g., `scripts/setup_fixture_tree.sh`, `scripts/install_control_plane.sh`) to provision the base environment and virtualization resources.
3.  **Workflow Execution:** Execute test pipelines through centralized scripts like `scripts/ci_script.bash` or specific functional testers such as `scripts/test_pattern_crud.sh` and performance routines like `scripts/spdk_vhost_blk_test.sh`.
4.  **Building and Validation:** Use commands such as `scripts/build_saver.sh` for artifact handling and `scripts/artifact_validate.sh` to ensure output integrity.

**Note:** Specific configuration details for runtime environments (e.g., localization based on `localization_file.yaml`) are managed within the relevant scripts executed during the testing cycle.

## Usage

The harness is used to:

1.  **Orchestrate Deployment:** Define and execute virtual machine and system setup procedures.
2.  **Run Benchmarks:** Execute performance testing routines across virtualized interfaces.
3.  **Validate Outputs:** Verify that system configurations and automated testing patterns adhere to defined specifications.
4.  **Aggregate Results:** Gather metrics and test outcomes to generate comprehensive analytical feedback (`scripts/aggregation_script.sh`).