# ANN, ReLU, and Neural Network Mathematical Formulas

# 1. What is ANN?

ANN stands for Artificial Neural Network.

An ANN is a machine learning model inspired by the human brain. It consists of interconnected nodes called neurons that process information and learn patterns from data.

ANNs are used for:
- Fraud detection.
- Predictive analytics.
- Image recognition.
- Classification.
- Regression.
- Natural Language Processing.

### ANN Architecture

An ANN generally consists of three types of layers:

1. Input Layer
2. Hidden Layer(s)
3. Output Layer

Example:

Input Features → Hidden Layers → Output Prediction

### Example: Bank Fraud Detection

Input features:
- Transaction amount.
- Location.
- Transaction frequency.
- Merchant information.

The ANN processes these features and predicts:

Fraud = 1 or Legitimate = 0.

---

# 2. What is a Neuron?

A neuron is the basic computational unit of an ANN.

It receives inputs, multiplies them by weights, adds a bias, and applies an activation function.

### Formula

z = (x1 × w1) + (x2 × w2) + b

Where:

- x1, x2 = Input values.
- w1, w2 = Weights.
- b = Bias.
- z = Weighted sum.

The activation function is then applied:

Output = f(z)

### Numerical Example

Suppose:

- x1 = 2
- x2 = 3
- w1 = 0.5
- w2 = 0.4
- b = 0.1

Calculation:

z = (2 × 0.5) + (3 × 0.4) + 0.1

z = 1 + 1.2 + 0.1

z = 2.3

The activation function receives 2.3.

---

# 3. What is ReLU?

ReLU stands for Rectified Linear Unit.

It is an activation function commonly used in hidden layers of neural networks.

It introduces non-linearity into the network.

### ReLU Formula

ReLU(x) = max(0, x)

This means:

- If input is negative, output is 0.
- If input is positive, output is the same value.
- If input is 0, output is 0.

### Examples

| Input | ReLU Output |
|---:|---:|
| -5 | 0 |
| -2 | 0 |
| 0 | 0 |
| 2 | 2 |
| 5 | 5 |
| 10 | 10 |

### Python Example

```python
def relu(x):
    return max(0, x)

print(relu(-5))  # 0
print(relu(5))   # 5
```

### Why is ReLU used?

1. Simple to calculate.
2. Computationally efficient.
3. Helps introduce non-linearity.
4. Often helps reduce the vanishing gradient problem compared with sigmoid or tanh in deep hidden layers.

---

# 4. What is Sigmoid?

Sigmoid is an activation function that converts a numerical value into a value between 0 and 1.

### Formula

Sigmoid(x) = 1 / (1 + e^(-x))

### Examples

| Input | Approximate Output |
|---:|---:|
| -5 | 0.0067 |
| -2 | 0.1192 |
| 0 | 0.5 |
| 2 | 0.8808 |
| 5 | 0.9933 |

### When is Sigmoid used?

Commonly used in the output layer of binary classification models.

Example:

Fraud probability = 0.92.

This means the model estimates a 92% probability of fraud, assuming the model's output is properly calibrated.

---

# 5. What is Tanh?

Tanh stands for Hyperbolic Tangent.

It converts input values into a range between -1 and +1.

### Formula

tanh(x) = (e^x - e^(-x)) / (e^x + e^(-x))

### Examples

| Input | Approximate Output |
|---:|---:|
| -2 | -0.964 |
| -1 | -0.762 |
| 0 | 0 |
| 1 | 0.762 |
| 2 | 0.964 |

It is sometimes used in neural networks, including certain recurrent architectures.

---

# 6. What is Softmax?

Softmax converts multiple output scores into probabilities that sum to 1.

It is commonly used for multi-class classification.

### Formula

Softmax(z_i) = e^(z_i) / Sum(e^(z_j))

### Example

Suppose a model predicts three categories:

- Stocks: Score 3
- Bonds: Score 2
- Commodities: Score 1

Softmax converts these scores into probabilities:

- Stocks: 66.5%
- Bonds: 24.5%
- Commodities: 9.0%

Total = 100%.

---

# 7. Important Activation Function Comparison

| Activation | Output Range | Common Usage |
|---|---|---|
| ReLU | 0 to infinity | Hidden layers |
| Sigmoid | 0 to 1 | Binary classification output |
| Tanh | -1 to +1 | Certain hidden layers |
| Softmax | 0 to 1, sums to 1 | Multi-class classification |
| GELU | -infinity to +infinity | Transformer networks |

---

# 8. What is Forward Propagation?

Forward propagation is the process of passing input data through the neural network to generate a prediction.

Steps:

1. Receive input features.
2. Multiply inputs by weights.
3. Add bias.
4. Apply activation function.
5. Pass output to the next layer.
6. Generate final prediction.

### Formula

z = Wx + b

a = f(z)

Where:

- W = Weight matrix.
- x = Input vector.
- b = Bias vector.
- f = Activation function.
- a = Output activation.

---

# 9. What is a Loss Function?

A loss function measures the difference between the actual output and predicted output.

The objective of training is to minimize the loss.

### Mean Squared Error (MSE)

Commonly used for regression.

Formula:

MSE = (1/n) × Sum((Actual - Predicted)^2)

Example:

Actual = 100

Predicted = 90

Squared error = (100 - 90)^2 = 100.

### Binary Cross-Entropy

Commonly used for binary classification.

Formula:

L = -[y log(p) + (1-y) log(1-p)]

Where:

- y = Actual label (0 or 1).
- p = Predicted probability.

A good prediction receives a lower loss than a poor prediction.

