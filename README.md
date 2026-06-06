# Data Science & Machine Learning Portfolio: Solved Assignments

Welcome to this comprehensive portfolio of **20 Solved Data Science Assignments**. This repository covers a wide spectrum of data science methodologies, including exploratory data analysis (EDA), statistical modeling, classical machine learning algorithms, ensemble methods, deep learning, natural language processing (NLP), and time-series forecasting. 

Each assignment contains:
1. **Jupyter Notebook (`.ipynb`)**: Solved Python implementation with detailed explanations and annotations.
2. **Problem Statement (`.docx` or `.txt`)**: Detailed background context, objectives, and task guidelines.
3. **Dataset (`.csv`, `.xlsx`, etc.)**: Raw datasets used for training and evaluating the models.

---

## 📌 Directory & Topic Map

Here is a quick directory mapping of all the assignments and the respective topics they cover:

| Folder | Assignment Topic | Primary Techniques / Models | Key Libraries |
| :--- | :--- | :--- | :--- |
| **[Assignment 01](./Assignment%2001)** | Basic Statistics - Level 1 | Descriptive Stats, Standardization, One-Hot Encoding | `pandas`, `numpy`, `matplotlib`, `scikit-learn` |
| **[Assignment 02](./Assignment%2002)** | Basic Statistics - Level 2 | Confidence Intervals (t-dist, z-dist) | `scipy`, `numpy`, `pandas` |
| **[Assignment 03](./Assignment%2003)** | Basics of Python | Python Programming logic (Primes, Palindromes, Word counts) | Python built-ins, `random` |
| **[Assignment 04](./Assignment%2004)** | Hypothesis Testing | Z-test, T-test, Chi-Square test for independence | `scipy.stats`, `pandas`, `numpy` |
| **[Assignment 05](./Assignment%2005)** | Exploratory Data Analysis (EDA 1) | Outlier Detection, Statistical Summaries, Data Imputation | `pandas`, `seaborn`, `matplotlib` |
| **[Assignment 06](./Assignment%2006)** | Multiple Linear Regression (MLR) | Linear Regression, Lasso & Ridge Regularization | `scikit-learn`, `seaborn`, `pandas` |
| **[Assignment 07](./Assignment%2007)** | Logistic Regression | Binary Classification, Streamlit Web App Deployment | `scikit-learn`, `streamlit`, `joblib` |
| **[Assignment 08](./Assignment%2008)** | Clustering Analysis | K-Means, Hierarchical Clustering, DBSCAN | `scikit-learn`, `matplotlib`, `seaborn` |
| **[Assignment 09](./Assignment%2009)** | Principal Component Analysis (PCA) | Dimensionality Reduction, Clustering Comparison | `scikit-learn` (PCA), `matplotlib` |
| **[Assignment 010](./Assignment%2010)** | Association Rules | Market Basket Analysis, Apriori Algorithm | `mlxtend`, `pandas` |
| **[Assignment 011](./Assignment%2011)** | Recommendation System | Cosine Similarity, Feature Extraction | `scikit-learn`, `pandas`, `plotly` |
| **[Assignment 012](./Assignment%2012)** | Advanced EDA & Preprocessing (EDA 2) | Scaling, Label Encoding, Isolation Forest, PPS Score | `scikit-learn`, `predictivepower` |
| **[Assignment 013](./Assignment%2013)** | Decision Tree | Classification, Tree Visualization, Hyperparameter Tuning | `scikit-learn`, `matplotlib` |
| **[Assignment 014](./Assignment%2014)** | Random Forest | Ensemble Learning, Bagging vs. Boosting Comparison | `scikit-learn`, `pandas`, `matplotlib` |
| **[Assignment 015](./Assignment%2015)** | XGBoost & LightGBM | Gradient Boosting Machines, GridSearch Cross-Validation | `xgboost`, `lightgbm`, `scikit-learn` |
| **[Assignment 016](./Assignment%2016)** | K-Nearest Neighbours (KNN) | Distance Metrics, Decision Boundary Visualization | `scikit-learn`, `matplotlib`, `seaborn` |
| **[Assignment 017](./Assignment%2017)** | Support Vector Machines (SVM) | Multi-kernel SVM (Linear, Polynomial, RBF) | `scikit-learn`, `matplotlib`, `seaborn` |
| **[Assignment 018](./Assignment%2018)** | Artificial Neural Networks (ANN) | Multi-Layer Perceptrons, Hyperparameter Grid Search | `tensorflow`/`keras`/`scikit-learn` |
| **[Assignment 019](./Assignment%2019)** | Naive Bayes & Text Mining | NLP, Text Preprocessing, TF-IDF, Sentiment Analysis | `nltk`, `scikit-learn`, `pandas` |
| **[Assignment 020](./Assignment%2020)** | Time Series Forecasting | ARIMA, Exponential Smoothing (Holt-Winters) | `statsmodels`, `pandas`, `matplotlib` |

