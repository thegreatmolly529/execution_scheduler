# execution_scheduler

A robust framework designed for managing complex execution workflows, resource allocation, API interactions, and comprehensive system state tracking.

## Overview

`execution_scheduler` is a comprehensive system built to orchestrate scheduled tasks, manage resource allocation across various nodes, execute external API calls, and maintain a detailed record of the system's operational state. It provides the necessary tools to ensure tasks are executed reliably, resources are optimized, and system stability policies are enforced.

## Features

*   **Task Scheduling:** Advanced management of scheduled tasks using time utilities and cronjob integration.
*   **Resource Allocation:** Efficient allocation and tracking of system resources, including CPU monitoring and node management.
*   **API Execution:** Dedicated modules for executing API calls, managing endpoint registries, and handling notification actions.
*   **System State Tracking:** Mechanisms for capturing, tracking, and logging the current state of the system and operational decisions.
*   **Configuration Management:** Support for defining system configurations, storage settings, and stability policies.
*   **System Interaction:** Tools for checking execution status, handling signals, and parsing complex data formats.
*   **Testing and Validation:** Extensive testing utilities to ensure the reliability and correctness of scheduling logic and system interactions.

## Setup

This project is written in Rust.

### Prerequisites

*   Rust toolchain installed (recommended version 1.x).

### Installation

1.  Clone the repository:
    ```bash
    git clone <repository_url>
    cd execution_scheduler
    ```

2.  Build the project:
    ```bash
    cargo build --release
    ```

## Usage

The framework provides modules for various aspects of execution management:

1.  **Scheduling Module:** Utilizes time utilities and cronjob integration to define and manage scheduled task execution.
2.  **Resource Manager:** Interfaces with the `node_allocator` and `cpu` modules to manage and monitor system resources effectively.
3.  **API Handler:** Manages the registration and execution of API calls, including notification actions.
4.  **State Tracking:** Allows users to record decisions and monitor overall system stability using the `decision_tracker` and `stability_policy` components.

## Contributing

Contributions are welcome. Please refer to the contribution guidelines for details on how to submit pull requests.