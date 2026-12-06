Hybrid Quantum-Classical Iris Classification :

A Beginner-Friendly Quantum Machine Learning Project using PennyLane and PyTorch

[![Python](https://img.shields.io/badge/Python-3.x-blue)](https://www.python.org/)
[![PennyLane](https://img.shields.io/badge/PennyLane-QML-orange)](https://pennylane.ai/)
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-red)](https://pytorch.org/)
[![Google Colab](https://img.shields.io/badge/Google%20Colab-Ready-yellow)](https://colab.research.google.com/)

 Project Overview:

This project implements a Hybrid Quantum-Classical Machine Learning model for binary classification using the Iris dataset.

The model combines:
- Classical data preprocessing.
- Quantum feature processing using Variational Quantum Circuits (VQC).
- Classical neural network layers.
- Classical Logistic Regression as a baseline for performance comparison.

The implementation uses PennyLane for quantum circuit simulation and PyTorch for model training.

Note: This is an educational QML implementation. It does not demonstrate quantum advantage or use physical quantum hardware.

A) Objectives:

1. Understand the fundamentals of Quantum Machine Learning.
2. Implement a parameterized quantum circuit.
3. Explore quantum feature encoding using Angle Embedding.
4. Build a hybrid quantum-classical neural network.
5. Compare the model against classical Logistic Regression.

B) Model Architecture:

The proposed architecture consists of the following stages:

1. Input: Two Iris flower features (petal length and petal width).
2. Preprocessing: StandardScaler normalization and angle mapping.
3. Quantum Encoding: Two-qubit Angle Embedding using Y rotations.
4. Variational Circuit: Trainable Strongly Entangling Layers.
5. Measurement: Pauli-Z expectation values from both qubits.
6. Classical Layer: Fully connected PyTorch linear layer.
7. Output: Binary classification.

C) Quantum Circuit Configuration:

| Parameter          | Configuration |
| Number of qubits   | 2 |
| Variational layers | 2 |
| Encoding           | Angle Embedding |
| Rotation           | Y-axis |
| Entanglement       | StronglyEntanglingLayers |
| Measurement        | Pauli-Z expectation values |
| Quantum simulator  | PennyLane default.qubit |

D)  Dataset:

The project uses the Iris dataset from Scikit-learn.

Selected classification task: Setosa vs Versicolor.

| Parameter        | Value |
| Dataset          | Iris |
| Classes          | Setosa, Versicolor |
| Input features   | Petal length, Petal width |
| Total samples    | 100 |
| Training samples | 75 |
| Testing samples  | 25 |
| Train-test ratio | 75:25 |
| Random seed      | 42 |

The implementation also supports switching to Versicolor vs Virginica for a more challenging classification experiment.

E) Technologies Used:

- Python
- PennyLane
- PyTorch
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- Google Colab

F) Experimental Results:

The following results were obtained from the saved experimental output (`qml_iris_results.csv`).

| Model                          | Test Accuracy |

| Hybrid Quantum-Classical Model | 100% |
| Logistic Regression            | 100% |

G) Experimental Configuration:

| Parameter                      | Value |

| Training epochs                | 100 |
| Qubits                         | 2 |
| Variational layers             | 2 |
| Optimizer                      | Adam |
| Learning rate                  | 0.03 |
| Loss function                  | Binary Cross Entropy with Logits |
| PennyLane version              | 0.45.1 |
| PyTorch version                | 2.14.1+cu130 |

H) Result Interpretation:

Both models achieved 100% test accuracy on the selected Setosa vs Versicolor classification task.

However, these two classes are perfectly separable using the selected petal measurements. Therefore, achieving the same accuracy does not establish quantum advantage.

A more informative comparison can be performed using Versicolor vs Virginica, where the classes overlap.

I)  How to Run the Project

 Option 1: Google Colab

1. Download the Jupyter Notebook from this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Upload the `.ipynb` notebook.
4. Run the notebook cells sequentially.
5. Observe the training loss, confusion matrix and accuracy comparison.
6. Download the generated CSV results.

Option 2: Local Environment

Install the required libraries:

```bash
pip install pennylane torch scikit-learn matplotlib pandas numpy
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the project notebook and execute the cells.

J) Repository Structure

text
Hybrid-Quantum-Classical-Iris-Classification/
│
├── Hybrid_Quantum_Classical_Iris_Classification.ipynb
├── qml_iris_results.csv
└── README.md
```

K) Learning Outcomes

Through this project, I explored:

- Fundamentals of Quantum Machine Learning.
- Qubits and quantum state encoding.
- Variational Quantum Circuits.
- Quantum entanglement operations.
- Quantum measurement and expectation values.
- Hybrid quantum-classical neural networks.
- Integration of PennyLane with PyTorch.
- Performance comparison between quantum and classical models.

 Future Improvements

- Experiment with different variational circuit architectures.
- Increase the number of qubits and circuit layers.
- Compare different quantum feature encoding techniques.
- Investigate the effect of quantum circuit depth.
- Evaluate the model on more challenging classification datasets.
- Explore execution on available quantum hardware.

Author
Jay Prakash
M.Tech Artificial Intelligence  
Dr. B. R. Ambedkar National Institute of Technology (NIT), Jalandhar, India.

Research Interests:
- Quantum Machine Learning
- Hybrid Quantum-Classical Computing
- Quantum Neural Networks
- Computer Vision
- Artificial Intelligence

---

⭐ If you find this project useful for learning Quantum Machine Learning, feel free to explore and star this repository.