---

## 📘 Detailed Assignment Breakdowns

### 01. Basic Statistics - Level 1
* **Objective:** Perform descriptive analytics, visualize data distributions, and preprocess the dataset to prepare it for subsequent machine learning models.
* **Dataset:** `sales_data_with_discounts.csv` (contains transaction details, discounts, and sale values).
* **Key Tasks:**
  * Calculated fundamental descriptive statistics (Mean, Median, Mode, Standard Deviation) for all numerical attributes.
  * Generated histograms and boxplots to explore skewness, spread, and outlier presence.
  * Performed Z-score normalization (standardization) to scale numerical variables.
  * Implemented dummy variables (One-Hot Encoding) for categorical variables.

### 02. Basic stats - 2 (Confidence Intervals)
* **Objective:** Understand confidence interval estimation under different sample sizes and information constraints in quality control scenarios.
* **Scenario:** Estimating personal computer print-head durability based on a destructive testing sample of 15 print-heads.
* **Key Tasks:**
  * Built a 99% confidence interval using the sample standard deviation (utilizing the $t$-distribution).
  * Built a 99% confidence interval assuming a known population standard deviation (utilizing the $z$-distribution).
  * Documented the mathematical rationale behind using the $t$-distribution vs. $z$-distribution.

### 03. Basics of Python
* **Objective:** Demonstrate proficiency in basic Python programming, loop control, list manipulation, dictionary management, and string operations.
* **Key Tasks:**
  * **Prime Numbers:** Implemented a checking function to identify prime values.
  * **Product of Random Numbers:** Developed a terminal-based interactive math game.
  * **Squares of Even/Odd Numbers:** Created range-based loop filtering (100–200 range).
  * **Word Counter:** Programmed a tokenizing dictionary builder to count word frequencies in raw text.
  * **Palindrome Validator:** Created a robust, case/punctuation-insensitive palindrome checker.

### 04. Hypothesis Testing
* **Objective:** Apply classical statistical tests to validate claims and evaluate associations.
* **Key Tasks:**
  * **One-Sample Z/T-Test:** Conducted hypothesis testing on weekly operating costs for restaurant franchises ($W = 1000 + 5X$, sample mean of Rs. 3,050 for 25 restaurants, $\sigma = 25 	imes 5$) to test if the observed costs are higher than the model predicts.
  * **Chi-Square Test of Independence:** Analyzed customer satisfaction levels across two smart-home device categories (Smart Thermostats vs. Smart Lights) using contingency tables.

### 05. Exploratory Data Analysis (EDA 1)
* **Objective:** Implement a full EDA pipeline to discover hidden patterns, treat anomalies, and clean datasets.
* **Dataset:** `Cardiotocographic.csv` (clinical measurements representing fetal heart rates).
* **Key Tasks:**
  * Handled missing data and corrected conflicting variable types.
  * Detected and resolved outliers using Interquartile Range (IQR) and Z-score criteria.
  * Analyzed fetal heart rate parameters (Baseline FHR `LB`, accelerations `AC`, contractions `UC`, deceleration categories `DL`, `DS`, `DP`) to summarize fetal well-being indicators.

