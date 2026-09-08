# Classification
Classification involves assigning data to specific labels. For example, predicting if a set of molecules under given conditions will react with each other (labels would be they do react or they don't react). Another example would be predicting what secondary structure a segment of amino acids folds into (alpha helix, beta sheet, random coil). Classifiers can also be made for continuous data by setting a threshold - for example setting a threshold where a compound is considered soluble if it is more soluble than the threshold and then classifying compounds as soluble or not. The different types of classification can be broken down into:
- Binary - two possible classes
- Multiclass - more than two classes but only one class per data point
- Multilabel - data point can have more than one label
- Hierarchical - there are subclasses within classes
AI models can be used to predict labels for all of these cases.
# Featurization
The models need to predict the class label from some information about the data. The chosen information is commonly referred to as features and the process of extracting these features from the data is called featurization. The choice of features plays a large role in the downstream accuracy of models trained on the features because only features that are predictive of the label will contribute to an accurate model. In future lessons we will talk about strategies for analyzing your data to choose the best features. Expert knowledge is also important in choosing features. Chemists and biologists will have an intuition for what features will be most predictive in various chemistry of biology problems. Some common featurization strategies are:
- Molecular descriptors (e.g. number of H-bond donor/acceptors, molecular weight, etc.)
- Molecular fingerprints
- One hot encoding (especially for nucleic acid or protein sequences)

One hot encoding involves representing a sequence as a matrix of size NxL where N is the number of possible characters in the sequence and L is the length of the sequence. For example for a protein sequence of only canonical amino acids N=20. A 1 will be present if that position in the sequence is the corresponding character, and 0s will be used to fill the rest of the matrix. You could also simplify this representation - for example classify amino acids by their properties (hydrophobic, hydrophilic, positive charge, negative charge, aromatic) and then one hot encode on these properties for a 5xL matrix.
<br/>
In cases where features are nonbinary (e.g. continuous or integers) it can be helpful for model performance to scale or normalize them. This will be discussed in the future.
# Training
# Classifiers
## K Nearest Neighbors
## Logistic Regression
## Support Vector Machine Classifier
## Decision Tree, Random Forest, and Variations
# Hyperparameters
# Test/validation/test Splits and Overfitting
# Metrics for Assessing Classifiers
# Example code
Example code for a chemistry example can be found in the github or accessed through the following Colab: https://colab.research.google.com/github/aswalker-lab/AIChemBiochem/blob/main/3_Classifiers/3a%20Classifiers%20for%20Chemistry.ipynb
<br/>
You will need to upload the delaney csv file