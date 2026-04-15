# 🔷 Forward & Backward Propagation (Deep Learning)

## 📌 Overview

This project demonstrates a **step-by-step manual calculation** of:

* Forward Propagation
* Loss Computation
* Backward Propagation (Gradients)
* Weight Updates using Gradient Descent

The example uses a simple neural network with:

* 2 inputs
* 1 hidden neuron
* 1 output neuron
* Sigmoid activation function

---

## 🧠 Network Architecture

Input Layer → Hidden Layer → Output Layer

* Inputs:

  * (x_1 = 1)
  * (x_2 = 2)

* Weights:

  * (w_1 = 0.1)
  * (w_2 = 0.2)
  * (w_3 = 0.3)

* Learning Rate:

  * (\eta = 0.1)

* Target Output:

  * (y = 1)

---

## 🔷 Forward Propagation

### Step 1: Hidden Layer Calculation

$$
z_1 = w_1 x_1 + w_2 x_2 = (0.1)(1) + (0.2)(2) = 0.5
$$

### Step 2: Activation (Sigmoid)

$$
h_1 = \sigma(z_1) = \frac{1}{1 + e^{-0.5}} \approx 0.622
$$

### Step 3: Output Layer

$$
z_2 = h_1 \cdot w_3 = 0.622 \times 0.3 = 0.1866
$$

### Step 4: Final Output

$$
\hat{y} = \sigma(z_2) \approx 0.546
$$

---

## 🔷 Loss Calculation

Using Mean Squared Error (MSE):

$$
L = (y - \hat{y})^2 = (1 - 0.546)^2 \approx 0.206
$$

---

## 🔷 Backward Propagation

Gradients are computed using the **chain rule**.

### Key Results:

* (\frac{\partial L}{\partial w_1} = -0.0158)
* (\frac{\partial L}{\partial w_2} = -0.0317)
* (\frac{\partial L}{\partial w_3} = -0.140)

---

## 🔷 Weight Updates

Using Gradient Descent:

$$
w = w - \eta \frac{\partial L}{\partial w}
$$

### Updated Weights:

* (w_1^{new} = 0.10158)
* (w_2^{new} = 0.20317)
* (w_3^{new} = 0.314)

---

## 🔁 Summary

| Step          | Description              |
| ------------- | ------------------------ |
| Forward Pass  | Compute predicted output |
| Loss          | Measure error            |
| Backward Pass | Compute gradients        |
| Update        | Adjust weights           |

---

## 🎯 Key Concepts

* Deep Learning
* Backpropagation
* Gradient Descent
* Sigmoid Function

---

## 📂 Reference

This README is based on handwritten calculations provided in the uploaded document:

* Forward & Backward Propagation Calculation 

---

## 🚀 How to Use

1. Follow forward propagation to compute output
2. Calculate loss
3. Apply backpropagation for gradients
4. Update weights
5. Repeat for multiple iterations

---

## 🔥 Conclusion

This example clearly shows how a neural network:

* Makes predictions (forward pass)
* Learns from errors (backward pass)
* Improves over time (weight updates)

---
