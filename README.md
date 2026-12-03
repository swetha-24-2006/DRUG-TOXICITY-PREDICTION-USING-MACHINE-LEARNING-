# DRUG-TOXICITY-PREDICTION-USING-MACHINE-LEARNING-
Drug toxicity prediction using machine learning with the Tox21 data set. This project employs the techniques of data pre-processing and classification through the use of Random Forest to predict toxic compounds and toxicity risks in biological pathways.

**Objectives**

Predict the toxicity of chemical compounds.

Identify potentially harmful biological pathway activities.

Estimate toxicity probability and risk levels.

Analyze important features influencing toxicity.

Support early-stage drug safety assessment.

**Dataset**

Tox21 Dataset

The dataset contains chemical compounds and their biological pathway activity information.

**Key components:**

SMILES: Chemical structure representation.

Nuclear Receptor (NR) pathways.

Stress Response (SR) pathways.

Binary pathway activation values.

**Technologies Used**

Python

Pandas

NumPy

Scikit-learn

Matplotlib

Seaborn

RDKit

**Methodology**

Data Preprocessing: Handle missing values, convert data into numeric format, and prepare features.

Feature Selection: Select biological pathway activity columns.

Target Variable Creation: Classify compounds with three or more activated pathways as Toxic (1), and the remaining compounds as Non-Toxic (0).

Model Training: Implement a Random Forest Classifier with 200 estimators and balanced class weights.

Model Evaluation: Evaluate using accuracy, precision, recall, F1-score, confusion matrix, ROC curve, and AUC.

Prediction: Apply a classification probability threshold of 0.6.

Feature Analysis: Identify important biological pathways using feature importance scores.

Advanced Analysis: Generate toxicity stages, risk levels, safety scores, and affected system information.

**Key Features**

Toxicity and non-toxicity classification.

Toxicity probability estimation.

Mild, Moderate, and Severe toxicity stages.

Low, Medium, and High risk classification.

Safety score calculation.

Biological pathway importance analysis.

Correlation heatmap visualization.

Chemical structure visualization using RDKit.

User input-based toxicity prediction.

**Model Performance**

**Metric**

**Result**

**Accuracy**

99.49%

Toxic Class Precision

0.99

Toxic Class Recall

0.96

Toxic Class F1-Score

0.97

**AUC**
1.00

**Dataset Class Distribution**

Non-Toxic: 7,027

Toxic: 804

**Visualizations**
**The project generates the following visualizations:**

Confusion Matrix

ROC Curve

Feature Importance Graph

Correlation Heatmap

Toxicity Probability Graph

Chemical Structure Visualization

**Future Enhancements**

Integrate real-world drug databases.

Optimize model parameters using Grid Search.

Incorporate molecular descriptors and fingerprints.

Develop a web application using Flask or Django.

Explore deep learning approaches.

**Disclaimer:**
This project is developed for academic and research purposes. Predictions are computational estimates and should not be considered a substitute for laboratory toxicity testing or professional medical assessment.


**Institution: Vellore Institute of Technology (VIT)**

**References**
Huang et al. (2015) – Tox21 toxicity prediction research.

Mayr et al. (2015) – DeepTox.

Tox21 Dataset – US EPA / NIH.

Research literature on Random Forest and QSAR models.
