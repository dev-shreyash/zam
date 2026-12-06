# Deep Learning (LE332) Practical Exam: Complete Master Cheat Sheet


## Phase 0: The Failsafe Environment Setup
**Do this before looking at the question paper.**
1. **Create Exam Folder:** On Desktop, create folder **`MCA_SEM_III_2024`** and inside it create a folder with your **Seat No** (e.g., **`C25012`**).
2. **Launch Environment (Pick ONE):**
   * **Option A (Fastest - Google Colab):** Open Chrome -> Go to **`https://colab.research.google.com`** -> **New Notebook** -> Click **Runtime** -> **Change runtime type** -> Select **T4 GPU** -> **Save**.
   * **Option B (Local - Jupyter / VS Code / Anaconda):** Open **Anaconda Prompt** (or Terminal), navigate to your Desktop folder (`cd Desktop/MCA_SEM_III_2024/C25012`), and type: `jupyter notebook`. Click **New** -> **Python 3 (ipykernel)**.
3. **Run Failsafe Imports Cell First:** Run this cell immediately to verify TensorFlow, Keras, NumPy, Scikit-Learn, and Matplotlib are ready:
   ```python
   import numpy as np
   import pandas as pd
   import matplotlib.pyplot as plt
   import tensorflow as tf
   from tensorflow import keras
   print("TF Version:", tf.__version__, "| Keras Version:", keras.__version__)
   ```
4. **Failsafe Install (Only if `ModuleNotFoundError` occurs locally):**
   ```bash
   !pip install tensorflow keras numpy pandas scikit-learn matplotlib
   ```


---


## 1. TensorFlow/Keras Basics, Loading & Splitting Datasets (MNIST & Iris)
* **App to Open:** Google Colab OR Jupyter Notebook.
* **How to Launch/Start:** Open Notebook -> Click **`+ Code`** -> Paste code -> Press **`Shift + Enter`** to run.
* **Failsafe/Troubleshooting:** If `mnist.load_data()` fails due to SSL/proxy error on lab PC, add `import ssl; ssl._create_default_https_context = ssl._create_unverified_context` at the top of the cell.


### Execution: Loading Datasets & Splitting into Training and Testing Datasets (MNIST & Iris) (PYQ Papers 1, 6, 7, 18 & Manual 1, 2)
```python
import numpy as np
import tensorflow as tf
from tensorflow.keras.datasets import mnist
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from tensorflow.keras.utils import to_categorical

# --- PART A: Loading & Splitting MNIST Dataset in Keras (PYQ Papers 6, 7) ---
(x_train, y_train), (x_test, y_test) = mnist.load_data() # Built-in 60k train / 10k test split

# Optional: Custom Train/Test Split (80% Train, 20% Test) from full MNIST data
X_full = np.concatenate([x_train, x_test], axis=0)
y_full = np.concatenate([y_train, y_test], axis=0)
X_tr, X_te, y_tr, y_te = train_test_split(X_full, y_full, test_size=0.2, random_state=42)

print("MNIST Default Train shape:", x_train.shape, "Labels:", y_train.shape)
print("MNIST Default Test shape:", x_test.shape, "Labels:", y_test.shape)
print("MNIST Custom 80/20 Split Train shape:", X_tr.shape, "Test shape:", X_te.shape)

# --- PART B: Loading & Splitting Tabular Dataset (Iris) (PYQ Paper 1, 18 & Manual 2) ---
iris = load_iris()
X = iris.data # Features
y = to_categorical(iris.target) # One-hot encode labels (0, 1, 2)

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
print("\nIris X_train:", X_train.shape, "y_train:", y_train.shape)
print("Iris X_test:", X_test.shape, "y_test:", y_test.shape)
```


