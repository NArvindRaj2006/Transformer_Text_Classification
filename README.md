# Transformer Text Classification with Student-Designed Attention Pooling

Implements scaled dot-product attention, multi-head self-attention, sinusoidal positional encoding, a Transformer encoder block with padding masks, and an IMDB sentiment classifier.

## Models compared
- 1D CNN baseline
- Transformer with masked mean pooling
- Transformer with learnable attention pooling (student-designed extension)

## Evaluation
Accuracy, macro-F1, parameter count, training time, and peak GPU memory when a compatible GPU is available. CPU-only runs report GPU memory as unavailable.

## Run on Windows
```powershell
python -m venv .venv
.venv\\Scripts\\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
jupyter lab
```
Open `Transformer_Text_Classification.ipynb` and run all cells. TensorFlow downloads IMDB on first use.

## Files
- `Transformer_Text_Classification.ipynb`: complete implementation and experiments
- `requirements.txt`: dependencies
- `artifacts/`: generated comparison tables, predictions, model files, and configuration after running the notebook
