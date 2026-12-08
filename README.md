# 🏨 AtliQ Hotels – Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on AtliQ Hotels' booking and operational data to uncover meaningful business insights.

The analysis uses Python and its data analysis libraries to explore hotel bookings, clean inconsistent data, perform transformations, and identify trends in revenue and occupancy rates.

The primary objective is to understand hotel performance across different cities, room categories, booking platforms, and time periods.

## 🎯 Business Objectives

- Analyze hotel booking patterns and customer behavior.
- Identify average occupancy rates across room categories.
- Compare occupancy performance across different cities.
- Understand weekday versus weekend occupancy trends.
- Analyze monthly and city-wise revenue generation.
- Evaluate booking platform performance.
- Identify data quality issues and handle inconsistencies.

## 🛠️ Tech Stack

- **Programming Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib
- **Development Environment:** Jupyter Notebook
- **Data Format:** CSV

## 📂 Project Structure

```text
Exploratory-Data-Analysis-Hospitality/
│
├── datasets/
│   ├── dim_date.csv
│   ├── dim_hotels.csv
│   ├── dim_rooms.csv
│   ├── fact_aggregated_bookings.csv
│   ├── fact_bookings.csv
│   └── new_data_august.csv
│
├── hotels_analysis.ipynb
├── exercise_solution.ipynb
│
└── README.md
```

## 📊 Dataset Description

The project uses five primary datasets and one additional dataset containing August booking information.

| Dataset | Description |
|---|---|
| dim_date.csv | Date-related information, including month and day type |
| dim_hotels.csv | Hotel properties, cities, and hotel categories |
| dim_rooms.csv | Room categories and room classifications |
| fact_aggregated_bookings.csv | Aggregated booking and room capacity information |
| fact_bookings.csv | Individual booking records, revenue, and ratings |
| new_data_august.csv | Additional August booking data |

## 🔍 Project Workflow

### 1. Data Import and Exploration

- Imported datasets using Pandas.
- Examined dataset dimensions and structures.
- Identified unique room categories and booking platforms.
- Analyzed booking platform distribution.
- Explored hotel categories and city distribution.
- Used descriptive statistics to understand numerical variables.

### 2. Data Cleaning

Performed data quality checks and handled inconsistencies.

- Removed records containing invalid guest counts (zero or negative values).
- Identified revenue outliers using the mean and standard deviation approach.
- Investigated unusually high realized revenue values by considering room categories.
- Examined missing values in booking ratings.
- Handled missing capacity values in aggregated booking data using median imputation.
- Filtered records where successful bookings exceeded room capacity.

### 3. Data Transformation

- Created a new occupancy percentage column.
- Calculated occupancy using successful bookings divided by capacity.
- Converted occupancy values into percentages.
- Merged booking, hotel, room, and date datasets.
- Converted date columns into appropriate datetime formats.
- Appended additional August booking data to the existing dataset.

### 4. Exploratory Data Analysis and Insights

The analysis addresses the following business questions:

**Room Category Analysis**
- What is the average occupancy rate for each room category?
- How do Standard, Premium, Elite, and other room classes perform?

**City-Wise Analysis**
- What is the average occupancy rate across different cities?
- Which cities performed better in June 2022?
- How does revenue generation vary across cities?

**Occupancy Trends**
- Is occupancy better on weekdays or weekends?
- How does occupancy vary across different room categories?

**Revenue Analysis**
- What is the total revenue realized by each city?
- How does monthly revenue change over time?
- What is the revenue contribution of different hotel properties?

**Booking Platform Analysis**
- How does revenue vary across different booking platforms?

**Customer Ratings**
- What is the average customer rating across different cities?

## 📈 Key Analysis Techniques

- Data exploration using Pandas.
- Data filtering and aggregation.
- GroupBy operations.
- Handling missing values and outliers.
- Data merging and concatenation.
- Feature creation and transformation.
- Statistical analysis.
- Bar charts and pie charts using Matplotlib.

## ⚙️ Installation and Execution

### Prerequisites

- Python 3.x
- Jupyter Notebook

### Install Required Libraries

```bash
pip install pandas numpy matplotlib jupyter
```

### Clone the Repository

```bash
git clone <your-repository-url>
```

### Navigate to the Project Directory

```bash
cd Exploratory-Data-Analysis-Hospitality
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `hotels_analysis.ipynb` to explore the complete analysis.

## 💡 Skills Demonstrated

- Python Programming
- Data Analysis with Pandas
- Exploratory Data Analysis (EDA)
- Data Cleaning and Preprocessing
- Data Transformation
- Statistical Analysis
- Data Visualization
- Business-Oriented Data Analysis

## 📌 Project Outcome

This project demonstrates the application of Python-based data analysis techniques to hospitality industry data.

It provides a structured approach to exploring hotel booking patterns, understanding occupancy trends, analyzing revenue performance, and extracting business-oriented insights from raw datasets.

---

**Project Domain:** Hospitality & Hotel Analytics

**Project Type:** Exploratory Data Analysis (EDA)

**Author:** Srivalli
