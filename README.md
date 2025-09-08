# sales_data_analysis

Project Overview
This project performs an exploratory data analysis (EDA) on a merchandise sales dataset. The primary goal is to uncover trends, patterns, and key insights from sales data using Python libraries such as Pandas, Matplotlib, and Seaborn. The analysis is documented in the Sales.ipynb Jupyter Notebook.

Dataset
The analysis is based on the merch_sales.csv file, which contains transactional data. The dataset includes the following columns:

Order ID

Order Date

Product ID

Product Category

Buyer Gender

Buyer Age

Order Location

International Shipping

Sales Price

Shipping Charges

Sales per Unit

Quantity

Total Sales

Rating

Review

Analysis and Visualizations
The Jupyter Notebook follows a structured approach to analyze the data:

Data Loading and Inspection: The dataset is loaded, and initial information such as data types, non-null counts, and summary statistics are reviewed.

Data Cleaning: The Order Date is converted to a datetime format, and the dataset is checked for duplicate entries.

Data Visualization: Several plots are generated to visualize different aspects of the sales data.

Key Visualizations
The following visualizations were created to highlight important business metrics:

Total Sales Over Time: A line graph showing daily sales trends, identifying peaks and troughs throughout the year.

Top 10 Locations by Total Sales: A bar chart that ranks the highest-performing cities by sales, with Sydney and San Francisco leading.

Age Distribution of Buyers: A histogram illustrating the age demographics of the customers, with a primary concentration in the early-to-mid 20s.

Correlation Matrix: A heatmap displaying the relationships between numerical features, highlighting a strong positive correlation between Quantity and Total Sales.

Proportion of International Shipping: A pie chart showing that the vast majority (82.5%) of shipments are domestic.

Monthly Sales Trend: A bar chart illustrating aggregated monthly sales, which shows a significant peak in July 2024.

Key Insights
Peak Sales Period: Sales activity was highest in July and August of 2024.

Top Markets: Sydney and San Francisco are the most significant locations in terms of sales revenue.

Primary Customer Base: The main customer age group is between 18 and 35, particularly those in their early 20s.

Sales Drivers: The quantity of items sold is the strongest indicator of total sales value.

Shipping Logistics: Domestic shipping constitutes the bulk of the business operations.

Tools and Libraries Used
Python 3

Pandas: For data manipulation and analysis.

NumPy: For numerical operations.

Matplotlib: For creating static, animated, and interactive visualizations.

Seaborn: For making statistical graphics more attractive and informative.

Jupyter Notebook: For interactive data analysis and documentation.

How to Run
Ensure you have Python and Jupyter Notebook installed.

Install the required libraries:

pip install pandas numpy matplotlib seaborn

Download the Sales.ipynb notebook and the merch_sales.csv dataset.

Place both files in the same directory.

Launch Jupyter Notebook and open Sales.ipynb.

Run the cells sequentially to reproduce the analysis.
