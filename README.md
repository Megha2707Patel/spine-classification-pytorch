# Spinal Condition Classification Using PyTorch

**Graduate Deep Learning Coursework | Pace University | CS 672**

## Project Overview

This project implements a feedforward artificial neural network using PyTorch to classify spinal conditions based on numerical biomechanical measurements.

The model performs binary classification on a tabular spine dataset, distinguishing between normal and abnormal spinal conditions.

The project demonstrates supervised learning, neural network architecture design, model training, and classification evaluation.

## Objectives

- Explore deep learning techniques for structured medical datasets.
- Implement a feedforward neural network using PyTorch.
- Train a binary classifier using cross-entropy loss.
- Evaluate classification performance on a held-out test set.
- Visualize training behavior and classification results.
- Understand the challenges of applying neural networks to small datasets.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| PyTorch | Neural network implementation |
| Pandas | Data preprocessing |
| NumPy | Numerical computations |
| Scikit-learn | Data splitting and evaluation |
| Matplotlib | Visualization |
| Jupyter Notebook / Google Colab | Development environment |

## Dataset

The project uses a tabular spine dataset containing 12 numerical input features and a binary classification target.

The target variable, `Class_att`, represents two classes:

- Normal
- Abnormal

The original dataset file, `Dataset_spine.csv`, is not included in this repository.

## Neural Network Architecture

The model is implemented using PyTorch.

| Component | Configuration |
|---|---|
| Input Layer | 12 features |
| Hidden Layer 1 | 25 neurons |
| Hidden Layer 2 | 30 neurons |
| Output Layer | 2 classes |
| Activation Function | ReLU |
| Loss Function | CrossEntropyLoss |
| Optimizer | Adam |
| Training Epochs | 100 |

The network learns nonlinear relationships between biomechanical measurements and spinal condition labels.

## Methodology

### 1. Data Preprocessing

- Load the dataset using Pandas.
- Prepare numerical input features.
- Encode class labels.
- Split the dataset into training and testing subsets.
- Convert data into PyTorch tensors.

### 2. Neural Network Training

- Define the feedforward neural network architecture.
- Initialize model parameters.
- Compute classification loss using cross-entropy.
- Update model weights through backpropagation and Adam optimization.
- Train the network for 100 epochs.
- Monitor training loss.

### 3. Model Evaluation

The trained model is evaluated using classification accuracy and a confusion matrix.

**Reported test accuracy: 85.48%**

This result comes from the original coursework notebook and represents a single experimental run. It has not been independently reproduced across multiple random seeds or cross-validation folds.

## Repository Structure

```text
spine-classification-pytorch/
├── Mp20233n_part_3.ipynb
├── Mp20233n_part_4.ipynb
├── README.md
└── .gitignore
```

## Notebook Descriptions

### `Mp20233n_part_3.ipynb`

Demonstrates dataset preparation, feedforward neural network construction, model training, and evaluation.

### `Mp20233n_part_4.ipynb`

Demonstrates the classification workflow with additional evaluation and visualization.

## How to Run

1. Open the notebooks in Google Colab or Jupyter Notebook.
2. Install the required Python libraries.
3. Obtain the original spine dataset.
4. Upload `Dataset_spine.csv` to the working environment.
5. Update the dataset path if necessary.
6. Run the notebook cells sequentially.
7. Review the training loss and classification results.

**Note:** The notebooks were developed in Google Colab and may require minor path or dependency adjustments.

## Limitations

- The dataset is relatively small.
- The reported test accuracy is based on a single train/test split.
- Performance may vary across random initializations and data splits.
- No repeated cross-validation results are provided.
- The model has not been validated for clinical diagnostic use.

## Future Improvements

- Implement stratified k-fold cross-validation.
- Standardize numerical features.
- Compare neural networks against Logistic Regression, Random Forest, and other traditional classifiers.
- Evaluate precision, recall, and F1 score.
- Conduct hyperparameter sensitivity analysis.
- Investigate model generalization and overfitting.

## Learning Outcomes

This coursework provided experience with:

- Building feedforward neural networks using PyTorch.
- Applying deep learning to tabular datasets.
- Understanding backpropagation and gradient-based optimization.
- Evaluating binary classification models.
- Visualizing training and prediction results.
- Recognizing limitations of neural networks trained on small datasets.

## Academic Context

**Institution:** Pace University, New York

**Course:** CS 672 — Introduction to Deep Learning

**Project Type:** Graduate Coursework

## Author

**Megha Patel**

Research Interests: Machine Learning, Deep Learning, Model Generalization, and Reliable AI Systems.