### Execution: Tensors, Slicing, Batching, Broadcasting & Reshaping (Manual 1)
```python
import numpy as np
import tensorflow as tf

# 1. Constant Tensors & Math Operations
a = tf.constant([[1, 2], [3, 4]])
b = tf.constant([[5, 6], [7, 8]])
print("Addition:\n", tf.add(a, b))
print("Matrix Multiplication:\n", tf.matmul(a, b))

# 2. Image Slicing & Batching on MNIST
(train_images, _), _ = tf.keras.datasets.mnist.load_data()
my_slice = train_images[10:100] # Slice 90 images (index 10 to 99)
center_crop = train_images[:, 7:-7, 7:-7] # 14x14 center patch
batch_1 = train_images[0:128] # First batch of size 128
print("Slice:", my_slice.shape, "| Center Crop:", center_crop.shape, "| Batch 1:", batch_1.shape)

# 3. Broadcasting, Reshaping & Transpose
x = np.array([[1, 2, 3], [4, 5, 6]]) # Shape (2, 3)
print("Reshaped (6,1):\n", x.reshape((6, 1)))
print("Transposed (3,2):\n", x.transpose())
```


---


## 2. Data Pre-Processing & Exploratory Data Analysis (EDA)
* **App to Open:** Google Colab OR Jupyter Notebook.
* **How to Launch/Start:** Create new code cell -> Paste the specific dataset block requested in your paper -> Press **`Shift + Enter`**.
* **Failsafe/Troubleshooting:** If `SimpleImputer` or `StandardScaler` throws a 1D array error, always pass double brackets `df[['Age', 'Salary']]` instead of `df['Age']`.


### Execution: Any Two / Tabular Data Pre-Processing Techniques (Missing Value Imputation, Encoding, Scaling) (PYQ Paper 1 Q1.B & Manual 3)
```python
import pandas as pd
import numpy as np
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import LabelEncoder, MinMaxScaler, StandardScaler
from sklearn.model_selection import train_test_split

# Sample Dataset with Missing Values & Categorical Columns
data = {
    'Age': [25, 46, np.nan, 35, 40],
    'Salary': [50000, 60000, 58000, np.nan, 52000],
    'Gender': ['Male', 'Female', 'Female', 'Male', 'Female'],
    'City': ['Mumbai', 'Pune', 'Delhi', 'Mumbai', 'Pune']
}
df = pd.DataFrame(data)
print("1. Original Data:\n", df)

# Technique 1: Handling Missing Values (Mean Imputation)
imputer = SimpleImputer(strategy='mean')
df[['Age', 'Salary']] = imputer.fit_transform(df[['Age', 'Salary']])
print("\n2. After Missing Value Imputation:\n", df)

# Technique 2: Categorical Encoding (Label Encoding & One-Hot Encoding)
le = LabelEncoder()
df['Gender'] = le.fit_transform(df['Gender']) # Male=1, Female=0
df = pd.get_dummies(df, columns=['City'], drop_first=True)
print("\n3. After Categorical Encoding:\n", df)

# Technique 3: Feature Scaling (MinMaxScaler [0,1] & StandardScaler)
scaler = MinMaxScaler() # Or StandardScaler()
df[['Age', 'Salary']] = scaler.fit_transform(df[['Age', 'Salary']])
print("\n4. After Feature Scaling:\n", df)
```


### Execution: Data Pre-Processing & EDA on Inbuilt Keras Dataset / MNIST (PYQ Papers 10, 11, 12, 19)
```python
import numpy as np
import matplotlib.pyplot as plt
from tensorflow.keras.datasets import mnist
from tensorflow.keras.utils import to_categorical

# 1. Load Inbuilt Keras Dataset (MNIST)
(x_train, y_train), (x_test, y_test) = mnist.load_data()

# 2. Exploratory Data Analysis (EDA)
print("Train Images Shape:", x_train.shape, "| Data Type:", x_train.dtype)
print("Pixel Min:", np.min(x_train), "| Pixel Max:", np.max(x_train), "| Mean:", np.mean(x_train))
unique_classes, counts = np.unique(y_train, return_counts=True)
print("Class Distribution:", dict(zip(unique_classes, counts)))

# EDA Plot 1: Visualize Sample Digits Grid (3x3)
plt.figure(figsize=(6, 6))
for i in range(9):
    plt.subplot(3, 3, i + 1)
    plt.imshow(x_train[i], cmap='binary')
    plt.title(f"Label: {y_train[i]}")
    plt.axis('off')
plt.tight_layout()
plt.show()

# EDA Plot 2: Class Distribution Bar Chart
plt.figure(figsize=(6, 3))
plt.bar(unique_classes, counts, color='royalblue')
plt.title("MNIST Class Distribution (EDA)")
plt.xlabel("Digit Class")
plt.ylabel("Frequency")
plt.show()

# 3. Pre-Processing Technique 1: Pixel Normalization (0-255 -> 0.0-1.0)
x_train_norm = x_train.astype('float32') / 255.0
x_test_norm = x_test.astype('float32') / 255.0

# 4. Pre-Processing Technique 2: Reshaping (Adding channel dimension / Flattening)
x_train_reshaped = x_train_norm.reshape(-1, 28, 28, 1)

# 5. Pre-Processing Technique 3: One-Hot Encoding Labels
y_train_encoded = to_categorical(y_train, 10)
print("Normalized Min/Max:", x_train_norm.min(), x_train_norm.max())
print("Reshaped Shape:", x_train_reshaped.shape, "| One-Hot Label Shape:", y_train_encoded.shape)
```


