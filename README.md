# AML Take-home Assignment 1 (variant 3027)

a=3, b=0, c=2, d=7, seed s=3027, hidden size H=170.

## Files
- `AML_A1_V3027.ipynb`: code, outputs and conclusions (Parts B)
- `experiments.csv`: log of training runs (restored from the notebook's last cell output)
- `requirements.txt`: dependencies

## How to run
```
pip install -r requirements.txt
jupyter notebook AML_A1_V3027.ipynb
```
Run all cells. GTSRB is downloaded automatically into `data/`. A GPU is needed in practice for section B3.

## Results
| Model | Test accuracy |
|---|---|
| MLP (NumPy) | 84.28% |
| CNN (NumPy) | 94.92% |
| WRN ensemble (PyTorch) | 99.86% |

## Use of AI
The notebook code, the Part A solutions and the written conclusions were produced with the help of an AI assistant (Claude). I ran the experiments myself.