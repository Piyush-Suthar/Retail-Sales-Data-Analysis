# Retail-Sales-Data-Analysis

📌 **Project Overview
**
  This project performs exploratory data analysis (EDA) and visualization on a retail sales dataset to uncover insights about customer behavior, sales performance, and         trends over time.
  The analysis is implemented using Python (Pandas, Matplotlib, Seaborn) and covers various business intelligence metrics such as monthly sales comparison, product category   trends, gender-wise and age-group-wise sales analysis.

📂 **Dataset Information**

      Source: retail_sales_dataset.csv

      Key Columns Used:

      Date → Transaction date

      Total Amount → Total transaction value

      Product Category → Product classification

      Gender → Customer gender

      Age → Customer age

      Price per Unit → Price of purchased product

🔧 **Steps Performed**
1️⃣ **Data Preprocessing**

      Loaded dataset using pandas.read_csv()

      Checked for missing values using isnull().sum()

      Dropped Transaction ID column (not required for analysis)

      Converted Date column to datetime format

      Extracted Month and Year columns from Date

2️⃣ **Descriptive Statistics**

      Generated statistical summary for numerical columns using .describe()

      Observed:

      Age:

      25% of customers are below 29

      50% (median) are below 42

      75% are below 53

      Mean age ≈ 41

      Minimum age = 18

3️⃣ **Time-Based Analysis**

      Daily Sales Trend → Grouped data by Date and calculated total sales

      Identified maximum and minimum sales days

      Monthly Sales Comparison (2023 vs 2024):

      Used groupby() on Month_Name

      Visualized with Seaborn barplot

      Displayed clear month-over-month comparison

4️⃣ **Product Category Analysis**

      Grouped data by Product Category

      Compared sales between 2023 and 2024

      Visualized using grouped bar charts

5️⃣ **Gender-Wise Sales Performance**

      Aggregated total sales by Gender

      Displayed using bar chart

6️⃣ **Age Group Analysis**

      Created custom function ageg() to classify ages into buckets:

      18 to 22

      23 to 27

      28 to 32

      33 to 37

      38 to above 60

      Visualized sales contribution per age group

7️⃣ **Price Segment Analysis**

      Grouped data by Price per Unit

      Visualized customer behavior vs price segment using a line chart

8️⃣ **Combined Age Group & Product Category Analysis**

      Created a pivot table showing sales distribution across both AgeGroup and Product Category

      Visualized with Seaborn heatmap for better insight

📊 **Key Visualizations**

      Monthly Sales Comparison (2023 vs 2024)

      Product Category Sales Comparison

      Gender-wise Sales Performance

      Age Group-wise Sales Distribution

      Customer Price Sensitivity (Line Plot)

      Heatmap of Age Group vs Product Category Sales

🛠️ **Tools & Libraries Used**

      Python → Core language

      Pandas → Data cleaning, transformation, and aggregation

      Matplotlib → Basic plotting and customizations

      Seaborn → Advanced visualization and heatmaps

      Calendar → Sorting months in calendar order

📌 **Key Insights**

      Identified peak and lowest sales days

      Observed year-over-year trends for each month

      Detected which product categories drive the most revenue

      Found that specific age groups contribute higher sales

      Analyzed customer spending behavior across price segments
