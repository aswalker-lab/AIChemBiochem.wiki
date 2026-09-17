# What is regression?
In regression, we are trying to predict a continuous value from the features. Models are fit to minimize the difference between predicted and actual values.
# Regression methods
As with classification, there are many different regression methods. We will go through some of the most common ones that are available through scikit-learn.
## Linear regression
Linear regression is fit by minimizing the residual sum of squares.
<br/>
Residual sum of squares:
<br/>
$$\underset{\omega}{min}||X\omega-y||^2_2$$
<br/>
This is the same as linear regression that you've learned before (e.g. fitting y=mx+b) but here we have multiple ms ($\omega$) and multiple x values.
## Support vector regression
## Trees
# Assessing regression model accuracy
# Ridge and Lasso penalties
# Example code
https://colab.research.google.com/github/aswalker-lab/AIChemBiochem/blob/main/4_Regression/Regression%20for%20Chemistry.ipynb
<br/> You will need to upload the delaney dataset.