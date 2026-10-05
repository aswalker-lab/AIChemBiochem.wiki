# Python libraries for neural networks
Scikit-learn has some support for neural networks, especially the type of basic fully connected feed forward network we will discuss today. But customization is very limited so it isn't useful if you want to create a neural network that is very optimized for your data. Good alternatives are PyTorch, TensorFlow, and Keras. All three are valid options. PyTorch and TensorFlow offer the most customizability. Keras is more user friendly for beginners and is built on top of PyTorch or TensorFlow. It offers less customizability but you can always do the customization in TensorFlow/PyTorch and then use that in Keras. PyTorch is very commonly used in biology or chemistry applications so we will use PyTorch in this class.
# Fully connected feed forward networks
Fully connected feed forward neural networks are made up of an input layer, one or more hidden layers, and an output layer where the outputs of every node in a layer feeds into every node in the next layer. Sometimes these layers are also referred to as dense or linear layers. The input layer is made up of your features and the output layer is the size of what you are trying to predict. With neural networks you can predict multiple things at the same time, which can be useful and improve performance if the tasks are related. For now we will stick to a single prediction for either binary classification or a single regression task so our output layer will have a size of 1. The hidden layers are responsible for processing the information in the data so that the representation in the hidden layers is useful for predicting the target.
<br/>
Each node will have weights associated with it, each weight is multiplied by it's corresponding input term and the values are summed. The nodes also optionally include a bias term which is added to this sum without being multiplied by an input, this is similar to an intercept value in a linear regression. A bias term is included by default for linear layers in PyTorch. Therefore if we have a node with three inputs this sum will be:
<br/>
$z = w_1X_1 + w_2X_2 + w_3X_3 + b$
<br/>
The weights and bias terms are parameters because they are what will be fit to optimize our neural network's performance.
# Activation functions
# Backpropagation
# Vanishing and exploding gradients
# Weight initialization
# Optimizer and learning rate
# Output layer and loss
# Tracking training progress
# Dropout layers
# Choosing hyperparameters and model optimization
# Example Code
https://colab.research.google.com/github/aswalker-lab/AIChemBiochem/blob/main/7_Neural_networks/Chemistry_neural_networks.ipynb