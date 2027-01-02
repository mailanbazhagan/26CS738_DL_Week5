\# Lab 05 – Understanding and Experimenting with Activation Functions



\## Student Details



\- \*\*Student Name:\*\* Indukuri Likhitha

\- \*\*Roll Number:\*\* CB.SC.P2CSE26008

\- \*\*Programme:\*\* M.Tech CSE

\- \*\*Course:\*\* 26CS738 – Deep Learning

\- \*\*Framework:\*\* TensorFlow 2.22.0 / Keras



\## Objective



The objective of this laboratory is to understand different activation functions, their mathematical properties, derivatives, and their impact on neural network learning and classification performance.



\## Experiments Completed



\### Part A – Activation Functions



\- Implemented Sigmoid, Tanh, ReLU, Leaky ReLU, Linear, and Softmax using NumPy.

\- Visualized activation functions and their derivatives.

\- Compared activation outputs for different input values.

\- Verified analytical derivatives using numerical differentiation.

\- Implemented and visualized the Softmax Jacobian.



\### Part B – Neural Network Experiments



\- Generated a nonlinear binary classification dataset using Make Moons.

\- Trained neural networks using Sigmoid, Tanh, ReLU, and Leaky ReLU hidden-layer activation functions.

\- Maintained the same network architecture and training hyperparameters for comparison.

\- Compared training accuracy, validation accuracy, test accuracy, loss, and training time.

\- Visualized training and validation loss curves and decision boundaries.

\- Studied suitable output activation functions for regression, binary classification, and multiclass classification.



\## Experimental Results



| Activation Function | Training Accuracy | Validation Accuracy | Test Accuracy | Validation Loss | Training Time |

|---|---:|---:|---:|---:|---:|

| Sigmoid | 85.71% | 89.33% | 90.00% | 0.274041 | 19.40 s |

| Tanh | 96.57% | 99.33% | 98.00% | 0.056407 | 16.34 s |

| ReLU | 97.43% | 98.67% | 97.33% | 0.048816 | 18.12 s |

| Leaky ReLU | 97.43% | 98.67% | 98.00% | 0.046469 | 15.84 s |



\## Key Observations



\- Sigmoid achieved the lowest classification accuracy in this experiment.

\- Tanh achieved the highest validation accuracy of 99.33%.

\- ReLU achieved good classification performance with a test accuracy of 97.33%.

\- Leaky ReLU achieved the lowest validation loss and shortest training time.

\- Tanh and Leaky ReLU achieved the highest test accuracy of 98%.

\- Nonlinear activation functions helped the neural networks learn nonlinear decision boundaries.



\## Results and Visualizations



\### Activation Functions



!\[Activation Functions](results/activation\_functions.png)



\### Activation Derivatives



!\[Activation Derivatives](results/activation\_derivatives.png)



\### Training and Validation Loss



!\[Training Loss](results/training\_loss.png)



\### Decision Boundaries



!\[Decision Boundaries](results/decision\_boundaries.png)



The numerical comparison results are available in \[activation\_comparison.csv](results/activation\_comparison.csv).



\## Limitations



\- The experiment uses a synthetic binary classification dataset.

\- Only one neural network architecture and a fixed set of hyperparameters were considered.

\- Results may vary depending on initialization, dataset, hardware, and training conditions.

\- The observed performance does not establish that one activation function is universally better than others.



\## Conclusion



This laboratory helped me understand how activation functions influence neural network learning, gradient flow, and classification performance. Based on the experimental results, Tanh and Leaky ReLU performed well on the selected dataset. The experiment also demonstrated the importance of selecting appropriate activation functions for hidden and output layers.



\## AI Assistance



ChatGPT was used to assist with understanding activation functions, implementing code, generating visualizations, interpreting experimental results, and preparing documentation. The experiments were executed in Google Colab.