### Categorical Cross-Entropy

Used for multi-class classification.

Formula:

L = -Sum(y_i × log(p_i))

---

# 10. What is Backpropagation?

Backpropagation calculates gradients that show how the model's weights and biases contribute to prediction error.

It uses the chain rule of calculus.

Steps:

1. Perform forward propagation.
2. Calculate loss.
3. Calculate gradients.
4. Propagate gradients backward.
5. Update weights.
6. Repeat training.

### Important Formula

Gradient of Loss with respect to Weight:

∂L / ∂w

This tells us how much the loss changes when a weight changes.

---

# 11. What is Gradient Descent?

Gradient descent is an optimization algorithm that updates weights to reduce the loss function.

### Formula

New Weight = Old Weight - Learning Rate × Gradient

Or:

w_new = w_old - η × (∂L/∂w)

Where:

- w = Weight.
- η = Learning rate.
- ∂L/∂w = Gradient of loss with respect to weight.

### Numerical Example

Suppose:

- Old weight = 0.8
- Learning rate = 0.1
- Gradient = 0.5

New weight:

= 0.8 - (0.1 × 0.5)

= 0.75

The weight changes from 0.8 to 0.75.

---

# 12. What is the Derivative of ReLU?

The derivative helps backpropagation calculate gradients.

### Formula

ReLU'(x) = 0 when x is less than 0.

ReLU'(x) = 1 when x is greater than 0.

At x = 0, implementations typically choose a subgradient of 0.

| Input | ReLU Derivative |
|---:|---:|
| -5 | 0 |
| -2 | 0 |
| 0 | Usually 0 |
| 2 | 1 |
| 5 | 1 |

This is why ReLU is computationally efficient during backpropagation.

---

# 13. What is an Epoch and Batch Size?

### Epoch

One complete pass through the entire training dataset.

### Batch Size

The number of training records processed before an optimizer update.

Example:

- Training dataset = 10,000 records.
- Batch size = 100.
- Batches per epoch = 100.

If training runs for 10 epochs:

Total batch updates = 1,000.

---

# 14. What is Overfitting?

Overfitting happens when a model learns training data too closely and performs poorly on unseen data.

Solutions:
- Dropout.
- L1 and L2 regularization.
- Early stopping.
- More training data.
- Data augmentation.

# 15. What is the Difference Between ANN and Deep Learning?

| ANN | Deep Learning |
|---|---|
| Artificial neural network is a broad family of models | Uses neural networks with multiple layers |
| Can have one or more hidden layers | Typically uses multiple layers |
| Can be relatively simple | Can be highly complex |
| Used for classification and regression | Used for complex tasks such as vision and language |

An ANN with multiple hidden layers can be considered a deep neural network.

---

# 16. Important Neural Network Formulas – Quick Revision

| Concept | Formula |
|---|---|
| Neuron weighted sum | z = Wx + b |
| Neuron output | a = f(z) |
| ReLU | max(0, x) |
| Sigmoid | 1 / (1 + e^(-x)) |
| Tanh | (e^x - e^(-x)) / (e^x + e^(-x)) |
| Softmax | e^(z_i) / Sum(e^(z_j)) |
| MSE | (1/n) × Sum((y - ŷ)^2) |
| Binary Cross-Entropy | -[y log(p) + (1-y) log(1-p)] |
| Gradient Descent | w = w - η × ∂L/∂w |

---

# 17. Interview Questions and Answers

### Q1. What is ANN?

ANN stands for Artificial Neural Network. It is a machine learning model consisting of interconnected neurons that learn patterns from data.

### Q2. What is ReLU?

ReLU stands for Rectified Linear Unit. It is an activation function that returns zero for negative values and returns the input for positive values.

### Q3. Why do we need activation functions?

Activation functions introduce non-linearity, allowing neural networks to learn complex patterns.

### Q4. What is the difference between ReLU and Sigmoid?

ReLU returns zero for negative values and the input for positive values. Sigmoid maps input values between zero and one and is commonly used for binary classification outputs.

### Q5. What is backpropagation?

Backpropagation calculates gradients of the loss function with respect to network parameters so that weights can be updated to improve predictions.

### Q6. What is gradient descent?

Gradient descent is an optimization algorithm that updates model weights in the direction that reduces the loss.

### Q7. What is the difference between forward propagation and backpropagation?

Forward propagation generates predictions. Backpropagation calculates gradients to improve the model's parameters.

### Q8. What is the purpose of a loss function?

A loss function measures how far the model's prediction is from the actual value.

### Q9. Why is ReLU preferred over Sigmoid in many hidden layers?

ReLU is computationally efficient and helps reduce vanishing gradients for positive inputs compared with sigmoid.

### Q10. What is the vanishing gradient problem?

It occurs when gradients become extremely small during backpropagation, making it difficult for earlier layers to learn effectively.

---

# 18. What Formulas Should I Memorize for Interviews?

Prioritize these formulas:

1. Neuron: z = Wx + b.
2. ReLU: max(0, x).
3. Sigmoid: 1 / (1 + e^(-x)).
4. Softmax: e^(z_i) / Sum(e^(z_j)).
5. MSE: Average squared prediction error.
6. Binary Cross-Entropy: Binary classification loss.
7. Gradient Descent: w = w - η × gradient.
8. Backpropagation: Chain rule of derivatives.

**Interview takeaway:** ANN is the overall neural network model. ReLU is one activation function used inside that model. Weights and biases process inputs, activation functions introduce non-linearity, forward propagation generates predictions, and backpropagation updates the weights to reduce errors.