### Execution: Data Pre-Processing & EDA on Boston Housing Price Regression Dataset in Keras (PYQ Paper 16 Q1)
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from tensorflow.keras.datasets import boston_housing
from sklearn.preprocessing import StandardScaler, MinMaxScaler

# 1. Load Boston Housing Dataset from Keras
(x_train, y_train), (x_test, y_test) = boston_housing.load_data()

# Convert to DataFrame for EDA
cols = ['CRIM','ZN','INDUS','CHAS','NOX','RM','AGE','DIS','RAD','TAX','PTRATIO','B','LSTAT']
df = pd.DataFrame(x_train, columns=cols)
df['PRICE'] = y_train

# 2. Exploratory Data Analysis (EDA)
print("Dataset Shape:", df.shape)
print("\nMissing Values:\n", df.isnull().sum())
print("\nStatistical Summary:\n", df.describe().T[['mean', 'std', 'min', 'max']])

# EDA Plots: Target Price Distribution & Rooms vs Price Scatter Plot
plt.figure(figsize=(10, 4))
plt.subplot(1, 2, 1)
plt.hist(y_train, bins=25, color='teal', edgecolor='black')
plt.title("Boston Housing Price Distribution")
plt.xlabel("Price ($1000s)")
plt.ylabel("Count")

plt.subplot(1, 2, 2)
plt.scatter(df['RM'], df['PRICE'], alpha=0.6, color='darkorange')
plt.title("Rooms (RM) vs Price")
plt.xlabel("Average Rooms (RM)")
plt.ylabel("Price ($1000s)")
plt.tight_layout()
plt.show()

# 3. Data Pre-Processing: Standardization (Z-score) & Min-Max Scaling
std_scaler = StandardScaler()
x_train_std = std_scaler.fit_transform(x_train)
x_test_std = std_scaler.transform(x_test)

minmax_scaler = MinMaxScaler()
x_train_mm = minmax_scaler.fit_transform(x_train)

print("\nBefore Scaling (Row 0):", np.round(x_train[0][:5], 2))
print("After StandardScaler (Row 0):", np.round(x_train_std[0][:5], 2))
print("After MinMaxScaler (Row 0):", np.round(x_train_mm[0][:5], 2))
```


---


## 3. Single Unit Perceptron, McCulloch-Pitts & Multi-Layer Perceptron (AND / XOR)
* **App to Open:** Google Colab OR Jupyter Notebook.
* **How to Launch/Start:** Paste into code cell -> Press **`Shift + Enter`**.
* **Failsafe/Troubleshooting:** For the **4-input Perceptron (PYQ Papers 10, 12)**, the question asks to *accept inputs and weights from the user*. The code below uses `input()` with a safe fallback so you can type 4 numbers separated by spaces (e.g., `1 0 1 1`) during examiner testing.


### Execution: 4-Input Single Unit Perceptron Accepting Inputs & Weights from User (PYQ Papers 10 Q2 & 12 Q2)
```python
import numpy as np

