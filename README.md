# 🌾 Crop Recommendation System using Machine Learning

A machine learning and web-based decision support project that recommends the most suitable crop to cultivate based on **soil nutrient levels (N, P, K, pH)** and **climatic conditions (temperature, humidity, rainfall)**. The project compares five supervised classification algorithms in a Jupyter notebook (`crop.ipynb`) and deploys the best-performing model—**Random Forest Classifier**—in an interactive **Streamlit** web application (`app.py`).

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Project Structure](#-project-structure)
- [Dataset & Features](#-dataset--features)
- [Machine Learning Algorithms & Performance](#-machine-learning-algorithms--performance)
- [Web Application & Input Validation](#-web-application--input-validation)
- [Applications](#-applications)
- [Real-World Use Cases](#-real-world-use-cases)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Known Observations / Notes](#-known-observations--notes)

---

## 🔍 Project Overview

Choosing the right crop for a given soil profile and local climate is critical for maximizing agricultural yield and minimizing resource waste. This project addresses that challenge in two parts:

1. **Exploratory Modeling & Benchmarking (`crop.ipynb`)**:
   - Normalizes the 7 numerical soil and weather inputs using `MinMaxScaler`.
   - Demonstrates target encoding via `OneHotEncoder` (Cell 1) and `LabelEncoder` (Cell 2).
   - Evaluates **5 multi-class classification algorithms** using an 80/20 stratified train-test split (`random_state=42`).
   - Generates classification reports, an accuracy comparison bar chart, and confusion matrix heatmaps for every model.
   - Identifies **Random Forest** as the top-performing model (**99.55%** test accuracy).

2. **Interactive Web Application (`app.py`)**:
   - Provides a styled Streamlit UI where users input 7 soil and weather parameters.
   - Enforces safe agronomic boundary checks (`MIN_CONDITIONS` / `MAX_CONDITIONS`) before making predictions.
   - Scales the validated input and predicts the recommended crop using a `RandomForestClassifier` (`n_estimators=200`, `random_state=42`).

---

## 📁 Project Structure

```text
Crop-recommendation-system-using-Machine-Learning/
├── app.py                     # Streamlit web application for real-time crop prediction
├── crop.ipynb                 # Jupyter notebook for preprocessing, training & model comparison
├── Crop_recommendation.xls    # Crop soil & climate dataset (22 crop classes)
└── README.md                  # Project documentation
```

---

## 📊 Dataset & Features

The dataset (sourced from **IEEE Dataport**, as noted in the original project description) covers **22 crop varieties**. In `crop.ipynb`, the 20% stratified test split (`test_size=0.2`, `stratify=y`) contains **440 test samples** (20 samples per crop), corresponding to **2,200 total samples** (100 per crop) in the notebook dataset.

### Input Features (7)

| Feature | Description | UI Range (`app.py`) | Safe Validation Range (`app.py`) |
| :--- | :--- | :---: | :---: |
| **`N`** | Nitrogen content in soil | `0 – 200` | `10 – 150` |
| **`P`** | Phosphorus content in soil | `0 – 200` | `5 – 150` |
| **`K`** | Potassium content in soil | `0 – 200` | `5 – 205` |
| **`temperature`** | Ambient temperature (°C) | `0.0 – 50.0` | `5 – 40` |
| **`humidity`** | Relative humidity (%) | `0.0 – 100.0` | `20 – 95` |
| **`ph`** | Soil pH level | `0.0 – 14.0` | `4.5 – 9.0` |
| **`rainfall`** | Rainfall (mm) | `0.0 – 500.0` | `50 – 300` |

### Target Classes (22 Crops)

`apple`, `banana`, `blackgram`, `chickpea`, `coconut`, `coffee`, `cotton`, `grapes`, `jute`, `kidneybeans`, `lentil`, `maize`, `mango`, `mothbeans`, `mungbean`, `muskmelon`, `orange`, `papaya`, `pigeonpeas`, `pomegranate`, `rice`, `watermelon`.

---

## 🤖 Machine Learning Algorithms & Performance

In `crop.ipynb`, all models are trained on `MinMaxScaler`-normalized features with an **80% / 20% stratified split** (`440` test samples total, `20` samples per crop).

| Rank | Algorithm | Implementation & Hyperparameters (`crop.ipynb`) | Test Accuracy | Macro Avg F1 |
| :---: | :--- | :--- | :---: | :---: |
| **1** | **Random Forest** ⭐ | `RandomForestClassifier(n_estimators=100, random_state=42)` | **99.55%** | **1.00** |
| **2** | **Support Vector Machine (SVM)** | `SVC(kernel='rbf', probability=True)` | **98.64%** | **0.99** |
| **2** | **Neural Network (MLP)** | `MLPClassifier(hidden_layer_sizes=(64, 32), max_iter=500, random_state=42)` | **98.64%** | **0.99** |
| **4** | **K-Nearest Neighbors (KNN)** | `KNeighborsClassifier(n_neighbors=5)` | **98.18%** | **0.98** |
| **5** | **Decision Tree** | `DecisionTreeClassifier(random_state=42)` | **97.95%** | **0.98** |

> ⭐ **Selected Production Model:** **Random Forest** was chosen for `app.py` due to achieving the highest accuracy (`99.55%` in `crop.ipynb`) and strong generalization across all 22 crop classes (`n_estimators=200` in `app.py`).

### Preprocessing Pipeline

- **Feature Scaling:** `MinMaxScaler()` transforms all 7 numerical features into the `[0, 1]` range.
- **Label Encoding:**
  - `LabelEncoder()` encodes the 22 string crop labels into integers (`0–21`) for scikit-learn multi-class training in `crop.ipynb`.
  - `OneHotEncoder(sparse=False, drop=None)` is also demonstrated in Cell 1 of `crop.ipynb` for tabular preprocessing.

---

## 🌐 Web Application & Input Validation

The Streamlit app (`app.py`) provides an interactive interface with:

- **Custom Styling:** Gradient typography, translucent card layout, styled numeric inputs, and hover-animated action button.
- **Pre-Prediction Guardrails:** Before invoking `rf.predict()`, `app.py` checks inputs against `MIN_CONDITIONS` and `MAX_CONDITIONS`. If any input is outside viable agricultural bounds (e.g., extreme temperature, pH, or nutrient deficiency/excess), the app displays:
  > ❌ *Conditions are outside the safe range for crop growth.*
- **Prediction Output:** For valid inputs, the app scales the sample using the fitted `MinMaxScaler` and outputs the recommended crop from the Random Forest classifier.

---

## 🚀 Applications

1. **Precision Agriculture Systems:** Guides targeted crop selection based on measured soil chemistry and local microclimate data.
2. **Smart Farming & IoT Dashboards:** Can serve as the inference backend for soil NPK, pH, temperature, and moisture sensor networks.
3. **Agricultural Advisory Portals:** Assists agronomists, extension officers, and farmer cooperatives in providing data-driven seasonal planting advice.
4. **Land-Use & Crop Diversification Planning:** Helps regional planners and agribusinesses evaluate alternative high-suitability crops when climate or soil profiles shift.
5. **Agri-Fintech & Crop Insurance:** Supports risk assessment and crop suitability verification for agricultural loans and insurance underwriting.
6. **Academic & ML Prototyping:** Serves as a clear benchmark reference comparing classical tree-based, kernel-based, distance-based, and neural multi-class classifiers on tabular agronomic data.

---

## 💡 Real-World Use Cases

- **Individual Farmer Planting Decisions:** A farmer enters recent soil-test results (`N`, `P`, `K`, `pH`) alongside seasonal temperature, humidity, and expected rainfall to identify the best-suited crop before sowing.
- **Post-Harvest Crop Rotation:** After harvesting a nutrient-depleting crop (e.g., rice or maize), updated soil nutrient values can be entered to select a compatible next-season crop (such as pulses like `chickpea`, `lentil`, or `mungbean`).
- **Screening Non-Viable Soil/Climate Conditions:** The built-in validation layer in `app.py` immediately flags extreme conditions (e.g., `pH < 4.5` or `> 9.0`, `rainfall < 50 mm`, or `temperature > 40 °C`) before running model inference, preventing misleading recommendations.
- **Model Benchmarking in Agronomy Data Science:** Researchers can use `crop.ipynb` to compare precision/recall trade-offs on closely overlapping crops (such as `blackgram`, `lentil`, `mothbeans`, and `jute`/`rice`).

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **Web Framework:** Streamlit
- **Data Manipulation:** Pandas
- **Machine Learning & Preprocessing:** scikit-learn (`RandomForestClassifier`, `DecisionTreeClassifier`, `SVC`, `KNeighborsClassifier`, `MLPClassifier`, `MinMaxScaler`, `LabelEncoder`, `OneHotEncoder`, `train_test_split`, `classification_report`, `confusion_matrix`, `accuracy_score`)
- **Visualization (`crop.ipynb`):** Matplotlib, Seaborn

---

## ⚙️ Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Sinchana-m-b/Crop-recommendation-system-using-Machine-Learning.git
cd Crop-recommendation-system-using-Machine-Learning
```

### 2. Install Dependencies

```bash
pip install streamlit pandas scikit-learn matplotlib seaborn xlrd
```

### 3. Prepare the Dataset File

> **Important:** The repository includes `Crop_recommendation.xls`, whereas `app.py` expects `Crop_recommendation.csv` in the project root (and `crop.ipynb` references `C:/Users/HP/Downloads/Crop_data.csv`).

Before running `app.py`, convert `Crop_recommendation.xls` to `Crop_recommendation.csv` (or update `pd.read_csv(...)` in `app.py` to `pd.read_excel("Crop_recommendation.xls")`):

```bash
python -c "import pandas as pd; pd.read_excel('Crop_recommendation.xls').to_csv('Crop_recommendation.csv', index=False)"
```

### 4. Run the Streamlit Web App

```bash
streamlit run app.py
```

### 5. Run the Model Comparison Notebook (Optional)

Update the dataset path in `crop.ipynb` (`df = pd.read_csv(...)`) to point to your local CSV file, then launch Jupyter:

```bash
jupyter notebook crop.ipynb
```

---

## 📝 Known Observations / Notes

- **Dataset Path & Format Mismatch:** The repository ships `Crop_recommendation.xls`, while `app.py` reads `"Crop_recommendation.csv"` and `crop.ipynb` reads `"C:/Users/HP/Downloads/Crop_data.csv"`.
- **Notebook vs. App Estimator Count:** `crop.ipynb` benchmarks `RandomForestClassifier(n_estimators=100, random_state=42)`, whereas `app.py` trains `RandomForestClassifier(n_estimators=200, random_state=42)`.
- **App Retraining on Startup:** `app.py` fits the `MinMaxScaler` and `RandomForestClassifier` on startup rather than loading serialized `.pkl` artifacts, and applies `MinMaxScaler.fit_transform` before `train_test_split`.
