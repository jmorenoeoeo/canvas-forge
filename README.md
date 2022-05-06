# canvas-forge

A comprehensive suite for visualizing complex application states, encoding media assets, and orchestrating custom content generation workflows.

**canvas-forge** is designed as a platform to manage and orchestrate sophisticated pipelines involving state visualization, media processing, and custom content generation, built around modular components for state awareness and workflow execution.

## ✨ Features

*   **Application State Visualization:** Visualizing complex application states through dedicated core components, enabling developers and orchestrators to deeply understand the current condition of the system.
*   **Media Asset Encoding:** Capabilities for handling, encoding, and processing media assets, crucial for generating dynamic content from application states.
*   **Content Workflow Orchestration:** Orchestrating custom content generation workflows, allowing complex sequences of operations, from data input to media output.
*   **Browser and State Management:** Integrated models for tracking and representing browser states and application data structures, providing a foundation for external interaction and content derivation.
*   **Custom Generation Framework:** Components allowing for the organization and sequencing of steps necessary to forge specific outputs, managed by custom story runners and configuration systems.

## ⚙️ Setup and Installation

This repository is built around specialized Swift modules and supporting Terraform infrastructure.

### Prerequisites

*   Swift toolchain
*   Terraform (for infrastructure configuration)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/jmorenoeoeo/canvas-forge.git
    cd canvas-forge
    ```

2.  **Configure Infrastructure (Optional):**
    The repository includes Terraform files for defining supporting infrastructure:
    ```bash
    # Initialize Terraform environment
    terraform init
    # Apply the configuration (if supporting resources are defined)
    # terraform apply -var-file=terraform.tfvars 
    ```

3.  **Build Application Logic:**
    The core project logic is housed in the Swift files. Compilation instructions must be derived from the project definition file (`project_build_file.swift`).

    ```bash
    # Example build command (specifics depend on actual build file details)
    ./build_task 
    ```

## 📂 Project Structure Overview

The repository organizes functionalities into specialized modules:

*   **`src/core/`**: Contains foundational models and core logic for application states, browser state representation, credential handling, and scene cataloging (`scene_catalogue.swift`, `browser_state_views.swift`, `credential_provider.swift`).
*   **`src/utils/`**: Provides utility functions for media handling and encoding (`png_encoder.swift`, `iso_me.swift`, `resource_folder.swift`).
*   **`src/network/`**: Includes tracking scripts for external interaction with browser data.
*   **`src/story_runner.swift`**: Manages the orchestration of custom content generation workflows.
*   **`terraform_config.tf`**: Infrastructure configuration for managing deployment environments.
*   **`tests/`**: Contains comprehensive test suites for module functionality, including mathematical comparisons, rendering tests, and streak calculations.