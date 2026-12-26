# Pharmaceutical Sales Data Analysis

## Project Overview

This project focuses on analyzing historical pharmaceutical sales data using Python. The objective is to identify sales patterns across different drug categories, understand monthly and yearly sales trends, and explore seasonal variations in pharmaceutical demand.

The analysis is performed using Python libraries such as Pandas, NumPy, and Matplotlib.

## Dataset

- **Dataset Name:** Pharmaceutical Sales Data
- **Source:** [Kaggle – Pharma Sales Data](https://www.kaggle.com/milanzdravkovic/pharma-sales-data)
- **File Name:** `salesdaily.csv`
- **Data Type:** Daily pharmaceutical sales quantities
- **Categories:** Eight ATC drug categories (M01AB, M01AE, N02BA, N02BE, N05B, N05C, R03, R06).

## Tools & Technologies

- **Python** – Data analysis and manipulation
- **Pandas** – Data cleaning, aggregation, and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Jupyter Notebook** – Interactive analysis environment

## Project Objectives

The project addresses the following analytical questions:

1. What are the total sales quantities for each drug category (ATC code)?
2. Which drug categories have the highest total sales?
3. Which three drug categories have the highest sales in January 2015, July 2016, and September 2017?
4. Which drug category recorded the highest total sales in 2017?
5. Which drug category has the highest average daily sales?
6. Do respiratory drugs (R03) show seasonal sales patterns during specific months?

## Project Workflow

**1. Data Collection**
- Downloaded the pharmaceutical sales dataset from Kaggle.
- Stored the CSV file in the project's `data` folder.

**2. Data Loading and Exploration**
- Imported the dataset using Pandas.
- Examined the first few records, dataset dimensions, column names, and data types.
- Checked for missing values and duplicate records.

**3. Data Preprocessing**
- Converted the date column into datetime format.
- Sorted records by date.
- Identified ATC drug category columns for analysis.

**4. Exploratory Data Analysis (EDA)**
- Calculated total sales by drug category.
- Compared sales across selected months.
- Analyzed yearly sales performance.
- Calculated average daily sales.
- Investigated monthly sales trends for respiratory drugs.

**5. Data Visualization**
- Created bar charts to compare drug category sales.
- Used line charts to understand monthly and yearly sales trends.
- Visualized sales distribution and seasonal patterns using Matplotlib.

## Key Analysis Areas

| Analysis | Purpose |
|---|---|
| Category-wise Sales | Identify highest-selling drug categories |
| Monthly Sales | Compare sales during selected months |
| Yearly Sales | Understand annual sales performance |
| Average Daily Sales | Compare average sales across categories |
| Respiratory Drug Analysis | Identify potential seasonal demand patterns |

## Project Structure

```text
Analysing-pharmaceutical-sales-data/
│
├── data/
│   └── salesdaily.csv
│
├── Pharmaceutical_Sales_Analysis.ipynb
│
└── README.md
```

## How to Run the Project

**Step 1:** Clone the repository.

```bash
git clone <your-github-repository-link>
```

**Step 2:** Navigate to the project folder.

```bash
cd Analysing-pharmaceutical-sales-data
```

**Step 3:** Install the required libraries.

```bash
pip install pandas numpy matplotlib jupyter
```

**Step 4:** Download `salesdaily.csv` from Kaggle and place it inside the `data` folder.

**Step 5:** Launch Jupyter Notebook.

```bash
jupyter notebook
```

**Step 6:** Open `Pharmaceutical_Sales_Analysis.ipynb` and run the cells sequentially.

## Learning Outcomes

Through this project, I gained practical experience in:

- Working with real-world pharmaceutical sales data.
- Data loading, preprocessing, and exploratory data analysis.
- Using Pandas for grouping, filtering, sorting, and aggregation.
- Applying statistical operations such as sum and mean.
- Creating meaningful visualizations using Matplotlib.
- Identifying sales trends and potential seasonal patterns.

## Conclusion

This project demonstrates how historical pharmaceutical sales data can be analyzed to understand category-wise performance, monthly and yearly sales trends, and potential seasonal demand variations. The analysis provides a foundation for data-driven decision-making in pharmaceutical sales and inventory planning.
https://roadmap.sh/projects/pharmaceutical-sales-data

---

**Project Domain:** Data Analytics | Pharmaceutical Sales Analytics

**Developed using:** Python, Pandas, NumPy, Matplotlib, and Jupyter Notebook
