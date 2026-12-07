# 📊 Data Analysis Studio

**An all-in-one, no-code workspace for data analysis, preprocessing, machine learning, deep learning and model explainability, built with Streamlit.**

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Charts-3F4F75?logo=plotly&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

Data Analysis Studio lets you load a dataset (built-in or your own CSV), explore it, clean it, train and compare machine learning models, watch a neural network learn live, explain the results, and export everything, all from one interactive web interface and without writing any code.

---

## 📑 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Supported Algorithms](#-supported-algorithms)
- [Screenshots](#-screenshots)
- [Notes and Limitations](#-notes-and-limitations)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)

---

## ✨ Features

### 📁 Data Sources
- Built-in datasets: **iris**, **titanic**, **tips**, **diamonds** (loaded through seaborn)
- Upload your own **CSV** file
- One-click **reset to original data** at any time

### 🏠 Smart Dashboard
- KPI cards: total rows, features, completeness, missing cells, duplicates, memory usage
- Feature distribution, outlier box plot, completeness-by-feature and feature-type charts
- Quick-action buttons to jump to EDA, cleaning, ML or deep learning

### 🧹 Preprocessing Toolkit (12 tools)
| Tool | What it does |
|---|---|
| AI Suggestions | Rule-based dataset audit with recommended preprocessing steps |
| Missing Values & Imputation | Median / mean / most-frequent imputation with a change log |
| Encoding | One-Hot, Ordinal and Label encoding |
| Feature Scaling | StandardScaler, MinMaxScaler, RobustScaler |
| Transformation | Log1p, square root, square, absolute value, Z-score |
| Binning & Discretization | Equal-width and equal-frequency (quantile) bins |
| Duplicates & Outliers | Duplicate removal, IQR outlier detection, removal or capping |
| Feature Engineering | Interaction features, log features, date parts, column removal |
| Feature Selection | Manual removal, low-variance filter, high-correlation detection |
| Date & Time Processing | Extract year, quarter, month, day, weekday, hour, minute, weekend flag |
| Text Processing | Trim, lowercase, uppercase, replace, text length, word count |
| Data Type Conversion | string, numeric, integer, float, datetime, category, boolean |

### 🔬 Exploration and Visualization
- **Overview** with a completeness gauge, column-type donut chart, data preview and column info
- **Advanced EDA** with distributions, category frequencies, correlation matrix and strongest relationships
- **Null Values** report with a missing-value map
- **Summary** statistics for all columns
- **Interactive Charts**: histogram, box, violin, scatter, bar, pie, correlation heatmap and scatter matrix

### 🤖 Supervised Learning
- Automatic **Classification / Regression** detection
- **"Suggest best model"** compares every candidate with cross-validation and explains the winner
- Train / validation / test workflow, with the test set kept untouched until the final evaluation
- Metrics, confusion matrix, classification report, actual-vs-predicted plot and error distribution
- Overfitting detection with plain-language comments on the results
- **AutoML hyperparameter tuning** using `RandomizedSearchCV`
- **Interactive prediction form** to try the trained model on new inputs

### 🧠 Deep Learning Lab
- Configurable neural network (MLP): up to 4 hidden layers, 1 to 512 neurons each
- Choice of activation, learning rate, batch size, L2 regularization and epochs
- **Live training animation** of the network (weights, neuron activity) plus loss and validation curves
- Quick AI hyperparameter search with cross-validation

### 🧭 Unsupervised Learning
- **K-Means, Gaussian Mixture, Agglomerative, Birch, DBSCAN**
- Internal quality metrics: Silhouette, Davies-Bouldin and Calinski-Harabasz
- Cluster size charts and downloadable clustered dataset

### 🔍 Explainability
- Permutation feature importance
- Optional **SHAP** summary plot
- Train-versus-test generalisation check and per-class performance

### 📦 Reports and Export
- Download data as **CSV**, **Excel** or a **JSON profile**
- Download a **PDF report** (dataset overview and model evaluation)
- Download a **text model report**
- Export a trained model as a **`.pkl`** file

### 🎨 Interface
- Light / dark mode toggle
- Show / hide sidebar
- Animated, responsive layout

---

## 🛠 Tech Stack

| Area | Libraries |
|---|---|
| Web app | Streamlit |
| Data handling | pandas, NumPy |
| Visualization | Plotly, seaborn, matplotlib |
| Machine learning | scikit-learn, SciPy |
| Explainability (optional) | SHAP |
| Reports (optional) | ReportLab, openpyxl |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.9 or newer
- `pip`
- Internet access on first run (the built-in datasets are downloaded by seaborn)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/ahsanullahghani000-png/Data-Science-AI-projects.git
cd Data-Science-AI-projects

# 2. (Recommended) create and activate a virtual environment
python -m venv venv

# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt
```

> If the app lives in a sub-folder of the repository, `cd` into that folder before running the commands above.

### Run the app

```bash
streamlit run app.py
```

The app opens automatically at `http://localhost:8501`.

---

## 📖 Usage

1. **Choose data**: pick a built-in dataset or upload a CSV from the sidebar.
2. **Explore**: use the Dashboard, Overview, Advanced EDA, Null Values and Charts pages.
3. **Clean and prepare**: open **Preprocessing** and apply the tools you need (imputation, encoding, scaling, outliers, and so on).
4. **Pick a learning type**: supervised (classification or regression) or unsupervised (clustering).
5. **Train**: use **Modeling** for classic ML (with AutoML tuning) or **Deep Learning** for the neural network lab.
6. **Interpret**: check **Explainability** for feature importance, SHAP and generalisation.
7. **Export**: download the cleaned data, reports and trained model from **Reports & Export**.

### Using an exported model

```python
import pickle
import pandas as pd

with open("random_forest.pkl", "rb") as f:
    payload = pickle.load(f)

pipeline = payload["pipeline"]          # scikit-learn models
# Deep-learning exports contain: preprocessor, network, y_scaler

new_data = pd.DataFrame([{ "feature_1": 1.0, "feature_2": "A" }])
print(pipeline.predict(new_data))
```

> ⚠️ Only load `.pkl` files from sources you trust. Unpickling untrusted files can execute arbitrary code.

---

## 📂 Project Structure

```
Data-Science-AI-projects/
├── app.py              # Main Streamlit application
├── requirements.txt    # Python dependencies
└── README.md           # Project documentation
```

---

## 🧮 Supported Algorithms

**Classification:** Logistic Regression, Decision Tree, Random Forest, Extra Trees, SVM, Naive Bayes, Gradient Boosting (HistGradientBoosting), K-Nearest Neighbors, AdaBoost, Linear Discriminant Analysis, Quadratic Discriminant Analysis

**Regression:** Linear, Ridge, Lasso, Elastic Net, Decision Tree, Random Forest, Extra Trees, SVR, Gradient Boosting (HistGradientBoosting), K-Nearest Neighbors, AdaBoost

**Neural network:** Multi-layer Perceptron (MLPClassifier / MLPRegressor)

**Clustering:** K-Means, Gaussian Mixture, Agglomerative Clustering, Birch, DBSCAN

**AutoML tuning:** Random Forest, Extra Trees, Decision Tree, KNN, Logistic Regression, SVM, Gradient Boosting

---

## 🖼 Screenshots

> Add screenshots of your app here. Example:

| Dashboard | Deep Learning Lab |
|---|---|
| ![Dashboard](docs/dashboard.png) | ![Deep Learning](docs/deep-learning.png) |

---

## ⚠️ Notes and Limitations

- Model scores are estimates on a held-out test split and do not guarantee future performance.
- Feature importance and SHAP values are diagnostics, **not proof of causation**.
- Avoid features that reveal the target (data leakage), otherwise scores will look unrealistically high.
- Some operations use a random sample on large datasets (for example model comparison and scatter plots) to stay fast.
- The Preprocessing pages transform the working dataset. Model training uses its own leakage-safe pipeline, fitted on training data only.
- SHAP and PDF export are optional: install `shap` and `reportlab` to enable them.

---

## 🤝 Contributing

Contributions, issues and feature requests are welcome.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License**. Add a `LICENSE` file to the repository to make it official.

---

## 👤 Author

**Ahsan Ghani**

- GitHub: [ahsanullahghani000-png](https://github.com/ahsanullahghani000-png)
- LinkedIn: [Ahsan Ghani](https://www.linkedin.com/in/ahsan-ghani-843434351/)
- Repository: [Data-Science-AI-projects](https://github.com/ahsanullahghani000-png/Data-Science-AI-projects)

---

⭐ If you find this project useful, consider giving it a star on GitHub!