# Accept 4 inputs, 4 weights, bias, and threshold from the user
# Example input to type when prompted: 1 0 1 1 (or press Enter to use default values)
inp_str = input("Enter 4 inputs separated by space (e.g. 1 0 1 1): ").strip()
w_str = input("Enter 4 weights separated by space (e.g. 0.5 0.5 0.5 0.5): ").strip()
bias_str = input("Enter bias (e.g. -1.0): ").strip()

x = np.array([float(i) for i in inp_str.split()]) if inp_str else np.array([1.0, 0.0, 1.0, 1.0])
w = np.array([float(i) for i in w_str.split()]) if w_str else np.array([0.5, 0.5, 0.5, 0.5])
bias = float(bias_str) if bias_str else -1.0
threshold = 0.0

# Net input calculation: y_in = sum(x_i * w_i) + bias
net_input = np.dot(x, w) + bias

# Step Activation Function
output = 1 if net_input >= threshold else 0

print(f"\nInputs (X): {x}")
print(f"Weights (W): {w}")
print(f"Bias: {bias} | Net Input: {net_input:.2f}")
print(f"Perceptron Output (Step Activation): {output}")
```


### Execution: Multi-Layer Perceptron (MLP) for AND Function & XOR Backpropagation + McCulloch-Pitts ANDNOT (PYQ Paper 17 Q2 & Manual 4)
```python
import numpy as np
import matplotlib.pyplot as plt
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense

# --- PART A: MLP Network for AND Function (PYQ Paper 17 Q2) ---
X_and = np.array([[0, 0], [0, 1], [1, 0], [1, 1]], dtype='float32')
y_and = np.array([[0], [0], [0], [1]], dtype='float32') # AND Truth Table

mlp_and = Sequential([
    Dense(4, input_dim=2, activation='relu'),
    Dense(1, activation='sigmoid')
])
mlp_and.compile(optimizer='adam', loss='binary_crossentropy', metrics=['accuracy'])
mlp_and.fit(X_and, y_and, epochs=500, verbose=0)

preds = (mlp_and.predict(X_and, verbose=0) > 0.5).astype(int)
print("MLP AND Gate Predictions:\nX1 X2 | Predicted Y")
for inp, p in zip(X_and.astype(int), preds):
    print(f" {inp[0]}  {inp[1]} |     {p[0]}")

# --- PART B: McCulloch-Pitts Neuron for ANDNOT Function (Manual 4a) ---
def mcp_andnot(x1, x2):
    net = (1 * x1) + (-1 * x2) # w1=1, w2=-1, theta=1
    return 1 if net >= 1 else 0

print("\nMcCulloch-Pitts ANDNOT Gate:\nX1 X2 | Y")
for x1 in [0, 1]:
    for x2 in [0, 1]:
        print(f" {x1}  {x2} | {mcp_andnot(x1, x2)}")

# --- PART C: Backpropagation Network from Scratch for XOR (Manual 4b) ---
def sigmoid(x): return 1 / (1 + np.exp(-x))
def sigmoid_deriv(x): return x * (1 - x)

X_xor = np.array([[0,0], [0,1], [1,0], [1,1]])
y_xor = np.array([[0], [1], [1], [0]])

np.random.seed(42)
w_hidden = np.random.uniform(size=(2, 2))
b_hidden = np.random.uniform(size=(1, 2))
w_out = np.random.uniform(size=(2, 1))
b_out = np.random.uniform(size=(1, 1))
lr = 0.1
errors = []

for epoch in range(10000):
    h_out = sigmoid(np.dot(X_xor, w_hidden) + b_hidden)
    final_out = sigmoid(np.dot(h_out, w_out) + b_out)
    err = y_xor - final_out
    errors.append(np.mean(np.abs(err)))

    d_out = err * sigmoid_deriv(final_out)
    d_hidden = d_out.dot(w_out.T) * sigmoid_deriv(h_out)

    w_out += h_out.T.dot(d_out) * lr
    b_out += np.sum(d_out, axis=0, keepdims=True) * lr
    w_hidden += X_xor.T.dot(d_hidden) * lr
    b_hidden += np.sum(d_hidden, axis=0, keepdims=True) * lr

