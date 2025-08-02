# ✍️ Handwritten Digit Recognition using Neural Networks

This project uses a **Neural Network** to recognize and classify handwritten digits (0–9) from the popular **MNIST dataset**. The goal is to build an intelligent system that can **predict digits** with high accuracy and also allow for real-time digit recognition using custom input images.

---

## 📂 Dataset

- **Source:** [MNIST dataset](https://keras.io/api/datasets/mnist/)
- **Training Samples:** 60,000 grayscale images  
- **Testing Samples:** 10,000 grayscale images  
- **Image Dimensions:** 28 × 28 pixels  
- **Channels:** Grayscale (1 channel)  
- **Labels:** 10 classes (digits 0–9)

---

## 🚀 Workflow

### 1. **Import Dependencies**
- `NumPy`, `Matplotlib`, `Seaborn`, `OpenCV`, `PIL`
- `TensorFlow/Keras` for model building
- `confusion_matrix` from `tensorflow.math`

### 2. **Load and Explore Data**
- Load MNIST dataset using `keras.datasets.mnist`
- Visualize sample images and check label distribution
- Normalize pixel values to [0, 1] range

### 3. **Build Neural Network**
- **Input Layer:** Flattened 28×28 image (784 neurons)
- **Hidden Layers:** Two Dense layers with ReLU activation
- **Output Layer:** 10 neurons with sigmoid activation (one per digit)
- **Loss Function:** Sparse Categorical Crossentropy
- **Optimizer:** Adam

### 4. **Train the Model**
- Epochs: 10  
- Track accuracy and loss over epochs

### 5. **Evaluate Performance**
- Test accuracy ~96.42%  
- Generate and visualize **Confusion Matrix**  
- Analyze prediction probabilities with `argmax()`

### 6. **Predictive System**
- Upload a custom digit image  
- Convert to grayscale and resize to 28×28  
- Normalize and reshape  
- Use trained model to predict the digit

---

## 📊 Results

- **Training Accuracy:** ~99.13%  
- **Test Accuracy:** ~96.42%  
- The model performs robustly across all digit classes and generalizes well.

---

## 📌 Technologies Used

- Python  
- Google Colab / Jupyter Notebook  
- NumPy, Matplotlib, Seaborn  
- OpenCV (for image handling)  
- TensorFlow / Keras

---

## 🔑 Key Learnings

- Learned to preprocess image data and handle grayscale images with OpenCV  
- Designed and trained a neural network from scratch using TensorFlow/Keras  
- Understood softmax probability distributions and how to convert them to labels  
- Gained insights into model evaluation using confusion matrices and heatmaps

---

## 📥 How to Run

1️⃣ **Clone this repository:**

```bash
git clone https://github.com/RONAKBAGRI/MNIST-Digit-classification-using-Neural-Network.git
```

2️⃣ **Install dependencies:**
```bash
pip install numpy matplotlib seaborn opencv-python tensorflow
```

3️⃣ **Run the notebook:**
```bash
jupyter notebook MNIST_Digit_Classification_using_Neural_Network.ipynb
```