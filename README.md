# LeNet-5 on MNIST

This project implements the **LeNet-5** convolutional neural network (CNN) for handwritten digit classification using the **MNIST** dataset. The model is trained from scratch using PyTorch, evaluated on the test dataset, and then tested on real handwritten digit images.

## Project Overview

LeNet-5 is one of the earliest and most influential convolutional neural network architectures, introduced by Yann LeCun in 1998 for handwritten digit recognition. Despite its simplicity, it remains an excellent model for learning the fundamentals of CNNs.

In this project, the model is:

- Trained on the MNIST handwritten digit dataset.
- Evaluated on the MNIST test set.
- Achieves approximately **98% test accuracy**.
- Tested on real handwritten digit images outside the MNIST dataset.

---

## Dataset

The project uses the **MNIST** dataset, which contains:

- 60,000 training images
- 10,000 test images
- Image size: 28 × 28 pixels
- Grayscale images
- 10 classes (digits 0–9)

---

## LeNet-5 Architecture

The network consists of the following layers:

| Layer | Output |
|--------|--------|
| Input | 1 × 28 × 28 |
| Convolution (6 filters, 5×5) + ReLU | 6 × 24 × 24 |
| Average Pooling (2×2) | 6 × 12 × 12 |
| Convolution (16 filters, 5×5) + ReLU | 16 × 8 × 8 |
| Average Pooling (2×2) | 16 × 4 × 4 |
| Flatten | 256 |
| Fully Connected | 120 |
| Fully Connected | 84 |
| Fully Connected | 10 (Output Classes) |

---

## Training

The model was trained using the following configuration:

- Optimizer: Adam
- Loss Function: CrossEntropyLoss
- Epochs: 10
- Dataset: MNIST
- Framework: PyTorch

During training, both the training loss and model accuracy were monitored.

---

## Results

After training for **10 epochs**, the model achieved approximately:

- **Test Accuracy: 98%**

The model successfully learned to classify handwritten digits with high accuracy.

---

## Testing on Real Images

After training, the model was tested on real handwritten digit images that were not part of the MNIST dataset.

The testing process includes:

1. Loading the image.
2. Converting it to grayscale.
3. Resizing it to 28 × 28 pixels.
4. Normalizing the image.
5. Passing it through the trained LeNet model.
6. Predicting the corresponding digit.

The model was able to correctly classify the real handwritten digit images.

---

## Technologies Used

- Python
- PyTorch
- Torchvision
- Google Colab

---

## Repository Structure

```
project/
│
├── lenet_mnist.ipynb
├── README.md
```

---

## Future Improvements

- Train on larger handwritten datasets.
- Apply data augmentation.
- Compare LeNet with modern CNN architectures such as AlexNet, VGG, and ResNet.
- Deploy the trained model as a web application for digit recognition.

---

## References

- LeCun, Y., Bottou, L., Bengio, Y., & Haffner, P. (1998). *Gradient-Based Learning Applied to Document Recognition.*
- MNIST Handwritten Digit Database.
