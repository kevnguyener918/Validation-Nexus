# Validation-Nexus

A comprehensive testing and orchestration framework designed to govern data ingestion pipelines, coordinate operational services, and automate regression analysis.

Validation-Nexus serves as a centralized system for managing the end-to-end flow of data processing tasks, leveraging advanced modules for drift detection, content embedding, complex service coordination, and systematic regression testing across data pipelines.

## Features

*   **Pipeline Orchestration:** Coordinates complex operational services and governs multi-step data ingestion pipelines.
*   **Drift Detection:** Includes specialized modules for detecting and analyzing data drift.
*   **Service Embedding:** Integrates capabilities for generating content embeddings, useful for feature vectorization and similarity analysis.
*   **Data Persistence Management:** Includes specific modules for database interaction and structured metadata handling (`pgqueuer_consumer`, `dataset_metadata`).
*   **Comprehensive Testing Suite:** Features extensive regression testing and unit test capabilities across all components, ensuring stability and correctness (`regression_tests`, `voting_test`, `regression_methods`).
*   **Configuration Management:** Provides dedicated files for managing input configuration, presets, and metadata (JSON and Python configurations).
*   **Network & File Handling:** Includes utilities for interacting with external substrates (`substrate_adapter`) and file system operations.

## Architecture

The framework is structured around core services encapsulated within the `src` directory, all orchestrated by the coordinating layer (`src/coordinator.py`).

**Key Components:**

1.  **Coordinator (`src/coordinator.py`):** The central component responsible for managing the flow of data, coordinating internal services, and executing pipeline logic.
2.  **Drift Detection (`src/drift_detector.py`):** Monitors data streams for anomalies and degradation, crucial for quality gating.
3.  **Embedding Service (`src/embedding_service.py`):** Handles operations related to transforming text content into vector embeddings.
4.  **Database Consumer (`src/db/pgqueuer_consumer.py`):** Manages consumers responsible for interacting with downstream databases and streaming results.
5.  **File & Network Utilities:** Services for handling external data inputs, configuration definitions, HTTP metadata utils, and Substrate-specific adapters (`src/network/substrate_adapter.py`, `src/file_handling.py`, `src/http_header_utils.py`).
6.  **Result Validation (`src/result_validator.py`):** Implements rules and methodologies to validate the output against expected outcomes and test artifacts.

## Setup and Installation

### Prerequisites

*   Python 3.x

### Installation

Clone the repository and ensure project dependencies are installed:

```bash
git clone https://github.com/kevnguyener918/Validation-Nexus.git
cd Validation-Nexus

# Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt  # Assumes a typical requirements file exists for framework dependencies
```

### Running the Framework

The framework can be executed via CLI entry points:

*   **Orchestration:** Use specialized files like `ingestion_pipeline_configurations.py` and `preset_config.py` to define target workflows before executing coordinator logic, or run specific task handlers like `docker_runner.py`.
*   **Demonstration:** Interactive demonstrations are available via `gui_demo.py`.
*   **Regression Testing:** Automate and execute comprehensive test suites:
    ```bash
    python -m pytest tests/
    ```