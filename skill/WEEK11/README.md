# WEEK 11 – GPT-2 Sampling Parameter Experiment

## Aim
Study how sampling parameters affect text generation by running GPT-2 against a small golden prompt set and recording the generated responses and generation times.

## Parameters tested
- **Temperature:** 0.2, 0.5, 0.7, 1.0, 1.2
- **Top-k:** 5, 20, 50
- **Top-p:** 0.50, 0.80, 0.95

The experiment uses 5 prompts and all combinations of the parameter values, producing **225 generations**.

## Files
- `week11.py` – loads GPT-2, runs the parameter sweep, and exports the results.
- `requirements.txt` – Python dependencies.
- `sampling_sweep_results.csv` – generated automatically after a successful run.

## Setup
Python 3.10 or newer is recommended. Open PowerShell in this WEEK11 folder:

```powershell
python -m pip install -r requirements.txt
```

## Run
```powershell
python week11.py
```

The first run downloads the GPT-2 model from Hugging Face and requires an internet connection. Execution time depends on your CPU/GPU and available memory. A CUDA-compatible GPU is used automatically when available; otherwise the script runs on CPU.

## Output
The script prints progress for each generation and saves `sampling_sweep_results.csv` with:
- Prompt ID and prompt
- Expected response characteristics
- Temperature, Top-k and Top-p values
- Generated response
- Generation time in seconds
- Blank reviewer fields for failure type, severity, quality score and comments

## Interpretation
- Lower temperature generally makes token selection more predictable.
- Higher temperature generally increases output variation.
- Top-k limits candidate tokens to the k most likely options.
- Top-p uses a cumulative probability threshold to select candidate tokens.

The effects of Top-k and Top-p are combined in this experiment. Compare outputs across configurations rather than assuming one setting is universally best.

## Important note
The CSV is created by running the experiment; it is not pre-filled with invented model outputs. Review the generated responses and complete the reviewer fields before using them as evaluation labels.
