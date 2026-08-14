# SAMPLE-DATASET-ANALYSIS
# 📊 E-Commerce Sales Data Analysis

## 📝 Project Overview
This project is a comprehensive data analysis of an e-commerce sales dataset using **Python** and **Pandas**. The goal of this project is to extract meaningful business insights by performing data manipulation, selection, filtering, sorting, grouping, and aggregation operations. 

## 🛠️ Technologies Used
* **Language:** Python 3
* **Libraries:** Pandas
* **Environment:** Google Colab / Jupyter Notebook

## 📂 Dataset Details
The dataset (`Day8_Ecommerce_Sales_Dataset.csv`) contains 100 rows and 13 columns detailing individual e-commerce orders.
* **Key Columns:** `Order_ID`, `Order_Date`, `Customer`, `City`, `Category`, `Product`, `Quantity`, `Unit_Price`, `Total_Sales`, `Rating`, `Payment_Method`.

## 🔍 Key Operations Performed
1. **Data Loading & Cleaning:** Imported the `.csv` file and inspected data types, null values, and summary statistics.
2. **Data Selection & Filtering:** 
   * Isolated high-value orders (Total Sales > ₹10,000).
   * Filtered specific combinations (e.g., Highly rated Electronics, UPI payments).
3. **Sorting:** Ranked the top-performing and lowest-performing orders.
4. **Groupby & Aggregation:** Analyzed sales across multiple dimensions:
   * **Category-wise:** Total revenue, average sales, and quantities sold per category.
   * **City-wise:** Identified the geographic regions driving the most sales.
   * **Product-wise:** Discovered the best-selling individual items.
   * **Payment Methods:** Analyzed customer payment preferences.

## 💡 Key Business Observations
Based on the data analysis, the following insights were uncovered:
* **Overall Performance:** The business generated a total revenue of **₹447,262.95** from 100 total orders, with an average order value of **₹4,472.63**.
* **Top Performing Category:** **Sports** is the most lucrative category, generating the highest total sales (₹136,026.45).
* **Top Product:** The **Coffee Maker** brought in the most revenue overall (₹51,610.25) across 7 orders.
* **Top City:** **Hyderabad** is the leading market, bringing in the highest city-wide sales at ₹59,076.45.
* **Payment Preferences:** **Credit Cards** are the most popular way to pay by total sales volume (₹106,540.25), but **UPI** was used for the highest number of individual orders (26 orders).

## 🚀 How to Run the Notebook
1. Clone this repository to your local machine.
2. Ensure you have Python and Pandas installed.
3. Open `datasetanalysis.ipynb` in Google Colab or Jupyter Notebook.
4. Upload the dataset (`Day8_Ecommerce_Sales_Dataset.csv`) to your runtime environment.
5. Run all cells to view the output and analysis tables.
