# 🧠 Mental Health State Prediction using Machine Learning

[![R](https://img.shields.io/badge/R-4.0%2B-blue.svg)](https://www.r-project.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)]()

> **DA5030 - Machine Learning and Data Mining | Fall 2025**  
> Predicting mental health states from social media usage patterns and lifestyle factors

## 📋 Project Overview

This project develops and compares multiple machine learning models to classify individuals' mental health states (**Healthy**, **Stressed**, **At_Risk**) based on their social media behavior, demographic characteristics, and lifestyle factors.

### Key Objectives
- Assess data quality and handle missing values, outliers, and class imbalance
- Perform exploratory data analysis and feature engineering
- Apply normalization and dimensionality reduction (PCA)
- Build and compare multiple classification models
- Construct a **stacked heterogeneous ensemble** with a meta-learner
- Evaluate model performance using accuracy, confusion matrices, and ROC-AUC

## 🔬 Methodology

This project follows the **CRISP-DM** (Cross-Industry Standard Process for Data Mining) framework:

```
Business Understanding → Data Understanding → Data Preparation → Modeling → Evaluation → Deployment
```

## 🛠️ Models Implemented

| Model | Description |
|-------|-------------|
| **Naive Bayes** | Probabilistic classifier based on Bayes' theorem |
| **Multinomial Logistic Regression** | Multi-class extension of logistic regression |
| **Random Forest** | Ensemble of decision trees with bagging |
| **Gradient Boosting (GBM)** | Sequential ensemble with boosting |
| **Stacked Ensemble** | Meta-learner combining all base models |

## 📊 Key Features Analyzed

- **Demographics**: Age, Gender
- **Social Media Behavior**: Platform usage, Screen time, Daily interactions
- **Lifestyle Factors**: Sleep hours, Physical activity levels
- **Engineered Features**: Activity-to-sleep ratio, Screen time categories, and more

## 🔧 Technical Implementation

### Data Preprocessing
- Missing value imputation (Mean, Median, KNN comparison)
- Data leakage detection and removal
- Feature scaling and normalization
- One-hot encoding for categorical variables
- SMOTE for class imbalance handling

### Dimensionality Reduction
- Principal Component Analysis (PCA)
- Variance explained analysis
- Optimal component selection

### Model Evaluation
- 5-fold Cross-validation
- Confusion matrices
- ROC curves and AUC scores
- Hyperparameter tuning via grid search

## 📁 Repository Structure

```
Machine-learning-Project/
│
├── BhamreV_DA5030_Project_Final.Rmd    # Main R Markdown source code
├── BhamreV_DA5030_Project_Final.html   # Knitted HTML report (if available)
├── README.md                            # Project documentation
└── .gitignore                          # Git ignore file for R
```

## 🚀 Getting Started

### Prerequisites

- R (version 4.0 or higher)
- RStudio (recommended)

### Required R Packages

```r
install.packages(c(
  "ggplot2",
  "tidyr", 
  "corrplot",
  "e1071",
  "randomForest",
  "caret",
  "pROC",
  "nnet",
  "gbm",
  "ipred"
))
```

### Running the Analysis

1. Clone this repository:
   ```bash
   git clone https://github.com/Vaishnavi242000/Machine-learning-Project.git
   ```

2. Open `BhamreV_DA5030_Project_Final.Rmd` in RStudio

3. Click **Knit** to generate the HTML report, or run chunks individually

## 📈 Results Highlights

- Successfully built and compared 5 different classification approaches
- Implemented a stacked ensemble that combines predictions from multiple base models
- Identified key predictive features including screen time, social media usage patterns, and physical activity levels
- Achieved strong classification performance with comprehensive evaluation metrics

## 🔍 Key Insights

1. **Feature Importance**: Screen time and social media usage patterns emerged as top predictors after removing leakage variables
2. **Ensemble Power**: The stacked ensemble leverages the strengths of diverse base models
3. **Practical Application**: Behavioral digital footprints can provide signals for mental health monitoring

## ⚠️ Limitations

- Dataset appears synthetic with clear class boundaries
- Real-world mental health prediction typically achieves lower accuracy
- Cross-sectional design limits causal inference
- Requires validation on clinical data before real-world deployment

## 🔮 Future Work

- Validate on real-world clinical datasets
- Implement deep learning approaches (LSTM, Transformers)
- Add temporal/longitudinal analysis
- Develop model interpretability tools for clinical use
- Include additional predictors (social support, life events)

## 👩‍💻 Author

**Vaishnavi Bhamre**  
Northeastern University  
DA5030 - Machine Learning and Data Mining

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <i>Built with ❤️ using R and the tidyverse ecosystem</i>
</p>
