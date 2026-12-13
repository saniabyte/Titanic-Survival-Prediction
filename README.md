# Titanic Survival Prediction

## Project Overview
This project explores the Titanic passenger dataset and uses machine learning classification algorithms to predict whether a passenger survived.

## Dataset
The dataset file used by the notebook is `Titanic-Dataset.csv`. Place the CSV file inside the `dataset` folder.

The notebook expects this relative path:

`dataset/Titanic-Dataset.csv`

## Work Performed

### 1. Exploratory Data Analysis (EDA)
- Inspected the dataset structure and dimensions.
- Reviewed descriptive statistics and missing values.
- Visualized survival distribution, survival by gender, and survival by passenger class.
- Explored age distribution, age versus survival, and numerical-feature correlations.

### 2. Data Preprocessing
- Created a cleaned copy of the dataset.
- Removed `PassengerId`, `Name`, `Ticket`, and `Cabin` columns.
- Filled missing `Age` values with the median.
- Filled missing `Embarked` values with the mode.
- Converted `Sex` into numeric values.
- Split the data into training and testing sets (80% training and 20% testing).
- Applied feature scaling for KNN and Logistic Regression.

### 3. Machine Learning Models
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes
- Decision Tree Classifier
- Logistic Regression

### 4. Model Evaluation
The notebook evaluates the models using accuracy, precision, recall, F1-score, and confusion matrices.

| Model | Accuracy |
|---|---:|
| Decision Tree | 82.12% |
| KNN | 81.56% |
| Logistic Regression | 80.45% |
| Naive Bayes | 78.21% |

In the saved notebook results, Decision Tree achieved the highest accuracy among the four models.

## Tools and Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## How to Run
1. Download or clone this repository.
2. Make sure `Titanic-Dataset.csv` is inside the `dataset` folder.
3. Install the required libraries using:

   ```bash
   pip install -r requirements.txt
   ```

4. Open `Titanic_Classification.ipynb` in Jupyter Notebook or JupyterLab.
5. Run the notebook cells.

## Author
Sania
