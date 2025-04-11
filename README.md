# data-navigator

A unified service for analyzing system data, managing policies, and tracking configuration drift across different environments.

`data-navigator` is designed to provide a centralized platform for infrastructure and configuration management. It aggregates system monitoring data, applies defined policies, and detects configuration drift between desired states and actual system states, offering a crucial tool for maintaining consistency and compliance across diverse environments.

## Features

*   **System Monitoring:** Gathers real-time system data to establish a comprehensive view of the environment.
*   **Policy Analysis:** Manages and analyzes defined policies to evaluate operational compliance.
*   **Configuration Drift Tracking:** Identifies and reports configuration discrepancies (drift) between the expected state and the current state.
*   **Data Persistence:** Utilizes SQLite for robust data storage and migration capabilities.
*   **Source Integration:** Tracks configuration lineage and history using Git source data for change detection and detection tools.
*   **API Services:** Provides parsing and detection services via structured API endpoints.

## Getting Started

### Prerequisites

*   Go (for core application logic)
*   Terraform (for infrastructure setup)

### Setup Instructions

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/josephsmith682/data-navigator.git
    cd data-navigator
    ```

2.  **Configure Dependencies:**
    Install necessary environment settings and initialize dependencies (assuming standard Go module usage).

3.  **Initialize Database:**
    Set up the SQLite persistence layer by running necessary migration scripts (details on specific migration files in `src/db/migration.go` apply here).

4.  **Infrastructure Provisioning (Optional):**
    Use `main.tf` to provision the necessary environment infrastructure if the service is deployed via Terraform.

## Architecture Overview

The system is structured around core services for data processing, analysis, and persistence:

*   **Core Services (`src/core/`):** Houses the analytical logic, including `system_monitor.go`, `policy_engine_analyzer.go`, and `drift.go`, which are responsible for analyzing the ingested data and detecting deviations.
*   **Data Persistence (`src/db/`):** Manages interactions with data stores using an SQLite backbone (`sqlite_store.go`, `db_handler.go`).
*   **Data & Source Utilities (`src/utils/`):** Provides utilities for integrating external data sources, including Git monitoring (`git_source.go`, `github_detector.go`).
*   **API and Parsing (`src/api/`):** Handles incoming data parsing and serves results (`frontdoor_parser.go`, `postgresparser.go`).
*   **User Interface (`src/ui/`):** Contains components for rendering results and assets (`ui_renderer.go`, `ui_assets.go`).