print("\nXOR Backpropagation Output:\n", np.round(final_out).astype(int))
plt.plot(errors); plt.title("XOR Error vs Epochs"); plt.xlabel("Epochs"); plt.ylabel("Error"); plt.grid(); plt.show()
```


---


## 4. FeedForward NN / MLP / Single Perceptron / DNN on MNIST & Fashion MNIST
* **App to Open:** Google Colab OR Jupyter Notebook.
* **How to Launch/Start:** Paste the block matching your question -> Press **`Shift + Enter`**.
* **Failsafe/Troubleshooting:** Both `mnist` and `fashion_mnist` have the exact same shape `(60000, 28, 28)` and `10` classes. Switching between them only requires changing `mnist.load_data()` to `fashion_mnist.load_data()`.


### Execution: Single Layer Perceptron on MNIST Dataset in Keras (PYQ Papers 5 Q1.B & 8 Q1.A)
```python
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Flatten, Dense

# 1. Load & Normalize MNIST
(x_train, y_train), (x_test, y_test) = tf.keras.datasets.mnist.load_data()
x_train, x_test = x_train / 255.0, x_test / 255.0

# 2. Single Perceptron Model (No hidden layers - directly Flatten -> 10-class Output Perceptron)
model = Sequential([
    Flatten(input_shape=(28, 28)),
    Dense(10, activation='softmax') # Single layer perceptron classifier
])

model.compile(optimizer='adam', loss='sparse_categorical_crossentropy', metrics=['accuracy'])
model.fit(x_train, y_train, epochs=5, batch_size=128, validation_split=0.2)

loss, acc = model.evaluate(x_test, y_test, verbose=0)
print(f"Single Perceptron Test Loss: {loss:.4f} | Test Accuracy: {acc:.4f}")
```


### Execution: MLP / FeedForward NN / Deep Neural Network (DNN) with Backpropagation on MNIST or Fashion MNIST (PYQ Papers 2, 4, 5, 9, 14, 15, 16, 18)
```python
import tensorflow as tf
import matplotlib.pyplot as plt
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Flatten, Dense

# 1. Select Dataset: Use mnist OR fashion_mnist based on Question Paper
(x_train, y_train), (x_test, y_test) = tf.keras.datasets.mnist.load_data()
# For Fashion MNIST (PYQ Papers 4 Q1.A & 9 Q1.A), uncomment below line:
# (x_train, y_train), (x_test, y_test) = tf.keras.datasets.fashion_mnist.load_data()

# 2. Normalize pixel values (0-255 -> 0-1)
x_train = x_train.astype('float32') / 255.0
x_test = x_test.astype('float32') / 255.0

# 3. Build Multi-Layer Perceptron (MLP) / FeedForward DNN
model = Sequential([
    Flatten(input_shape=(28, 28)),
    Dense(256, activation='relu'), # Hidden Layer 1 (or 'sigmoid')
    Dense(128, activation='relu'), # Hidden Layer 2
    Dense(10, activation='softmax') # Output Layer (10 classes)
])

# 4. Compile & Train with Backpropagation (Adam optimizer)
model.compile(optimizer='adam', loss='sparse_categorical_crossentropy', metrics=['accuracy'])
history = model.fit(x_train, y_train, epochs=10, batch_size=256, validation_split=0.2)

# 5. Evaluate on Test Set
test_loss, test_acc = model.evaluate(x_test, y_test, verbose=0)
print(f"\nTest Loss: {test_loss:.4f} | Test Accuracy: {test_acc:.4f}")

# 6. Plot Training vs Validation Accuracy & Loss
plt.figure(figsize=(12, 4))
plt.subplot(1, 2, 1)
plt.plot(history.history['accuracy'], label='Train Accuracy')
plt.plot(history.history['val_accuracy'], label='Val Accuracy')
plt.title('Accuracy vs Epochs'); plt.xlabel('Epochs'); plt.ylabel('Accuracy'); plt.legend(); plt.grid(True)

