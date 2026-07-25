# RNA 3D Structure Prediction with BiLSTM

Predicts per-residue 3D coordinates of RNA molecules from nucleotide sequence using a bidirectional LSTM (BiLSTM) model. Built as a learning project on the [Stanford RNA 3D Folding Kaggle competition](https://www.kaggle.com/competitions/stanford-rna-3d-folding).

## Model

Embedding + 2-layer BiLSTM + linear head. Takes a nucleotide sequence as input and outputs (x, y, z) coordinates for up to 5 structural models per residue.

## Input Format

Two CSV files are required (available from the Kaggle competition page):

**`train_sequences.csv`** — one row per RNA target:

| Column | Description |
|--------|-------------|
| `target_id` | Unique RNA identifier (e.g. `4TNA`) |
| `sequence` | Nucleotide sequence string (A/C/G/U) |

**`train_labels.csv`** — one row per residue:

| Column | Description |
|--------|-------------|
| `ID` | `<target_id>_<resid>` (e.g. `157D_1_1`) |
| `resname` | Nucleotide identity (A/C/G/U) |
| `resid` | Residue index (1-based) |
| `x_1, y_1, z_1` | 3D coordinates for structural model 1 (up to model 5) |

Place both files in a directory named `stanford-rna-3d-folding/` alongside the notebook before running.
