🩺 Breast Cancer Prediction

A Machine Learning project to classify breast tumors as Malignant (M) or Benign (B) using the Breast Cancer Wisconsin Diagnostic Dataset.

📌 Project Overview

Breast cancer is one of the most common cancers worldwide, and early prediction plays a crucial role in diagnosis and treatment.
This project builds two machine learning models—Decision Tree Classifier and Logistic Regression—to predict whether a tumor is malignant or benign based on various cell nucleus features extracted from digitized images of Fine Needle Aspirate (FNA).

The project includes:
✔ Data preprocessing
✔ Exploratory Data Analysis (EDA)
✔ Feature correlations
✔ Model training & testing
✔ Evaluation & comparison of ML models

📂 Project Structure
├── Breast Cancer Prediction.ipynb   # Jupyter Notebook with full code
├── Breast Cancer Prediction.pdf     # Exported report
├── data.csv                          # Dataset used for training
├── Description.md                    # Dataset overview & description
└── README.md                         # Project documentation

📊 Dataset Description

The dataset contains 569 samples and 33 features, including:

Target Variable

Diagnosis

M → Malignant

B → Benign

Key Features (Examples)

Radius_mean

Texture_mean

Perimeter_mean

Area_mean

Smoothness_mean

Compactness_mean

Concavity_mean

Concave points_mean

Symmetry_mean

Fractal_dimension_mean

Each feature is computed from an FNA image of the breast mass.

Full feature overview is included in Description.md.

⚙️ Technologies Used

Python

Pandas, NumPy — Data handling

Matplotlib, Seaborn — Visualizations

Scikit-Learn — ML model building

Jupyter Notebook

🧹 Data Preprocessing

Steps performed:
✔ Removed unnecessary columns (id, Unnamed: 32)
✔ Checked for missing values
✔ Converted diagnosis labels if required
✔ Split dataset into train and test sets

📈 Exploratory Data Analysis (EDA)

The notebook includes:

Distribution of diagnosis labels

Correlation matrix

Heatmap of all feature correlations

Pairwise relationships

Visual insights of highly impactful features

🤖 Machine Learning Models Used
1️⃣ Decision Tree Classifier

Fast and interpretable

Achieved ~93.5% accuracy

2️⃣ Logistic Regression

Best performing model

Achieved 97% accuracy

Higher recall → Better at detecting malignant cases

📉 Model Evaluation

Evaluation metrics include:

Accuracy

Predicted vs Actual comparisons

Recall (important for medical diagnosis)

Model score comparison

Final Conclusion:

Logistic Regression performs better than Decision Tree with 97% accuracy, making it the preferred model for breast cancer classification in this project.

🚀 How to Run the Project
1. Clone the Repository
git clone https://github.com/your-username/breast-cancer-prediction.git
cd breast-cancer-prediction

2. Install Dependencies
pip install -r requirements.txt

3. Run the Notebook
jupyter notebook Breast Cancer Prediction.ipynb

📝 Conclusion

This project demonstrates how machine learning can be applied to medical datasets to help in early cancer detection. Logistic Regression proved to be the most effective model with strong accuracy and recall.

🙌 Acknowledgements

Dataset: Breast Cancer Wisconsin (Diagnostic) Dataset

Tools: Scikit-learn, Pandas, NumPy

Guided by Machine Learning practices for classification tasks
