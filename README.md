# Data science case studies for chemical engineering courses

Teaching notebooks for

> T. Gustke and Y. A. Liu, "Science-Guided Machine Learning in Process Industries: Advances, Education, and Workforce Development," submitted to *AIChE Journal*.

## Notebooks

The four notebooks pair a data science method with the first-principles idea it most resembles. They generate their own synthetic data, use fixed random seeds, and run from top to bottom in under a minute. The printed numbers match Supporting Information Sections S1 to S4 of the article, which also contain learning goals and discussion questions.

| Notebook | Course | Topic |
|---|---|---|
| `S1_BuckinghamPi_PCA.ipynb` | Fluid mechanics or transport | Buckingham Pi and principal component analysis |
| `S2_Kinetics_TheoryAndDiscovery.ipynb` | Reaction engineering | Arrhenius regression, reparameterization, and finding a missing reaction |
| `S3_DME_PlantwideDesign.ipynb` | Senior design | Plantwide design sensitivity for a dimethyl ether process |
| `S4_DataReconciliation_Projection.ipynb` | Material balances or laboratory | Data reconciliation as a projection |

In S3, the Aspen Plus results are entered as numbers, so Aspen Plus is not needed. The Aspen Plus files are available from the corresponding author on request.

## Installation

    pip install -r requirements.txt
    jupyter notebook

Open a notebook and choose Run All.

## License and citation

The code is released under the MIT License (see `LICENSE`). Please cite the article if you use this material (see `CITATION.cff`). Contact: design@vt.edu