### 06. Multiple Linear Regression (MLR)
* **Objective:** Predict numerical values using multiple features and regularize models to prevent overfitting.
* **Dataset:** `ToyotaCorolla - MLR.csv` (containing vehicle specifications).
* **Key Tasks:**
  * Checked core assumptions of linear regression (collinearity, homoscedasticity, normality).
  * Trained and compared three distinct regression architectures.
  * Implemented Lasso and Ridge regularization models to manage multicollinearity.

### 07. Logistic Regression & Deployment
* **Objective:** Build a binary classification pipeline and deploy it as an interactive web tool.
* **Dataset:** Titanic Survival dataset.
* **Key Tasks:**
  * Cleaned and imputed missing columns (`Age`, `Embarked`).
  * Trained a Logistic Regression classifier to predict survival probability.
  * Evaluated predictions via ROC-AUC, precision, recall, and confusion matrix.
  * **Deployment:** Created `assign7(streamlit).py` to run a live web UI in Streamlit, accepting user input to run predictions using a saved `joblib` model.

### 08. Clustering Analysis
* **Objective:** Discover natural passenger groups based on loyalty and mileage behaviors.
* **Dataset:** `EastWestAirlines.xlsx` (frequent flyer program data).
* **Key Tasks:**
  * Applied K-Means Clustering (optimized using the Elbow Method).
  * Implemented Hierarchical Clustering (experimented with Ward, Average, and Complete link types).
  * Deployed DBSCAN to detect density-based groupings and identify noisy outliers.
  * Compared clustering partitions using Silhouette scores.

### 09. Principal Component Analysis (PCA)
* **Objective:** Reduce feature dimensions while retaining maximum variance, and evaluate clustering efficiency.
* **Dataset:** `wine.csv`.
* **Key Tasks:**
  * Standardized variables and computed principal components.
  * Evaluated scree plots and cumulative variance to select the optimal number of components.
  * Transformed the dataset and ran K-Means on the compressed PCA space.
  * Analyzed the performance and trade-offs of clustering raw data vs. PCA-transformed data.

### 10. Association Rules
* **Objective:** Identify buying patterns and associations between products using Market Basket Analysis.
* **Dataset:** `Online retail.xlsx` transaction registry.
* **Key Tasks:**
  * Preprocessed transactional files to transform them into transaction-encoded boolean matrices.
  * Applied the Apriori algorithm to discover frequent itemsets.
  * Derived association rules using thresholds for Support, Confidence, and Lift.

### 11. Recommendation System
* **Objective:** Build a content-based recommendation filter using similarity vectors.
* **Dataset:** `anime.csv` (contains titles, genres, user ratings, and community sizes).
* **Key Tasks:**
  * Vectorized categorical metadata (genres) and standardized ratings.
  * Calculated pairwise Cosine Similarity matrices.
  * Engineered a query function recommending top-$N$ similar anime based on similarity scores.

### 12. Advanced Preprocessing & Feature Engineering (EDA 2)
* **Objective:** Execute advanced data manipulation, feature creation, scaling comparisons, and predictive feature scoring.
* **Dataset:** `adult_with_headers.csv` (census income records).
* **Key Tasks:**
  * Compared Min-Max and Standard scaling outcomes.
  * Applied Label Encoding and One-Hot Encoding depending on class cardinality.
  * Handled skewness using Logarithmic transforms.
  * Removed outliers using Isolation Forest algorithms.
  * Evaluated feature correlations and compared them to Predictive Power Score (PPS) analyses.

### 13. Decision Tree
* **Objective:** Train a human-interpretable classification tree for predicting medical conditions.
* **Dataset:** `heart_disease.xlsx`.
* **Key Tasks:**
  * Preprocessed patient records and handled clinical categorical categories.
  * Built a Decision Tree Classifier and tuned metrics (criterion: Gini vs. Entropy, max depth limits).
  * Visualized the classification tree architecture to extract diagnostic rules.

