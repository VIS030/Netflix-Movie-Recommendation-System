# Netflix Movie Recommendation System

## 📌 Project Overview

The **Netflix Movie Recommendation System** is a machine learning project that recommends movies to users based on their preferences and previous rating behavior.

This project uses **Collaborative Filtering** and **Singular Value Decomposition (SVD)** to identify patterns in user ratings and generate personalized movie recommendations.

## 🎯 Objectives

- Analyze Netflix movie rating data.
- Perform data cleaning and preprocessing.
- Explore user rating patterns and movie popularity.
- Build a collaborative filtering recommendation model using SVD.
- Generate personalized movie recommendations.
- Evaluate model performance using RMSE and MAE.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Scikit-Surprise
- Google Colab

## 📂 Project Structure

```text
Netflix-Movie-Recommendation-System/
│
├── Netflix_Movie_Recommendation.ipynb
├── requirements.txt
├── README.md
└── dataset/
    ├── combined_data_1.txt
    └── movies.csv
```

*Note: The dataset files may not be included in the repository due to their large size.*

## 📊 Dataset

The project uses the Netflix Prize dataset containing user ratings for movies.

The dataset includes:
- Movie IDs
- User IDs
- Movie ratings
- Rating dates

A movie metadata file is also used for movie titles and genre information, where compatible movie identifiers are available.

## ⚙️ Methodology

### 1. Data Preprocessing
- Load the Netflix ratings dataset.
- Extract movie IDs, user IDs, and ratings.
- Handle missing values and prepare the dataset.
- Create a structured ratings DataFrame.

### 2. Exploratory Data Analysis (EDA)
- Rating distribution analysis.
- User rating behavior.
- Movie popularity analysis.
- Visualization of rating patterns.

### 3. Recommendation Model

The project uses **Singular Value Decomposition (SVD)**, a matrix factorization algorithm used in collaborative filtering.

It learns hidden patterns in user-movie interactions to predict ratings and recommend movies.

### 4. Model Evaluation

The model is evaluated using:

- **RMSE (Root Mean Squared Error):** Measures the difference between actual and predicted ratings.
- **MAE (Mean Absolute Error):** Measures the average absolute prediction error.

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/VIS030/Netflix-Movie-Recommendation-System.git
```

Navigate to the project directory:

```bash
cd Netflix-Movie-Recommendation-System
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## ▶️ How to Run

1. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.
2. Upload the required dataset files.
3. Update the dataset file paths if necessary.
4. Run all notebook cells.
5. Explore the analysis, model evaluation, and movie recommendations.

## 📈 Results

The project evaluates the recommendation model using RMSE and MAE to understand its rating prediction performance.

*Actual evaluation scores and recommendation examples can be added here after running the complete model.*

## 🚀 Future Improvements

- Integrate content-based filtering.
- Develop a hybrid recommendation system.
- Build an interactive web application.
- Improve recommendation accuracy.
- Add a user-friendly movie search and recommendation interface.

## 👨‍💻 Author

**Vishav Rana**

GitHub: [VIS030](https://github.com/VIS030)

---

⭐ If you find this project useful, consider giving it a star!
