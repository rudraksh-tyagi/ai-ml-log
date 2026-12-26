# AI/ML Learning Log

I'm a second-year Computer Science student learning AI and machine learning by implementing the core ideas myself before relying on frameworks. This repository is a working record, so some notebooks are rough.

## Highlight: MNIST neural network in NumPy

A two-layer network that classifies handwritten digits, with the forward pass, loss, backpropagation and parameter updates written by hand. TensorFlow is used only to load the data.

| | |
|---|---|
| Architecture | 784 → 128 (ReLU) → 10 (softmax) |
| Loss | Cross-entropy |
| Training | 5 epochs, batch size 32, learning rate 0.01 |
| Data | 60,000 training and 10,000 test images |
| **Test accuracy** | **92.3%** (9,230 of 10,000) |

- [Main notebook](neural_network/implimentation/MNIST/MNIST_Neural_Network_From_Scratch_NumPy.ipynb) (start here)
- [Math behind the implementation](neural_network/implimentation/MNIST/Math_Behind_Our_ML_Implementation.pdf)
- [Working notebook](neural_network/implimentation/MNIST/implimentation.ipynb)

## What else is here

| Topic | Contents |
|---|---|
| [Python fundamentals](fundamentals) | Small programs covering the basics |
| [NumPy](numpy) | Practice notebooks |
| [Building blocks](neural_network/implimentation) | A single neuron, linear regression and logistic regression |
| [Micrograd](neural_network/andrej_karapathy_zero_to_hero) | Following Andrej Karpathy's *Zero to Hero*: a small autograd engine |
| [Makemore](neural_network/andrej_karapathy_zero_to_hero/makemore) | A bigram character model on Indian names, using PyTorch |
| [Car price prediction](ML_ZoomCamp/car_price_predictor%28session%202%29) | Linear regression (ML Zoomcamp) |
| [Churn prediction](ML_ZoomCamp/churn_prediction%20%28session%203%29) | Telco customer churn (ML Zoomcamp), in progress |

## Running the MNIST notebook

```bash
git clone https://github.com/rudraksh-tyagi/ai-ml-log.git
cd ai-ml-log
pip install numpy matplotlib tensorflow jupyter
jupyter notebook neural_network/implimentation/MNIST/
```

## Next

- Inspect the digits the MNIST model gets wrong
- Experiment with architecture, initialisation and optimisation
- Continue *Zero to Hero*, then move further into PyTorch
