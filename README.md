# PyTorch Tutorial

Three notebooks from learning PyTorch, going from tensor basics to a convolutional network.

| Notebook | What it covers | Test result |
|----------|----------------|-------------|
| [LearnPytorch.ipynb](LearnPytorch.ipynb) | Tensors, reshaping, slicing and tensor math | – |
| [simple_NeuralNetwrok.ipynb](simple_NeuralNetwrok.ipynb) | A small fully connected network on the Iris dataset, including saving and loading the model | 30/30 |
| [CNNWithPyTorch.ipynb](CNNWithPyTorch.ipynb) | A CNN with two convolutional layers on MNIST, trained for 5 epochs | 98.52% |

## Run it

Each notebook opens in Google Colab:

- [Tensors](https://colab.research.google.com/github/ahmadtabsho/PytorchTutorial/blob/main/LearnPytorch.ipynb)
- [Simple neural network](https://colab.research.google.com/github/ahmadtabsho/PytorchTutorial/blob/main/simple_NeuralNetwrok.ipynb)
- [CNN](https://colab.research.google.com/github/ahmadtabsho/PytorchTutorial/blob/main/CNNWithPyTorch.ipynb)

To run locally:

```bash
pip install torch torchvision numpy pandas matplotlib scikit-learn jupyter
jupyter notebook
```

The datasets download automatically.
