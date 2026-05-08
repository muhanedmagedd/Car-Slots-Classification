# Car Slots Classification using SVM

## Overview
A Computer Vision project for classifying parking slots as:

- Empty
- Not Empty

The project uses image preprocessing and Support Vector Machine (SVM) classification with hyperparameter tuning using GridSearchCV.

---

## Features
- Parking slot classification
- Image preprocessing and resizing
- SVM classification
- Hyperparameter tuning using GridSearchCV
- Accuracy evaluation
- Train/Test split support

---

## Technologies Used
- Python
- OpenCV
- NumPy
- Scikit-learn

---

## Project Structure

```bash
car-slots-classification/
│
├── clf-data/
│   ├── empty/
│   └── not_empty/
│
├── main.py
└── README.md
```

---

## Installation

### Clone the repository

```bash
git clone <your-repo-url>
cd car-slots-classification
```

### Install dependencies

```bash
pip install opencv-python numpy scikit-learn
```

---

## How It Works

### 1. Dataset Loading
The dataset contains two categories:
- `empty`
- `not_empty`

Images are loaded from both folders.

---

### 2. Image Preprocessing
Each image is:
- Resized to `5x5`
- Converted from BGR to RGB
- Flattened into a 1D vector

---

### 3. Train/Test Split
The dataset is divided into:
- Training set
- Testing set

Using:

```python
train_test_split()
```

---

### 4. Model Training
The project uses:

```python
SVC()
```

for image classification.

---

### 5. Hyperparameter Tuning
Best parameters are selected using:

```python
GridSearchCV()
```

Tuned parameters:
- `gamma`
- `C`

---

### 6. Model Evaluation
Predictions are evaluated using:

```python
accuracy_score()
```

---

## Run the Project

```bash
python main.py
```

---

## Example Output

```text
Accuracy Score For Image Classification = 98.2 %
```

---

## Notes
- Small image size improves training speed.
- Flattening converts images into vectors suitable for traditional ML models.
- High gamma may cause overfitting.
- Low gamma may cause underfitting.

---

## Future Improvements
- CNN-based parking classification
- Real-time parking monitoring
- Parking slot detection
- Web dashboard
- Mobile application integration

---