### 14. Random Forest
* **Objective:** Apply ensemble forest classifiers and evaluate the difference between bagging and boosting styles.
* **Dataset:** `glass.xlsx` (composition data for classifying glass types).
* **Key Tasks:**
  * Cleaned and scaled the composition features, resolving class imbalances.
  * Built a Random Forest Classifier to achieve robust classification.
  * Conducted a comparative experiment comparing Bagging vs. Boosting methods.

### 15. XGBoost & LightGBM
* **Objective:** Train state-of-the-art Gradient Boosted Decision Trees (GBDT) and compare their metrics.
* **Dataset:** Titanic dataset.
* **Key Tasks:**
  * Implemented pipelines for training XGBoost and LightGBM models.
  * Used GridSearch cross-validation to search for optimal estimators, learning rates, and depth.
  * Analyzed speed and accuracy, contrasting the strengths of XGBoost against LightGBM.

### 16. K-Nearest Neighbours (KNN)
* **Objective:** Build a distance-based classifier to categorize animal types.
* **Dataset:** `Zoo.csv` (animal features).
* **Key Tasks:**
  * Normalized dataset features using Min-Max scaling.
  * Implemented a KNN model, running empirical loops to choose the best $K$-value.
  * Visualized decision boundaries and tested Manhattan vs. Euclidean distance metrics.

### 17. Support Vector Machines (SVM)
* **Objective:** Implement maximum-margin classifiers and explore multi-dimensional kernel projections.
* **Dataset:** `mushroom.csv` (classifying mushrooms as edible or poisonous).
* **Key Tasks:**
  * Vectorized mushroom characteristics.
  * Trained SVM models across multiple kernels (Linear, Polynomial, and RBF).
  * Optimized parameters ($C$, $\gamma$) via GridSearch.

### 18. Artificial Neural Networks (ANN)
* **Objective:** Build, train, and optimize deep neural networks for multi-class classification.
* **Dataset:** `Alphabets_data.csv` (feature representations of characters).
* **Key Tasks:**
  * Preprocessed labels and scaled character vector features.
  * Built a Multi-Layer Perceptron (MLP) Artificial Neural Network (ANN) using dense hidden layers.
  * Experimented with Grid Search to optimize activations (ReLU, Sigmoid, Tanh), neurons per layer, and learning rates.

### 19. Naive Bayes & Text Mining
* **Objective:** Implement text processing and classify blog categories using Bayesian statistics.
* **Dataset:** `blogs.csv` (unstructured blog texts labeled with categories).
* **Key Tasks:**
  * Preprocessed text: converted to lowercase, stripped punctuation, tokenized words, and removed NLTK English stopwords.
  * Built TF-IDF feature vectors to represent the texts.
  * Trained a Multinomial Naive Bayes classifier.
  * Conducted sentiment analysis to score blog posts as Positive, Neutral, or Negative.

### 20. Time Series Forecasting
* **Objective:** Conduct trend, stationarity, and seasonal analysis, and forecast values using parametric models.
* **Dataset:** `exchange_rate.csv` (historical USD to AUD currency exchange rates).
* **Key Tasks:**
  * Visualized exchange rates over time, decomposing trends.
  * Assessed stationarity and estimated optimal $(p, d, q)$ parameters using ACF and PACF plots.
  * Trained and verified an ARIMA forecasting model.
  * Built Exponential Smoothing models (Holt-Winters) and compared performance using MAE, RMSE, and MAPE metrics.

---

## 🛠️ Installation & Setup

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/nikhilgurav46/Data-Science-Assignments.git
   cd Data-Science-Assignments
   ```

2. **Set up Virtual Environment:**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install Dependencies:**
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn mlxtend statsmodels xgboost lightgbm nltk streamlit openpyxl
   ```

4. **Run the Streamlit App (Assignment 07):**
   ```bash
   cd "Assignment 07"
   streamlit run "assign7(streamlit).py"
   ```

---
*Created by [Nikhil Gurav](https://github.com/nikhilgurav46)*
