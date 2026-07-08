# Deep Learning — Activation Functions Comparison

Notebook: `Activation_Functions_Comparison.ipynb`

## Summary
- Dataset: MNIST handwritten digits (loaded from `keras.datasets`). Images flattened to 784 features.
- Goal: Compare common activation functions in fully-connected networks (ReLU, Tanh, Sigmoid) and the effect of learning rate.
- Models: Small MLPs with architectures `Dense(64) -> Dense(32) -> Dense(10, softmax)` using different activations.
- Training: Trained and validated models; compared test accuracy and convergence speed. Observations: ReLU converged fastest with best accuracy; Sigmoid showed slower learning and vanishing-gradient effects; lowering the learning rate improved stability but slowed training.

## Skills Practiced

- TensorFlow / Keras
- Neural Networks
- Activation Functions
- Hyperparameter Tuning
- Model Evaluation

## How to run
- Open `Activation_Functions_Comparison.ipynb` and run cells. Training uses TensorFlow / Keras.
- Required: `tensorflow`, `numpy`, `matplotlib`, `seaborn`.

## Notes & next steps
- Move from MLPs to convolutional architectures (CNNs) for image tasks.
- Try other activations (Leaky ReLU, ELU), batch normalization, and different optimizers.
