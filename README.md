# Comparing Activation Functions and Optimizers on CIFAR-10

**CSCI 4/6366 Intro to Deep Learning: Final Project**

## Project summary

This project studies how much two common training choices matter: the **activation function** used inside a neural network, and the **optimizer** used to update its weights.

The same convolutional neural network (CNN) is trained on the CIFAR-10 image classification dataset many times, changing only one choice at a time:

- **Activation functions:** sigmoid, tanh, ReLU, Leaky ReLU
- **Optimizers:** SGD, SGD with momentum, RMSprop, Adam

### Evaluation framework

- **Controlled setup:** same architecture, data split, epochs and batch size in every experiment
- **Repeated runs:** each configuration is trained 3 times with different random seeds, reported as mean ± standard deviation
- **Metrics:** final test accuracy, epochs to reach a target validation accuracy, consistency across runs, loss-curve stability, training time per epoch
- **Visualizations:** training/validation curves per configuration, summary tables and heatmaps

## Team

| Name | GitHub username |
| --- | --- |
| Rania Ettair | `YOUR-GITHUB-USERNAME` |

## Dataset

- **CIFAR-10** (60,000 32×32 color images, 10 classes): https://www.cs.toronto.edu/~kriz/cifar.html
  Loaded in code with `keras.datasets.cifar10.load_data()`.

## Repository contents

| File | Description |
| --- | --- |
| `01_baseline_cnn_cifar10.ipynb` | Step 1: loads CIFAR-10, builds a reusable CNN where the activation function is a parameter, and trains a ReLU + Adam baseline |
| `02_experiments.ipynb` | Step 2: runs the activation sweep and the optimizer sweep (3 seeds each) and saves results to CSV |
| `03_analysis.ipynb` | Step 3: learning curves, test accuracy, epochs to target, time per epoch, stability, and a summary table |

## Running the notebooks

Open a notebook in [Google Colab](https://colab.research.google.com), choose **Runtime → Change runtime type → T4 GPU**, and run the cells top to bottom.

## References

- Kingma & Ba (2014), *Adam: A Method for Stochastic Optimization*: https://arxiv.org/abs/1412.6980
- Ruder (2016), *An overview of gradient descent optimization algorithms*: https://arxiv.org/abs/1609.04747
- Glorot & Bengio (2010), *Understanding the difficulty of training deep feedforward neural networks*: https://proceedings.mlr.press/v9/glorot10a.html
- Keras documentation: https://keras.io/api/optimizers/

## AI attribution

This project was developed with assistance from Claude (an AI assistant by Anthropic), which helped write and explain code and documentation.
