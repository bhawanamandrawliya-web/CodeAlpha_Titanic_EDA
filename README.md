# CodeAlpha Titanic EDA

## Project Overview
This project performs Exploratory Data Analysis (EDA) on the Titanic dataset using Python. The main objective is to understand passenger information, identify survival patterns, and visualize important relationships through different charts. The project uses data cleaning, statistical analysis, and data visualization techniques to generate meaningful insights.

## Dataset
The Titanic dataset contains passenger information such as age, gender, passenger class, fare, embarkation port, and survival status. It is widely used for data analysis and machine learning practice.

- Rows: 891
- Columns: 12
- File: `Dataset/titanic.csv`

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure
```text
CodeAlpha_Titanic_EDA/
│
├── Dataset/
│   └── titanic.csv
├── Images/
│   ├── 01_Survival_Count.png
│   ├── 02_Survival_by_Gender.png
│   ├── 03_Survival_by_Pclass.png
│   ├── 04_Age_Distribution.png
│   ├── 05_Fare_Distribution.png
│   ├── 06_Age_Box_Plot.png
│   ├── 07_Fare_Box_Plot.png
│   ├── 08_Correlation_Heatmap.png
│   └── 09_Passengers_by_Embarked.png
├── Notebooks/
│   └── Titanic_EDA.ipynb
├── Reports/
├── README.md
└── requirements.txt
```

## Exploratory Data Analysis
The following analyses and visualizations were performed:

- Data loading and inspection
- Missing value analysis
- Duplicate value check
- Data type analysis
- Survival count visualization
- Survival by gender
- Survival by passenger class
- Age distribution
- Fare distribution
- Age box plot
- Fare box plot
- Correlation heatmap
- Passengers by embarkation port

## Key Insights
- Female passengers had a higher survival rate than male passengers.
- First-class passengers were more likely to survive than passengers in lower classes.
- Most passengers were between 20 and 40 years old.
- Fare distribution was highly skewed with a few high-value outliers.
- Cabin had the highest number of missing values.
- Most passengers embarked from Southampton.
- Age and Fare showed moderate variability across passengers.

## Conclusion
This Exploratory Data Analysis (EDA) project helped identify important patterns and trends in the Titanic dataset. Data cleaning and visualization revealed that gender, passenger class, and fare had a strong relationship with survival. The project demonstrates how Python libraries can be used to explore datasets and generate meaningful insights through visual analysis.

## How to Run
1. Clone or download this repository.
2. Open the project folder.
3. Install the required libraries:
   ```bash
   pip install -r requirements.txt
   ```
4. Open the notebook in Jupyter Notebook.
5. Run all cells from top to bottom.

## Author
**Bhawana Mandrawaliya**

B.Tech (Artificial Intelligence & Machine Learning)  
Govt. Women Engineering College, Ajmer , Rajsthan  
Data Analytics Intern – CodeAlpha