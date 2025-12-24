# MNIST_Classification

## **Overview**
CNN implementation for MNIST handwritten digit classification. Classifies 28×28 grayscale images of digits 0-9.

## **Dataset**
- **MNIST:** 70,000 images (60k train, 10k test)
- **Classes:** Digits 0-9
- **Image Size:** 28×28 pixels grayscale

## **Model Architecture**
- Conv2D(32, 3×3, ReLU)
- Conv2D(64, 3×3, ReLU)
- MaxPooling2D(2×2)
- Dropout(0.25)
- Flatten()
- Dense(128, ReLU)
- Dropout(0.5)
- Dense(10, softmax)

## **Training**
- **Epochs:** 10
- **Batch Size:** 256
- **Optimizer:** Adam
- **Loss:** Categorical Crossentropy
- **Validation Split:** 10%

## **Requirements**
```
numpy
pandas
matplotlib
scikit-learn
tensorflow
```

## **Files Needed**
1. `mnist_train.csv` (60k samples)
2. `mnist_test.csv` (10k samples)

## **Expected Results**
- **Validation Accuracy:** 99.0-99.5%
- **Training Time:** 1-2 minutes
- **Visualizations:** Accuracy/Loss curves

## **Execution Steps**
1. Import libraries
2. Load datasets
3. Preprocess (normalize, reshape, encode)
4. Build CNN model
5. Train for 10 epochs
6. Evaluate on validation set
7. Visualize results

## **Key Features**
- CNN for spatial feature extraction
- Dropout regularization
- One-hot encoding for multi-class
- Performance visualization

## **Improvements Possible**
- Deeper CNN architecture
- Data augmentation
- More training epochs
- Batch normalization


Training datasets can be found here: https://www.kaggle.com/datasets/hojjatk/mnist-dataset
