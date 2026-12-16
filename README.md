## Computational analysis

Two Jupyter notebooks (`.ipynb`) are provided in the repository root.
Both use the metabolic model stored in [`data/core_pox.json`](data/core_pox.json).

### Main analysis

[`pyruvate_knockdown_noAcetate.ipynb`](pyruvate_knockdown_noAcetate.ipynb)
contains the computational analysis described in the revised manuscript.

Run the notebook from top to bottom to generate and display the following plots:

- **Figure 4A** – minimum pyruvate secretion for each of the 26 reaction knockout combinations.
- **Supplementary figure** – effect of oxygen availability on minimum pyruvate secretion in the five-reaction knockout.

The notebook also includes the calculation of the maximum theoretical yield of L-alanine from TPA using flux balance analysis (FBA).

### Previous analysis

A second notebook is provided for transparency and to facilitate peer review.
It contains a revised implementation of the original growth-maximization-based analysis, with fixed TPA uptake and bounded acetate uptake.

This analysis has been superseded by the approach described in the revised manuscript and is retained for reference only.
