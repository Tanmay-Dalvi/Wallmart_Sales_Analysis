# Walmart Sales Data Analysis (PostgreSQL + Python)

## Project Overview
This project focuses on analyzing Walmart sales data using Python for data cleaning and PostgreSQL for advanced SQL querying. The goal is to extract valuable business insights through structured queries after processing and uploading cleaned data into a relational database.

## Tools & Technologies
**Languages:** Python, SQL  
**Libraries:** pandas, sqlalchemy, psycopg2, pymysql  
**Database:** PostgreSQL  
**IDE:** Visual Studio Code  


## Data Preparation Steps

### 1. Data Cleaning (Python)
- Removed duplicate and null rows  
- Converted `unit_price` from string to float (after removing `$` symbol)  
- Created a new column `total` = `unit_price` × `quantity`  
- Renamed all columns to lowercase  
- Exported cleaned data to `Walmart_cleaned.csv`  

### 2. Load Data into PostgreSQL
- Connected to PostgreSQL using SQLAlchemy  
- Uploaded cleaned dataset into a table called **walmart**  
- Verified the data insertion with test queries  

## SQL Business Questions Solved

**Q1. Payment Methods Analysis**  
Show different payment methods with number of transactions and quantity sold.

**Q2. Top Rated Category by Branch**  
Identify the highest-rated product category in each branch.

**Q3. Busiest Day per Branch**  
Determine which day has the highest number of transactions in each branch.

**Q4. Quantity Sold per Payment Method**  
Calculate the total quantity of items sold for each payment method.

**Q5. Product Rating Insights**  
Find minimum, maximum, and average product ratings per city and category.

**Q6. Profit Analysis by Category**  
Calculate total revenue and profit by category using profit margins.

**Q7. Preferred Payment Method per Branch**  
Identify the most frequently used payment method in each branch.

**Q8. Sales by Time of Day**  
Categorize transactions into Morning, Afternoon, and Evening shifts.

**Q9. Revenue Drop Analysis**  
Identify top 5 branches with the highest revenue decrease from 2022 to 2023.

> **Note:** All SQL queries are available in the `sql_queries` directory.

## Getting Started

1. **Clone the repository**
   ```
   git clone <your-repo-url>
   ```

2. **Install Python dependencies**  
```
pip install -r requirements.txt
```


3. **Prepare your PostgreSQL database**  
- Create a PostgreSQL database (e.g., `walmart_db`)  
- Update credentials in the Python script  
- Run the ETL script to clean and upload data  

## Key Learnings
- Data preprocessing using Python and Pandas  
- Writing complex SQL queries using aggregations, window functions, and CTEs  
- Using SQLAlchemy for database connections and table creation  
- Solving real business problems through SQL analysis  

## Future Enhancements
- Add dashboards using Power BI or Tableau  
- Automate ETL pipeline using tools like Airflow  
- Integrate real-time data streaming features  


