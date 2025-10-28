This project uses a Deep Learning Regression Model built with TensorFlow and Keras to predict housing prices in Boston based on various features such as crime rate, number of rooms, accessibility to highways, and more.
The model learns the relationship between housing features and median house prices using the Boston Housing Dataset from Keras.

Features

Uses TensorFlow/Keras for building and training the neural network

StandardScaler normalization to improve training performance

EarlyStopping callback to prevent overfitting

Visualization of:

Actual vs Predicted house prices (scatter plot)

True vs Predicted price comparison (line plot)

Training vs Validation loss over epochs


Model Architecture

Input Layer → 13 features

Hidden Layer 1 → 128 neurons (ReLU)

Hidden Layer 2 → 64 neurons (ReLU)

Output Layer → 1 neuron (Linear activation for regression)

Loss: Mean Squared Error (MSE)
Metric: Mean Absolute Error (MAE)
Optimizer: Adam



Dataset

The Boston Housing Dataset is a classic regression dataset included with Keras.
It contains:

404 training samples

102 testing samples

13 numerical input features

Target: Median value of owner-occupied homes in $1000s



Results

The model achieves a low Mean Absolute Error (MAE), meaning predictions are close to true values.

Visualization plots help analyze model accuracy and performance.

Metric	Description	Example Result
Loss (MSE)	Mean Squared Error on test set	~12.4
MAE	Mean Absolute Error on test set	~2.3
