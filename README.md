# Systems Biology HW4

Homework 4 for Systems Biology course - Analysis of KaiC phosphorylation oscillator.

## Contents

- `hw4.ipynb` - Main Jupyter notebook with analysis
- `hw4.pdf` - Generated PDF report
- `hw4.tex` - LaTeX source
- `*.pdf` - Reference papers

## Requirements

- Python 3.8+
- numpy
- scipy
- matplotlib
- jupyter

## Usage

```bash
pip install numpy scipy matplotlib jupyter
jupyter notebook hw4.ipynb
```

## Generate PDF

```bash
jupyter nbconvert --to pdf hw4.ipynb
```

Or with XeTeX (for Unicode support):
```bash
jupyter nbconvert --to latex hw4.ipynb
xelatex hw4.tex
xelatex hw4.tex
```