plt.subplot(1, 2, 2)
plt.plot(history.history['loss'], label='Train Loss')
plt.plot(history.history['val_loss'], label='Val Loss')
plt.title('Loss vs Epochs'); plt.xlabel('Epochs'); plt.ylabel('Loss'); plt.legend(); plt.grid(True)
plt.show()
```


---


## 5. Regularization Techniques: Dataset Augmentation, Dropout & Early Stopping
* **App to Open:** Google Colab OR Jupyter Notebook.
* **How to Launch/Start:** Paste the code block -> Press **`Shift + Enter`**.
* **Failsafe/Troubleshooting:** If `cifar10` takes too long to train on a CPU-only lab PC, slice the dataset to the first 5,000 samples (`x_train = x_train[:5000]; y_train = y_train[:5000]`) and set `epochs=5` so it finishes in 20 seconds.


### Execution: Dataset Augmentation, Dropout & Early Stopping in Keras (PYQ Papers 2, 6, 7, 8, 13, 15 & Manual 5)
```python
import tensorflow as tf
from tensorflow.keras.datasets import cifar10
from tensorflow.keras.preprocessing.image import ImageDataGenerator
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Conv2D, MaxPooling2D, Flatten, Dense, Dropout
from tensorflow.keras.callbacks import EarlyStopping
from tensorflow.keras.utils import to_categorical

# 1. Load & Preprocess Data (Using subset of 10,000 for fast exam execution)
(x_train, y_train), (x_test, y_test) = cifar10.load_data()
x_train, y_train = x_train[:10000].astype('float32') / 255.0, to_categorical(y_train[:10000], 10)
x_test, y_test = x_test[:2000].astype('float32') / 255.0, to_categorical(y_test[:2000], 10)

# 2. Regularization 1: Dataset Augmentation (PYQ Papers 6, 7, 8, 13)
datagen = ImageDataGenerator(
    rotation_range=15,
    width_shift_range=0.1,
    height_shift_range=0.1,
    horizontal_flip=True
)
datagen.fit(x_train)

# 3. Regularization 2: Dropout Layers inside CNN/DNN (PYQ Papers 2, 13, 15)
model = Sequential([
    Conv2D(32, (3, 3), activation='relu', input_shape=(32, 32, 3)),
    MaxPooling2D(pool_size=(2, 2)),
    Dropout(0.25), # Drops 25% of neurons randomly

    Conv2D(64, (3, 3), activation='relu'),
    MaxPooling2D(pool_size=(2, 2)),
    Dropout(0.25),

    Flatten(),
    Dense(256, activation='relu'),
    Dropout(0.5),  # Drops 50% of neurons before output layer
    Dense(10, activation='softmax')
])

model.compile(optimizer='adam', loss='categorical_crossentropy', metrics=['accuracy'])

# 4. Regularization 3: Early Stopping Callback (PYQ Paper 15 & Manual 5)
early_stop = EarlyStopping(monitor='val_loss', patience=3, restore_best_weights=True)

# 5. Train with Augmented Data Flow + Early Stopping
history = model.fit(
    datagen.flow(x_train, y_train, batch_size=64),
    epochs=15,
    validation_data=(x_test, y_test),
    callbacks=[early_stop]
)

test_loss, test_acc = model.evaluate(x_test, y_test, verbose=2)
print(f"Final Test Accuracy with Regularization: {test_acc:.4f}")
```


---


## 6. Convolutional Neural Network (CNN) on MNIST, Fashion MNIST & CIFAR-10
* **App to Open:** Google Colab OR Jupyter Notebook.
* **How to Launch/Start:** Paste code -> Press **`Shift + Enter`**.
* **Failsafe/Troubleshooting:** For 28x28 grayscale images (`mnist` / `fashion_mnist`), always reshape to `(-1, 28, 28, 1)` and set `input_shape=(28, 28, 1)`. For 32x32 RGB (`cifar10`), `input_shape` is `(32, 32, 3)`.


### Execution: Train & Test CNN on MNIST OR Fashion MNIST (Convnet + Classifier) (PYQ Papers 3 Q1.A, 11 Q2, 14 Q2, 19 Q2)
```python
import tensorflow as tf
import matplotlib.pyplot as plt
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Conv2D, MaxPooling2D, Flatten, Dense, Dropout

