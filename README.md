# Facebook100 Network Analysis and Graph Learning

Course Project - Network Science and Graph Learning (NET 4103 / 7431)
Telecom SudParis - Institut Polytechnique de Paris

This repository contains code and results for a network science project based on the Facebook100 dataset.
It includes: (1) basic network analysis, (2) assortativity analysis, (3) link prediction,
(4) label propagation for missing attributes, and (5) community detection and attribute alignment.

------------------------------------------------------------
1. Project Overview
------------------------------------------------------------

Goal:
Study structural properties and social mechanisms in early Facebook university networks (snapshot in 2005).

Main tasks:
- Degree distribution analysis (Caltech, MIT, Johns Hopkins)
- Clustering (global transitivity) and mean local clustering
- Edge density and sparsity discussion
- Assortativity across many networks for:
  * student/faculty status
  * major (major_index)
  * degree
  * dorm
  * gender
- Link prediction metrics implemented from scratch:
  * Common Neighbors
  * Jaccard Index
  * Adamic-Adar
  Evaluation with edge removal and Precision@k / Recall@k
- Label propagation for missing node attributes (dorm, major, gender)
- Community detection and attribute alignment using NMI / ARI

------------------------------------------------------------
2. Repository Structure (suggested)
------------------------------------------------------------

.
|-- data/
|   |-- facebook100/              (not included if restricted)
|
|-- src/
|   |-- network_analysis.py       Degree distribution, clustering, density
|   |-- assortativity.py          Assortativity computation and plots
|   |-- link_prediction.py        CN / Jaccard / Adamic-Adar (from scratch)
|   |-- evaluation.py             Precision@k / Recall@k evaluation
|   |-- label_propagation.py      Label propagation for missing attributes
|   |-- community_detection.py    Modularity and LPA communities + NMI/ARI
|
|-- figures/
|   |-- degree_distributions/
|   |-- assortativity/
|   |-- link_prediction/
|   |-- communities/
|
|-- report/
|   |-- Project_Report.pdf
|
|-- requirements.txt
`-- README.md

------------------------------------------------------------
3. Methods Summary
------------------------------------------------------------

(1) Social Network Analysis
- Degree distributions plotted on log-log scale
- Global clustering coefficient (transitivity)
- Mean local clustering coefficient
- Edge density:
  density = 2m / (n(n-1))
Key observation: networks are sparse but highly clustered.

(2) Assortativity Analysis
Computed assortativity for:
- status (student/faculty)
- major (major_index)
- degree
- dorm
- gender
For each attribute:
- assortativity vs network size (log-linear axes)
- distribution plot (histogram/density)
Key observation: dorm and status show strong homophily; gender is near neutral.

(3) Link Prediction
Metrics implemented from scratch:
- Common Neighbors
- Jaccard Index
- Adamic-Adar
Evaluation protocol:
- randomly remove fraction f in {0.05, 0.10, 0.15, 0.20}
- compute scores for node pairs and rank predicted edges
- compute Precision@k and Recall@k for k in {50, 100, 200, 300, 400}
Key observation: Adamic-Adar and Common Neighbors outperform Jaccard in most networks.

(4) Label Propagation
Semi-supervised label propagation used to infer missing node attributes:
- dorm
- major (major_index)
- gender
Evaluation:
- remove 10%, 20%, 30% labels
- report Accuracy and MAE (MAE is less meaningful for categorical integer encodings)
Key observation: gender is easiest to recover, major is hardest.

(5) Community Detection
Algorithms:
- Greedy Modularity Maximization
- Asynchronous Label Propagation (LPA)
Attribute alignment:
- Normalized Mutual Information (NMI)
- Adjusted Rand Index (ARI)
Key observation: dominant attributes vary by university (e.g., dorm for Caltech, year for larger universities).

------------------------------------------------------------
4. Dataset
------------------------------------------------------------

This project uses the Facebook100 dataset (not included here if restricted by licensing/course policy).
Please obtain the dataset from the official course source or authorized distribution.

Reference:
A. L. Traud, P. J. Mucha, M. A. Porter, "Social structure of Facebook networks", Physica A (2012).

------------------------------------------------------------
5. Reproducibility
------------------------------------------------------------

Create an environment and install dependencies:
- Python 3.9+ recommended
- pip install -r requirements.txt

Example commands (adjust to your filenames/scripts):
- python src/network_analysis.py
- python src/assortativity.py
- python src/evaluation.py
- python src/label_propagation.py
- python src/community_detection.py

Outputs:
- figures saved under ./figures/
- report saved under ./report/

------------------------------------------------------------
6. Notes
------------------------------------------------------------

- Link prediction metrics are implemented without using NetworkX built-in predictors.
- For categorical labels encoded as integers (dorm/major_index), MAE reflects index distance, not semantic distance.

------------------------------------------------------------
7. License
------------------------------------------------------------

Academic and educational use only.

