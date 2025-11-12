# Fashion Image Classifier — TensorFlow + Keras

## Overview
A neural network trained on the Fashion MNIST dataset to classify grayscale images of clothing into 10 categories.  
Demonstrates preprocessing, model training, evaluation, and visualization in a compact Jupyter Notebook.

## Folder
```
fashion-mnist-classifier/
│
├── fashion_mnist_classifier.ipynb
├── assets/
│   └── sample_predictions.png
└── README.md
```
## Dataset
- **60,000** training images
- **10,000** test images
- Classes: T-shirt/top, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag, Ankle boot

## Model Architecture
| Layer | Type | Details |
|-------|------|----------|
| 1 | Flatten | Input shape (28×28) |
| 2 | Dense | 128 neurons, ReLU |
| 3 | Dense | 10 neurons, Softmax |

## Results
- Accuracy: ~88–90%
- Loss: Sparse categorical cross-entropy
- Optimizer: Adam

## Visuals
- Random prediction visualization  
- Confusion matrix of all 10 classes

## Run
```bash
pip install tensorflow matplotlib numpy scikit-learn
jupyter notebook fashion_mnist_classifier.ipynb