# 1. Load Dataset (Switch between mnist and fashion_mnist as needed)
(x_train, y_train), (x_test, y_test) = tf.keras.datasets.fashion_mnist.load_data()
# For MNIST digits (PYQ Paper 11 Q2), use:
# (x_train, y_train), (x_test, y_test) = tf.keras.datasets.mnist.load_data()

# 2. Reshape to (N, 28, 28, 1) and Normalize to [0, 1]
x_train = x_train.reshape(-1, 28, 28, 1).astype('float32') / 255.0
x_test = x_test.reshape(-1, 28, 28, 1).astype('float32') / 255.0

# 3. Build CNN: Convnet Base + Dense Classifier Head (PYQ Paper 3 Q1.A)
model = Sequential([
    # Convnet Feature Extractor
    Conv2D(32, (3, 3), activation='relu', input_shape=(28, 28, 1)),
    MaxPooling2D((2, 2)),
    Conv2D(64, (3, 3), activation='relu'),
    MaxPooling2D((2, 2)),

    # Adding Classifier on top of Convnet
    Flatten(),
    Dense(128, activation='relu'),
    Dropout(0.5),
    Dense(10, activation='softmax')
])

model.summary()

# 4. Compile, Train & Evaluate
model.compile(optimizer='adam', loss='sparse_categorical_crossentropy', metrics=['accuracy'])
history = model.fit(x_train, y_train, epochs=5, batch_size=64, validation_split=0.2)

test_loss, test_acc = model.evaluate(x_test, y_test, verbose=1)
print(f"\nCNN Test Accuracy: {test_acc * 100:.2f}%")
```
* **To Predict a Local Image on CIFAR-10 (Manual 6b):**
  ```python
  from tensorflow.keras.preprocessing import image
  img = image.load_img("sample.jpg", target_size=(32, 32))
  img_arr = np.expand_dims(image.img_to_array(img) / 255.0, axis=0)
  pred = model.predict(img_arr)
  print("Predicted Class:", np.argmax(pred))
  ```


---


## 7. Recurrent Neural Network (RNN) for Character / Digit Recognition (MNIST)
* **App to Open:** Google Colab OR Jupyter Notebook.
* **How to Launch/Start:** Paste the Keras RNN code below -> Press **`Shift + Enter`**.
* **Failsafe/Troubleshooting:** PYQ Papers 13 Q1 and 17 Q1 specifically ask for **"RNN for character recognition in Keras (Use MNIST dataset)"**. Because MNIST images are `(28, 28)`, each image is directly passed to `SimpleRNN` or `LSTM` with `input_shape=(28, 28)` (28 time steps of 28 pixel values)—no 4D channel reshaping needed!


### Execution: Train & Test RNN for Character/Digit Recognition in Keras using MNIST (PYQ Papers 13 Q1 & 17 Q1 & Manual 7)
```python
import tensorflow as tf
import matplotlib.pyplot as plt
from tensorflow.keras.datasets import mnist
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import SimpleRNN, LSTM, Dense, Dropout

# 1. Load MNIST Dataset (Treated as 28 sequences of 28 pixels each)
(x_train, y_train), (x_test, y_test) = mnist.load_data()
x_train = x_train.astype('float32') / 255.0
x_test = x_test.astype('float32') / 255.0

# 2. Build RNN Model in Keras (input_shape = 28 timesteps x 28 features)
model = Sequential([
    SimpleRNN(128, input_shape=(28, 28), activation='relu'), # Can also use LSTM(128, input_shape=(28, 28))
    Dropout(0.2),
    Dense(64, activation='relu'),
    Dense(10, activation='softmax')
])

model.summary()

# 3. Compile & Train RNN
model.compile(optimizer='adam', loss='sparse_categorical_crossentropy', metrics=['accuracy'])
history = model.fit(x_train, y_train, epochs=5, batch_size=128, validation_split=0.2)

# 4. Evaluate RNN on Test Data
test_loss, test_acc = model.evaluate(x_test, y_test, verbose=1)
print(f"\nRNN Test Loss: {test_loss:.4f} | RNN Test Accuracy: {test_acc * 100:.2f}%")

