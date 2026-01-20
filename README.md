📊 Facebook100 Network Analysis & Graph Learning
Course Project — Network Science and Graph Learning (NET 4103 / 7431)
Télécom SudParis · Institut Polytechnique de Paris
This repository contains the full implementation and analysis for a network science project based on the Facebook100 dataset.
The project combines empirical network analysis, assortativity studies, link prediction, label propagation, and community detection, following both theoretical foundations and experimental evaluation.
📌 Project Overview
The objective of this project is to study structural properties and social mechanisms in early Facebook university networks by:
Characterizing network topology and degree heterogeneity
Analyzing assortative mixing by structural and semantic attributes
Evaluating classical local link prediction algorithms
Recovering missing node attributes via label propagation
Investigating community formation and its alignment with real-world attributes
The analysis is performed on multiple university graphs from the Facebook100 dataset, a snapshot of Facebook friendship networks from 2005.
📂 Repository Structure
.
├── data/
│   └── facebook100/          # Facebook100 .gml files (not included if restricted)
│
├── src/
│   ├── network_analysis.py   # Degree, clustering, density analysis
│   ├── assortativity.py      # Assortativity computation & visualization
│   ├── link_prediction.py    # CN / Jaccard / Adamic-Adar implementations
│   ├── evaluation.py         # Precision@k / Recall@k evaluation
│   ├── label_propagation.py  # Semi-supervised label propagation
│   └── community_detection.py# Modularity & LPA community detection
│
├── figures/
│   ├── degree_distributions/
│   ├── assortativity/
│   ├── link_prediction/
│   └── communities/
│
├── report/
│   └── Project_Report.pdf    # Final written report
│
├── requirements.txt
└── README.md
🔍 Methods & Experiments
1️⃣ Social Network Analysis
Degree distribution (log–log scale)
Global clustering coefficient (transitivity)
Mean local clustering coefficient
Edge density and sparsity analysis
Key insight:
All networks are sparse yet highly clustered, exhibiting strong triadic closure typical of social networks.
2️⃣ Assortativity Analysis
Assortativity is evaluated for:
Degree
Student / Faculty status
Dorm
Major
Gender
For each attribute:
Scatter plot: assortativity vs. network size
Distribution plot of assortativity values
Key insight:
Offline institutional and spatial attributes (dorm, status) dominate online friendship formation, while gender shows near-neutral assortativity.
3️⃣ Link Prediction
Implemented from scratch:
Common Neighbors
Jaccard Index
Adamic–Adar
Evaluation protocol:
Random edge removal (5–20%)
Precision@k and Recall@k (k = 50–400)
Key insight:
Adamic–Adar consistently outperforms other local predictors, highlighting the importance of down-weighting high-degree neighbors.
4️⃣ Label Propagation
A semi-supervised label propagation algorithm is implemented to infer missing node attributes:
Dorm
Major
Gender
Evaluation:
10%, 20%, 30% label removal
Accuracy and Mean Absolute Error (MAE)
Key insight:
Prediction accuracy strongly depends on label homophily and label cardinality.
Gender is easiest to recover, major is the hardest.
5️⃣ Community Detection
Algorithms:
Greedy Modularity Maximization
Asynchronous Label Propagation
Alignment with attributes measured using:
Normalized Mutual Information (NMI)
Adjusted Rand Index (ARI)
Key insight:
Community structure is institution-dependent:
Dorm dominates in small residential colleges (e.g., Caltech)
Class year dominates in large universities (e.g., MIT, Texas)
🛠️ Technologies Used
Python 3
NetworkX
NumPy
Matplotlib / Seaborn
scikit-learn
PyTorch (label propagation)
📊 Dataset
This project uses the Facebook100 dataset:
Traud et al., Social structure of Facebook networks, Physica A, 2012
https://arxiv.org/abs/1102.2166
⚠️ Due to licensing restrictions, the dataset is not included in this repository.
Please obtain it from the official source or course GitHub Classroom.
📚 References
Clauset et al., Assembling the Facebook, WebSci 2015
Traud et al., Comparing community structure, SIAM Review 2011
Liben-Nowell & Kleinberg, The link prediction problem, CIKM 2003
Bhagat et al., Node classification in social networks, 2011
✅ Key Takeaways
Social networks are sparse but highly clustered
Offline context strongly shapes online friendships
Local link prediction benefits from degree-aware weighting
Label propagation effectiveness depends on homophily
Community structure reflects institutional organization
📄 License
This project is released for academic and educational purposes only.
