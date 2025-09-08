
# GEMINI.md

## Project Overview

This project, NVIDIA Dynamo, is a high-throughput, low-latency inference framework designed for serving generative AI and reasoning models in multi-node distributed environments. It is built with Rust for performance and Python for extensibility, and it is inference engine agnostic, supporting backends like vLLM, SGLang, and TensorRT-LLM.

The key features of Dynamo include:

*   **Disaggregated Serving:** Separates the prefill and decode phases of LLM inference into specialized engines to optimize GPU utilization and performance.
*   **KV Cache Routing:** Intelligently routes requests to workers with the most relevant cached data (KV cache) to minimize re-computation and improve latency.
*   **Dynamic GPU Scheduling:** Optimizes performance based on fluctuating demand.
*   **KV Cache Offloading:** Leverages multiple memory hierarchies for higher system throughput.
*   **NIXL (NVIDIA Inference Transfer Library):** An accelerated data transfer library for efficient communication in distributed inference setups.

## Building and Running

### Prerequisites

*   Ubuntu 24.04 (recommended)
*   Python 3.10+
*   Rust
*   `uv` Python package manager
*   `etcd` and `NATS`

### Installation

1.  **Install `uv`:**
    ```bash
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```

2.  **Install `etcd` and `NATS`:**
    ```bash
    # At the root of the repository:
    docker compose -f deploy/docker-compose.yml up -d
    ```

3.  **Create a virtual environment and install dependencies:**
    ```bash
    uv venv venv
    source v/bin/activate
    uv pip install pip
    # Choose one of the following backends:
    uv pip install "ai-dynamo[sglang]"  # or [vllm], [trtllm], etc.
    ```

### Running the Server

1.  **Start the frontend:**
    ```bash
    python -m dynamo.frontend --http-port 8080
    ```

2.  **Start a worker (e.g., SGLang):**
    ```bash
    python -m dynamo.sglang.worker --model deepseek-ai/DeepSeek-R1-Distill-Llama-8B --skip-tokenizer-init
    ```

3.  **Send a request:**
    ```bash
    curl localhost:8080/v1/chat/completions \
      -H "Content-Type: application/json" \
      -d '{
        "model": "deepseek-ai/DeepSeek-R1-Distill-Llama-8B",
        "messages": [
          {"role": "user", "content": "Hello, how are you?"}
        ],
        "stream":false,
        "max_tokens": 300
      }' | jq
    ```

### Building from Source

1.  **Install build tools:**
    ```bash
    uv pip install pip maturin
    ```

2.  **Build the Rust bindings:**
    ```bash
    cd lib/bindings/python
    maturin develop --uv
    ```

3.  **Install the wheel:**
    ```bash
    cd $PROJECT_ROOT
    uv pip install .
    export PYTHONPATH="${PYTHONPATH}:$(pwd)/components/frontend/src:$(pwd)/components/planner/src:$(pwd)/components/backends/vllm/src:$(pwd)/components/backends/sglang/src:$(pwd)/components/backends/trtllm/src:$(pwd)/components/backends/llama_cpp/src:$(pwd)/components/backends/mocker/src"
    ```

## Development Conventions

*   **Linting and Formatting:** The project uses `pre-commit` with `ruff`, `isort`, and `codespell`.
*   **Testing:** `pytest` is used for testing. Test files are located in the `tests` directory, and tests can be run with `pytest`.
*   **Architecture:** The project follows a modular architecture, with code organized into `components`, `lib`, and `launch` directories. The core logic is implemented in Rust, with Python bindings for extensibility.
*   **Documentation:** The documentation is located in the `docs` directory and is built with Sphinx.

## Core Rust Components

The core logic of Dynamo is implemented in Rust for performance and safety. The Rust crates are organized in a workspace, with the main crates located in the `lib`, `components`, and `launch` directories.

### `lib` Directory

This directory contains the core libraries that provide the fundamental building blocks of Dynamo.

*   **`dynamo-runtime`**: This is the heart of the distributed runtime. It manages the lifecycle of components, handles communication between them using NATS and etcd, and provides a framework for building distributed applications.
*   **`dynamo-llm`**: This crate contains the core logic for handling LLM inference. It includes features for:
    *   **Tokenization:** Using the `tokenizers` library.
    *   **KV Cache Management:** Including a `block-manager` for efficient KV cache handling.
    *   **Backend Integration:** With support for different inference engines.
*   **`dynamo-tokens`**: Provides data structures and utilities for working with tokens.
*   **`dynamo-parsers`**: Implements parsers for tool calling and other reasoning tasks.
*   **`dynamo-async-openai`**: A fork of the `async-openai` crate, customized for Dynamo's needs, to interact with OpenAI-compatible APIs.
*   **`lib/bindings`**: This directory contains the C and Python bindings for the Rust core.
    *   **`libdynamo_llm` (C bindings):** Exposes the functionality of `dynamo-llm` and `dynamo-runtime` as a C-compatible shared library.
    *   **`dynamo-py3` (Python bindings):** Creates a Python extension module using `pyo3` to allow Python code to interact with the Rust core.

### `components` Directory

This directory contains higher-level components that are built on top of the core libraries in `lib`.

*   **`metrics`**: A Rust component that provides metrics and monitoring for Dynamo. It uses `prometheus` to collect metrics and `axum` to expose a metrics endpoint.

### `launch` Directory

This directory contains crates for launching and running Dynamo.

*   **`dynamo-run`**: A command-line tool for running Dynamo components.

### `engines` Directory

The `lib/engines` directory contains integrations with different inference engines.

*   **`mistralrs`**: Integration with the Mistral-rs inference engine.
*   **`llamacpp`**: Integration with the llama.cpp inference engine.
