# LLM Uncertainty

This repository contains experiment results and supporting documentation for a paper on LLM uncertainty. The experiments compare how different model configurations affect output behavior, parsing reliability, and downstream interpretation.

The repository currently stores the experiment result files directly, organized by experiment condition.

## Repository structure

```text
LLM_UNCERTAINTY/
├── Model Size/
│   ├── results_rep_1_model_size.csv
│   ├── results_rep_1_model_size.pkl
│   ├── results_rep_1_model_size.xlsx
│   ├── results_rep_2_model_size.csv
│   ├── results_rep_2_model_size.pkl
│   ├── results_rep_2_model_size.xlsx
│   ├── results_rep_3_model_size.csv
│   ├── results_rep_3_model_size.pkl
│   └── results_rep_3_model_size.xlsx
├── Model Type/
│   ├── results_rep_1_model_type.csv
│   ├── results_rep_1_model_type.pkl
│   ├── results_rep_1_model_type.xlsx
│   ├── results_rep_2_model_type.csv
│   ├── results_rep_2_model_type.pkl
│   ├── results_rep_2_model_type.xlsx
│   ├── results_rep_3_model_type.csv
│   ├── results_rep_3_model_type.pkl
│   └── results_rep_3_model_type.xlsx
├── download/
├── Experiment Run Breakdown.xlsx
├── LICENSE
└── README.md
```

## Experiment overview

### Experiment 1: Model size

The `Model Size/` folder contains three replicate runs comparing model outputs across Qwen3 model sizes.

| File pattern | Description |
|---|---|
| `results_rep_1_model_size.*` | Replicate 1 model-size results |
| `results_rep_2_model_size.*` | Replicate 2 model-size results |
| `results_rep_3_model_size.*` | Replicate 3 model-size results |

This condition compares model behavior across parameter scale while keeping the task setup consistent.

| Variant | Model | Parameters | Repository |
|---|---:|---:|---|
| Exp1-A | Qwen3-4B | 4B | `unsloth/Qwen3-4B-GGUF` |
| Exp1-B | Qwen3-8B | 8B | `unsloth/Qwen3-8B-GGUF` |
| Exp1-C | Qwen3-14B | 14B | `unsloth/Qwen3-14B-GGUF` |

### Experiment 2: Model type

The `Model Type/` folder contains three replicate runs comparing model variants while holding approximate model size constant.

| File pattern | Description |
|---|---|
| `results_rep_1_model_type.*` | Replicate 1 model-type results |
| `results_rep_2_model_type.*` | Replicate 2 model-type results |
| `results_rep_3_model_type.*` | Replicate 3 model-type results |

This condition compares base/reasoning, instruct, and thinking-style model variants.

| Variant | Model type | Parameters | Repository |
|---|---:|---:|---|
| Exp2-A | Reasoning / Base | 4B | `unsloth/Qwen3-4B-GGUF` |
| Exp2-B | Instruct-2507 | 4B | `unsloth/Qwen3-4B-Instruct-2507-GGUF` |
| Exp2-C | Thinking-2507 | 4B | `unsloth/Qwen3-4B-Thinking-2507-GGUF` |

## File types

Each replicate is saved in multiple formats:

| Extension | Purpose |
|---|---|
| `.csv` | Plain-text tabular results for analysis and version control |
| `.xlsx` | Spreadsheet version for manual inspection or annotation |
| `.pkl` | Serialized Python object version used for loading results back into Python |

## Experiment breakdown

`Experiment Run Breakdown.xlsx` documents the planned experiment conditions, model repositories, replicate structure, and notes about output parsing.

## Parsing note

Some outputs may include:

```text
Answer: No valid output detected.
```

This should not automatically be treated as a true task failure. It may reflect strict parsing, missing response delimiters, truncated outputs, malformed formatting, or sampling variability. These cases should be tracked separately from actual model-level failure.

## Working with this repo

Because the folder names contain spaces, quote the folder paths when using the command line.

Example:

```bash
git add README.md LICENSE "Experiment Run Breakdown.xlsx" "Model Size/" "Model Type/" download/
git commit -m "Add experiment results and repo documentation"
git push
```

To inspect the files locally in Python, use quoted or raw paths:

```python
from pathlib import Path
import pandas as pd

model_size_rep1 = pd.read_csv(Path("Model Size") / "results_rep_1_model_size.csv")
model_type_rep1 = pd.read_csv(Path("Model Type") / "results_rep_1_model_type.csv")
```

## Reproducibility notes

- Keep model-size and model-type results separate.
- Keep replicate numbers clearly labeled.
- Avoid manually editing raw CSV or PKL files.
- Save cleaned or annotated versions with clear filenames.
- Document parsing, filtering, or cleaning changes before rerunning analysis.
- Use `Experiment Run Breakdown.xlsx` as the main reference for experiment setup.

## Project status

This repository is currently being organized for paper development, result sharing, and reproducibility.
