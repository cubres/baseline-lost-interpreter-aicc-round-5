# Lost Interpreter: recovering a hidden instruction set

A solution for the Kaggle task Lost Interpreter (AICC round 5). Each row is a short program in an unknown language of `OP` instructions, with its output. The notebook is an interpreter whose rules were worked out from those examples. It uses no machine learning.

## Result

The interpreter reproduces all 20,000 training outputs, with 0 mismatches.

It keeps one integer variable and a program counter. `OP1` and `OP3` are absolute jumps that each work only once.

## What is here

| File | Contents |
|---|---|
| [baseline-lost-interpreter-aicc-round-5.ipynb](baseline-lost-interpreter-aicc-round-5.ipynb) | The interpreter, its check and the submission |
| [train.csv](train.csv), [test.csv](test.csv) | Competition data |
| [submission.csv](submission.csv) | Generated predictions |
| [kernel-metadata.json](kernel-metadata.json) | Kaggle kernel settings |

## How to run

```bash
pip install numpy pandas jupyter
jupyter notebook baseline-lost-interpreter-aicc-round-5.ipynb
```

Run all cells with `train.csv` and `test.csv` next to the notebook. It checks the interpreter on `train.csv` and writes `submission.csv`.
