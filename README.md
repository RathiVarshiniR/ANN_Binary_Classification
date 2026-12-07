<<<<<<< HEAD
# Artificial Neural Network for Binary Classification using Make Moons

A binary classification project implementing an Artificial Neural Network (ANN) in PyTorch to classify the two interleaving moon-shaped classes generated using Scikit-learn's `make_moons` dataset.

## Project Overview

The objective of this project is to build, train, and evaluate a feedforward Artificial Neural Network that can learn nonlinear decision boundaries.

Unlike a simple linear classifier, an ANN with hidden layers and nonlinear activation functions can learn the curved separation between the two classes in the Make Moons dataset.

## Dataset

The dataset is generated using Scikit-learn's `make_moons` function.

| Property | Value |
|---|---|
| Dataset | Make Moons |
| Total samples | 1,000 |
| Input features | 2 |
| Number of classes | 2 |
| Noise | 0.2 |
| Random state | 42 |
| Training samples | 800 |
| Testing samples | 200 |

The features are standardized using `StandardScaler`. The scaler is fitted only on the training data and then applied to the test data to prevent data leakage.

## Model Architecture

The project uses a fully connected feedforward neural network implemented with PyTorch.

```text
Input Layer       2 neurons
      |
Hidden Layer 1   16 neurons — ReLU
      |
Hidden Layer 2    8 neurons — ReLU
      |
Output Layer      1 neuron  — Sigmoid
```

**Architecture:** `2 → 16 → 8 → 1`

- **Input layer:** Receives the two features.
- **Hidden layers:** Learn nonlinear patterns using ReLU activation.
- **Output layer:** Uses Sigmoid to produce a probability between 0 and 1.

The model contains 193 trainable parameters.

## Training Configuration

| Parameter | Configuration |
|---|---|
| Framework | PyTorch |
| Loss function | Binary Cross-Entropy (`BCELoss`) |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Epochs | 200 |
| Batch size | 32 |
| Output threshold | 0.5 |

Training is performed using mini-batches. The model parameters are updated through backpropagation and the Adam optimizer.

## Results

The trained model achieved the following results:

| Metric | Result |
|---|---:|
| Training Accuracy | 97.62% |
| Testing Accuracy | 99.00% |
| F1 Score | 0.9901 |

The model correctly classified 198 out of 200 test samples.

### Decision Boundary

The decision boundary visualization shows how the trained ANN separates the two classes. The curved boundary demonstrates the network's ability to learn nonlinear relationships in the dataset.

## Project Structure

```text
ANN_Binary_Classification/
│
├── data/
│
├── notebooks/
│   └── ann_experiment.ipynb
│
├── src/
│   └── model.py
│
├── results/
│   ├── moon_ann.pth
│   └── scaler.pkl
│
├── requirements.txt
└── README.md
```

## Installation and Setup

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/ANN_Binary_Classification.git
```

2. Move into the project directory:

```bash
cd ANN_Binary_Classification
```

3. Create and activate a virtual environment (recommended):

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

4. Install the dependencies:

```bash
pip install -r requirements.txt
```

5. Launch Jupyter Notebook:

```bash
jupyter notebook
```

6. Open `notebooks/ann_experiment.ipynb` and run the cells.

## Saved Artifacts

- `moon_ann.pth` — trained model parameters (state dictionary).
- `scaler.pkl` — fitted StandardScaler used during preprocessing.

The model architecture must be recreated in Python before loading the saved state dictionary.

## Technologies Used

- Python
- PyTorch
- Scikit-learn
- NumPy
- Matplotlib
- Joblib
- Jupyter Notebook

## Key Learnings

Through this project, I explored:

- Generating and visualizing synthetic classification datasets.
- Data preprocessing and feature standardization.
- Building neural network architectures using `torch.nn`.
- Understanding forward propagation and activation functions.
- Training neural networks using backpropagation.
- Optimizing model parameters using Adam.
- Evaluating classification models using accuracy and F1 score.
- Visualizing nonlinear decision boundaries.
- Saving trained model parameters and preprocessing objects.

## Future Improvements

- Experiment with different network architectures and hyperparameters.
- Compare ANN performance with traditional machine learning classifiers.
- Add reproducibility controls for model initialization and training.
- Build a simple interface for making predictions on new samples.

---

**Note:** The reported results are from this project's current experiment on the synthetic Make Moons dataset. They should not be interpreted as expected performance on unrelated real-world datasets.
=======
# ANN_Binary_Classification
>>>>>>> 2fa1ba1c808ed2d9b95ab8b8463a73f8c95f3c4c
