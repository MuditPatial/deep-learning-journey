![MLP Decision Boundary](../assets/cd mlp_circle_tanh.png)

# MLP and Decision Boundaries (TensorFlow Playground)

## Goal
To understand how a **Multi-Layer Perceptron (MLP)** learns non-linear
decision boundaries by changing:
- network depth
- number of neurons
- activation functions

This exploration was done using TensorFlow Playground.

---

## What I experimented with
- Dataset: circular / non-linearly separable data
- Activation: `tanh`
- Network shape: `4 → 2` hidden neurons
- Learning rate: moderate (to avoid oscillation)
- No regularization (to observe pure capacity effects)

---

## Observations
- A single hidden layer is not sufficient to model circular boundaries
- Adding more neurons allows the model to bend the decision boundary
- Deeper networks learn smoother and more expressive boundaries
- `tanh` activation produces smoother transitions compared to ReLU
- Over-complex networks start fitting unnecessary curvature

---

## Key intuition developed
An MLP does not learn the boundary directly.
Instead, each neuron learns a **simple split**, and deeper layers combine
these splits to form complex, non-linear shapes.

The decision boundary is an emergent result of:
- network capacity
- activation choice
- optimization dynamics

---

## Takeaway
Model capacity controls expressiveness.
Too little → underfitting  
Too much → unstable or unnecessary complexity  

Understanding decision boundaries visually makes MLP behavior far more
intuitive than equations alone.
