## Week 5 Laboratory Submission

**Student Name:**  Karthika S
**University Roll Number:**  CB.SC.P2CSE26011
**Framework:** TensorFlow/Keras   
**Framework Version:**  2.22.0

### Submission checklist

- [x] My work is in `submissions/CB.SC.P2CSE26011/`.
- [x] I have included `Lab_5.ipynb` and my student-level `README.md`.
- [x] Part A: I implemented activation functions from their equations without framework activation functions.
- [x] I implemented and plotted the required derivatives.
- [x] I included the numerical comparison table and derivative check.
- [x] Part B: I used TensorFlow/Keras or PyTorch to build and evaluate an MLP.
- [x] I compared the required hidden-layer activation functions.
- [x] I discussed output-layer activation and loss-function choices.
- [x] I included relevant plots and experimental observations.
- [x] I executed the notebook and checked that it runs.
- [x] This Pull Request contains only my own submission.

### Summary of experiments

Part A – Activation Functions
Implemented six activation functions using NumPy: Sigmoid, Tanh, ReLU, Leaky ReLU, Linear and Softmax. Implemented the corresponding derivatives for Sigmoid, Tanh, ReLU, Leaky ReLU and Linear. Visualised the activation functions and their derivatives using Matplotlib. Evaluated the functions at selected input values and presented the results in a comparison table. Also verified the Sigmoid derivative using the finite-difference method.

Part B – MLP Experiment
Implemented a Multi-Layer Perceptron using TensorFlow/Keras with the architecture 2 → 16 → 8 → 1. Used the Scikit-learn make_moons() dataset for binary classification and compared four hidden-layer activation functions: Sigmoid, Tanh, ReLU and Leaky ReLU. Recorded training accuracy, test accuracy, training and validation loss, and training time. Visualised the training performance and decision boundaries for comparison.

### Key observations
* Sigmoid produces outputs between 0 and 1, while Tanh produces outputs between -1 and 1 and is zero-centred.
* Sigmoid and Tanh experience saturation for large positive and negative inputs, resulting in smaller gradients.
* ReLU has a gradient of 1 on the positive side and 0 on the negative side. This can cause the dying ReLU problem.
* Leaky ReLU allows a small negative-side gradient, helping reduce the dying ReLU problem.
* Linear activation is suitable for regression because it allows unrestricted real-valued predictions.
* Softmax converts logits into probabilities that sum to one, making it suitable for mutually exclusive multiclass classification.
* Different hidden-layer activation functions can produce different training performance and decision boundaries. No activation function is guaranteed to perform best in every experiment.

### Responsible use of AI tools
AI coding assistants were used as learning aids to understand the laboratory requirements, clarify mathematical concepts, assist with code structure and troubleshoot implementation issues.

### Declaration
I confirm that this is my individual submission and that I can explain the mathematical equations, implementation, framework configuration, experimental setup and results.
