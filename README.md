# sample-dataframe
Flexible weighted sampling and filtering of pandas dataframes.

## Quick Start

### 0. Install UV
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 1. Set up environment
```bash
uv venv --prompt sample-dataframe
source .venv/Scripts/activate
```

### 2. Install dependencies
```bash
uv sync
```

## Notebooks

- `notebooks/examples.ipynb` — Examples of applying the sampling.

## Core Module

- `src/sample_dataframe/` — Dataframe sampling functionality.