# 5. Plot Loss & Accuracy Curves
plt.figure(figsize=(10, 4))
plt.subplot(1, 2, 1); plt.plot(history.history['accuracy'], label='Train Acc'); plt.plot(history.history['val_accuracy'], label='Val Acc'); plt.title('RNN Accuracy'); plt.legend()
plt.subplot(1, 2, 2); plt.plot(history.history['loss'], label='Train Loss'); plt.plot(history.history['val_loss'], label='Val Loss'); plt.title('RNN Loss'); plt.legend()
plt.show()
```


---


## 8. LSTM & Early Stopping for Sentiment Classification of Movie Reviews (IMDB)
* **App to Open:** Google Colab OR Jupyter Notebook.
* **How to Launch/Start:** Paste the code block -> Press **`Shift + Enter`**.
* **Failsafe/Troubleshooting:** Full IMDB training (`25,000` reviews) can take 10+ minutes on CPU. Slicing `x_train[:5000]` and `x_test[:1000]` trains in under 30 seconds while giving ~83% accuracy and triggering `EarlyStopping` cleanly.


### Execution: Regularization Technique of Early Stopping in Sentiment Classification of Movie Reviews (IMDB + LSTM) (PYQ Papers 3 Q1.B & 9 Q1.B & Manual 8)
```python
import numpy as np
import matplotlib.pyplot as plt
from tensorflow.keras.datasets import imdb
from tensorflow.keras.preprocessing.sequence import pad_sequences
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Embedding, LSTM, Dense, Dropout
from tensorflow.keras.callbacks import EarlyStopping

# 1. Load IMDB Movie Reviews Dataset (Top 10,000 most frequent words)
max_features = 10000
max_len = 150
(x_train, y_train), (x_test, y_test) = imdb.load_data(num_words=max_features)

# Use 10,000 train / 2,000 test reviews for fast exam execution
x_train, y_train = x_train[:10000], y_train[:10000]
x_test, y_test = x_test[:2000], y_test[:2000]

# 2. Pad Sequences to Uniform Length (150 words per review)
x_train = pad_sequences(x_train, maxlen=max_len)
x_test = pad_sequences(x_test, maxlen=max_len)
print("Padded Train Shape:", x_train.shape, "| Test Shape:", x_test.shape)

# 3. Build LSTM Model for Binary Sentiment Classification (Positive=1, Negative=0)
model = Sequential([
    Embedding(max_features, 128, input_length=max_len),
    LSTM(128, dropout=0.2),
    Dropout(0.3),
    Dense(1, activation='sigmoid')
])

model.compile(optimizer='adam', loss='binary_crossentropy', metrics=['accuracy'])

# 4. Early Stopping Regularization Callback (PYQ Papers 3 Q1.B & 9 Q1.B)
early_stop = EarlyStopping(
    monitor='val_loss',
    patience=2,
    restore_best_weights=True,
    verbose=1
)

# 5. Train Model with EarlyStopping
history = model.fit(
    x_train, y_train,
    epochs=10,
    batch_size=64,
    validation_split=0.2,
    callbacks=[early_stop]
)

# 6. Evaluate & Plot Results
test_loss, test_acc = model.evaluate(x_test, y_test, batch_size=64)
print(f"\nMovie Review Sentiment Test Loss: {test_loss:.4f} | Test Accuracy: {test_acc * 100:.2f}%")

plt.figure(figsize=(10, 4))
plt.subplot(1, 2, 1)
plt.plot(history.history['accuracy'], label='Train Accuracy')
plt.plot(history.history['val_accuracy'], label='Val Accuracy')
plt.title('Sentiment Classification Accuracy'); plt.xlabel('Epochs'); plt.legend()

plt.subplot(1, 2, 2)
plt.plot(history.history['loss'], label='Train Loss')
plt.plot(history.history['val_loss'], label='Val Loss')
plt.title('Sentiment Classification Loss (Early Stopping)'); plt.xlabel('Epochs'); plt.legend()
plt.show()
```
