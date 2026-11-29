LOAN PREDICTION APP 💰

An Interactive Streamlit Dashboard for Loan Data Analysis and Machine Learning-Based Loan Approval Prediction.

📑 Table of Contents

1. "Project Overview" (#-project-overview)
2. "Key Features" (#-key-features)
3. "Technologies and Libraries" (#-technologies-and-libraries)
4. "How It Works" (#-how-it-works)
5. "Machine Learning Model" (#-machine-learning-model)
6. "Project Structure" (#-project-structure)
7. "Installation and Setup" (#-installation-and-setup)
8. "How to Use" (#-how-to-use)
9. "Project Objectives" (#-project-objectives)
10. "Future Enhancements" (#-future-enhancements)
11. "Limitations" (#-limitations)
12. "Conclusion" (#-conclusion)
13. "Author" (#-author)
14. "Project Purpose" (#-project-purpose)

📌 Project Overview

The Loan Prediction App is an interactive data science and machine learning project developed using Python and Streamlit. It helps researchers and data analysts explore loan application datasets through interactive charts, statistical summaries, and visual analysis. The application also uses a Support Vector Machine (SVM) model to predict whether a loan application is likely to be approved or rejected.

The dashboard covers the complete data science workflow in one place, including dataset loading, exploratory data analysis, data cleaning, visualization, feature encoding, data balancing, model training, performance evaluation, and loan approval predictions.

It also provides an interactive interface for exploring applicant information, understanding patterns in loan data, viewing prediction results, and downloading the generated predictions as a CSV file.

✨ Key Features

1. Dataset Loading

The application loads the loan dataset and displays the first 50 records directly in the dashboard. This allows users to examine the available applicant information and understand the dataset before performing further analysis.

2. Interactive Data Visualization

Users can select different chart types and applicant-related columns from the sidebar to explore relationships between applicant income and other loan-related attributes.

Available chart types include:

Chart Type| Available Columns
Line Chart| Loan_ID, Gender, Married, Loan_Status
Bar Chart| Loan_ID, Gender, Married, Loan_Status
Bubble Chart| Loan_ID, Gender, Married, Loan_Status

These interactive charts make it easier to identify patterns and compare different applicant characteristics.

3. Exploratory Data Analysis (EDA)

The application provides several exploratory data analysis options through the sidebar to help users understand the dataset.

Available analysis options include:

- Shape: Displays the total number of rows and columns in the dataset.
- Information: Shows column names, data types, and non-null value counts.
- Statistical Summary: Displays descriptive statistics for numerical columns.
- Exploratory Data Values: Visualizes the distribution of approved and rejected loan applications using a pie chart.
- Bar Chart: Compares loan status with applicant gender and marital status.
- Observation: Examines the distributions of Applicant Income and Loan Amount.
- Outliers: Uses box plots to identify potential outliers in Applicant Income and Loan Amount.
- Mean Amount: Compares average loan amounts based on gender and marital status.

4. Automatic Data Cleaning

The application handles missing values automatically using median imputation for numerical columns and the most frequent value for categorical columns. Text-based features are also converted into numerical representations to make them suitable for machine learning.

5. Correlation Heatmap

A correlation heatmap visualizes relationships between numerical features in the dataset. It helps users understand how different variables are associated with one another.

6. Machine Learning-Based Prediction

The application uses a Support Vector Classifier (SVC) with an RBF kernel to predict loan approval status. The model is trained using processed, balanced, and standardized data to improve its ability to classify loan applications.

7. Model Evaluation

The application evaluates model performance using multiple classification metrics and visualizations, including:

- Training ROC AUC score.
- Validation ROC AUC score.
- Confusion matrix.
- Classification report.
- Precision, recall, and F1-score.

These evaluation methods provide insights into the model's classification performance.

8. Loan Approval Predictions

The application presents prediction results through summary statistics and a detailed results table.

Key information includes:

- Total number of applicants.
- Number of predicted approved applications.
- Number of predicted rejected applications.
- Total loan amount associated with predicted approvals.
- Detailed loan prediction results.
- Option to download predictions as a CSV file.

🛠️ Technologies and Libraries

Technology| Purpose
Python| Main programming language used for application development
Streamlit| Interactive web application and dashboard
Pandas| Loading, cleaning, processing, and analysing loan data
NumPy| Numerical computations and data operations
Matplotlib| Creating pie charts, histograms, and box plots
Seaborn| Creating count plots, heatmaps, and confusion matrices
Plotly| Interactive line, bar, and bubble charts
scikit-learn| SVM model, feature scaling, label encoding, data splitting, and evaluation metrics
imbalanced-learn| Handling imbalanced data using Random Over Sampling
Pillow| Loading and displaying the dashboard header image

⚙️ How It Works

The application follows a complete machine learning workflow, starting with raw loan data and ending with loan approval predictions.

Machine Learning Workflow

flowchart LR
    A[Load Dataset] --> B[Clean Data]
    B --> C[Encode Labels]
    C --> D[Train / Validation Split]
    D --> E[Balance Data]
    E --> F[Scale Features]
    F --> G[Train SVM]
    G --> H[Evaluate Model]
    H --> I[Predict and Download]

Step-by-Step Process

1. Dataset Loading: The loan dataset is loaded from a CSV file using Pandas.
2. Data Cleaning: Missing numerical values are replaced with the median, while missing categorical values are replaced with the most frequent value.
3. Label Encoding: Categorical columns, such as Gender and Married, are converted into numerical representations.
4. Train / Validation Split: The dataset is divided into 80% training data and 20% validation data using "random_state=10".
5. Data Balancing: Random Over Sampling is applied to the training data to address class imbalance by increasing the representation of the minority class.
6. Feature Scaling: StandardScaler is used to standardize the numerical features before model training.
7. Model Training: A Support Vector Classifier with an RBF kernel is trained using the processed training data.
8. Model Evaluation: The trained model is evaluated using ROC AUC, a confusion matrix, and a classification report.
9. Loan Prediction: The model predicts loan approval status for validation applicants and provides downloadable prediction results in CSV format.

🧠 Machine Learning Model

The application uses a Support Vector Machine (SVM) classifier to predict loan approval status based on applicant information.

Setting| Value
Algorithm| Support Vector Classifier (SVC)
Kernel| RBF (Radial Basis Function)
Target Column| Loan_Status
Dropped Features| Loan_ID, Loan_Status
Training / Validation Split| 80% / 20%
Random State| 10
Balancing Method| Random Over Sampling
Feature Scaling| StandardScaler
Evaluation Metrics| ROC AUC, Confusion Matrix, Precision, Recall, F1-score

The SVM model identifies patterns in the processed applicant data and uses them to classify loan applications into approved or rejected categories.

📁 Project Structure

Loan-Prediction-App/
│
├── app.py                    # Main Streamlit application
│
├── loan_data (1).csv         # Loan applicant dataset
│
├── selected-1-1.webp         # Dashboard header image
│
├── requirements.txt          # Project dependencies
│
└── README.md                 # Project documentation

File and Folder Description

File| Description
"app.py"| Main Streamlit application containing the dashboard, data analysis, model training, and prediction functionality
"loan_data (1).csv"| Dataset containing loan applicant information
"selected-1-1.webp"| Header image displayed at the top of the application
"requirements.txt"| Contains the required Python libraries and dependencies
"README.md"| Provides project documentation and installation instructions

🚀 Installation and Setup

Prerequisites

Make sure the following software is installed on your system:

- Python 3.8 or higher
- Git

Step 1: Clone the Repository

git clone https://github.com/GagandeepSingh-GS/Loan-Prediction-App.git

Step 2: Navigate to the Project Directory

cd Loan-Prediction-App

Step 3: Install Required Libraries

pip install streamlit pandas numpy matplotlib seaborn plotly scikit-learn imbalanced-learn pillow

Alternatively, if the repository contains a "requirements.txt" file with all the required dependencies, install them using:

pip install -r requirements.txt

Step 4: Check Project Files

Make sure the following files are available in the same directory as "app.py":

- "loan_data (1).csv"
- "selected-1-1.webp"

Step 5: Run the Application

streamlit run app.py

The application will start locally and open in your default browser.

If it does not open automatically, visit:

http://localhost:8501

Optional: Create a Virtual Environment

To keep project dependencies separate, create a virtual environment:

python -m venv venv

Activate the environment:

Windows:

venv\Scripts\activate

macOS / Linux:

source venv/bin/activate

After activation, install the required libraries and run the application.

🧭 How to Use

1. Explore the Dataset: Open the application and examine the first 50 records displayed in the dashboard.
2. Select a Chart: Use the sidebar to choose a Line, Bar, or Bubble chart.
3. Select a Column: Choose an available applicant attribute, such as Loan_ID, Gender, Married, or Loan_Status, to visualize against Applicant Income.
4. Perform Data Analysis: Select an analysis option, such as Shape, Information, Statistical Summary, Exploratory Data Values, Bar Chart, Observation, Outliers, or Mean Amount.
5. View the Correlation Heatmap: Explore relationships between the numerical features.
6. Evaluate the Model: Review the training and validation ROC AUC scores, confusion matrix, and classification report.
7. Explore Predictions: Check the predicted approved and rejected applications and the total loan amount associated with predicted approvals.
8. Download Results: Click the Download Predictions as CSV button to save the prediction results.

🎯 Project Objectives

- Develop an interactive loan data analysis dashboard using Python and Streamlit.
- Explore and visualize a loan applicant dataset through interactive charts and statistical analysis.
- Perform data cleaning and handle missing values.
- Convert categorical features into numerical representations.
- Handle imbalanced data using Random Over Sampling.
- Train a Support Vector Machine model to predict loan approval status.
- Evaluate machine learning performance using appropriate classification metrics.
- Present prediction results through an interactive dashboard.
- Provide an option to download prediction results as a CSV file.
- Gain practical experience in data science, machine learning, and interactive application development.

🔮 Future Enhancements

- Introduce an interactive prediction form where users can enter applicant details and receive instant loan approval predictions.
- Compare additional machine learning algorithms, such as Logistic Regression, Random Forest, and XGBoost.
- Implement hyperparameter tuning to improve model performance.
- Allow users to upload their own loan datasets in CSV format.
- Integrate model explainability techniques such as SHAP to understand prediction results.
- Generate downloadable PDF reports containing data analysis and prediction summaries.
- Improve the dashboard with additional interactive visualizations and advanced filtering options.
- Deploy the application online using Streamlit Community Cloud.

⚠️ Limitations

- Prediction results depend on the quality, completeness, and size of the available dataset.
- The model is trained on a specific dataset and may not generalize to other banks, regions, or lending conditions.
- Random Over Sampling duplicates minority-class observations, which may increase the risk of overfitting.
- The model is designed for educational and demonstration purposes and should not be used for actual banking or financial decisions.
- Interactive charts currently support only a limited selection of applicant features.
- Model predictions are based on the available dataset and do not account for all real-world financial factors.

📝 Conclusion

The Loan Prediction App demonstrates how Python, Streamlit, Pandas, Plotly, and scikit-learn can be combined to develop an interactive data science and machine learning dashboard.

The application transforms raw loan applicant data into meaningful insights through exploratory data analysis, data cleaning, visualization, data balancing, model training, and performance evaluation. It also provides loan approval predictions through an interactive interface and allows users to download the generated results.

Developing this project provided practical experience in data analysis, data preprocessing, handling imbalanced datasets, machine learning algorithms, model evaluation, and interactive web application development.

👨‍💻 Author

Gagandeep Singh

B.Tech Computer Science Engineering
Data Science and Machine Learning

🎓 Project Purpose

The Loan Prediction App was developed for educational purposes as a practical implementation of data analysis, data preprocessing, machine learning, model evaluation, and interactive web application development using Python.

The project demonstrates the practical application of machine learning techniques to a real-world classification problem while providing an interactive environment for exploring data and understanding prediction results.
