# WEEK 10 – Comparative Study of Transformer Models

## Aim
Compare three transformer architectures:
- **BERT** – encoder-only model.
- **GPT-2** – decoder-only model.
- **FLAN-T5** – encoder-decoder model.

The practical runs common NLP tasks on all three models and records their outputs and execution times.

## Tasks covered
1. Factual completion
2. Question answering
3. Text generation
4. Sentiment understanding
5. Summarisation

## Files
- `transformer_comparison.py` – loads the three pretrained models, runs the test cases, prints a comparison table, and saves the results.
- `requirements.txt` – Python dependencies.
- `transformer_comparison_results.csv` – generated automatically after a successful run; it is not included until produced locally.

## Requirements
- Python 3.10 or newer recommended.
- Internet connection for the initial download of pretrained models.
- Sufficient RAM and disk space for the model files.
- A CUDA-compatible GPU is optional; the script uses CPU when CUDA is unavailable.

## Setup (Windows PowerShell)

Open a terminal in the WEEK10 folder and run:

```powershell
python -m pip install -r requirements.txt
```

## Run

```powershell
python transformer_comparison.py
```

The first run downloads `bert-base-uncased`, `gpt2`, and `google/flan-t5-base` from Hugging Face. Model downloads and inference may take several minutes, especially on CPU.

## Output
The program:
- Prints the selected device (GPU or CPU).
- Displays each model's output for every task.
- Measures inference time for each model and task.
- Prints a final comparison table.
- Saves the collected outputs and timings to `transformer_comparison_results.csv` in the current folder.

## Interpretation
BERT uses a masked-token objective and bidirectional context, so this practical uses the fill-mask task for its predictions. GPT-2 generates text autoregressively from a prompt. FLAN-T5 uses an encoder-decoder text-to-text approach and follows task instructions. Their outputs should be interpreted in light of these different architectures and task interfaces; the timings are hardware- and environment-dependent.

## Note
Execution time can vary with CPU/GPU availability, model download status, system memory, and software versions. The CSV is created only after the script completes successfully.
