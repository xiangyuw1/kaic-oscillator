# Systems Biology HW4 - Agent Guide

## Repository Structure

```
hw4/
├── hw4.ipynb              # Main Jupyter notebook (source of truth)
├── tex/                   # LaTeX version (auto-generated from notebook)
│   ├── hw4.tex
│   └── output_*.png       # Plot images for LaTeX
├── md/                    # Markdown version (auto-generated from notebook)
│   ├── hw4.md
│   └── output_*.png       # Plot images for Markdown
├── *.pdf                  # Reference papers for literature analysis
└── AGENTS.md              # This file
```

## Key Facts

- **Single-notebook repository**: All work is in `hw4.ipynb`
- **No build system**: LaTeX/Markdown are generated exports, not manually maintained
- **No tests or CI**: Academic homework, not production code
- **Dependencies**: `numpy`, `scipy` (odeint), `matplotlib`, `jupyter`

## Working in This Repo

1. **Edit the notebook** (`hw4.ipynb`) - this is the canonical source
2. **Regenerate exports** if needed:
   - LaTeX: `jupyter nbconvert --to latex hw4.ipynb --output-dir tex`
   - Markdown: `jupyter nbconvert --to markdown hw4.ipynb --output-dir md`
3. **Reference papers** are read-only PDFs for the literature review section

## Content Overview

**Topics covered:**

- Negative feedback loops (autoregulation, integral feedback, KaiC oscillations)
- Literature analysis of ordered phosphorylation in circadian clock
- ODE simulation of protein phosphorylation dynamics
