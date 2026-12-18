# Food Delivery Data Analysis

A Python-based data analysis project exploring food delivery orders, restaurant performance, customer ratings, pricing, and delivery trends.

**Academic Project:** Level 3 — Semester 1  
**Program:** Digital Egypt Cubs Initiative (DECI)

## Project Overview

This project analyzes a food delivery dataset to understand ordering patterns and evaluate restaurant performance. It focuses on data quality, exploratory data analysis (EDA), feature engineering, and translating analytical findings into practical business recommendations.

## Objectives

- Analyze delivery performance across restaurants and cities.
- Explore customer ratings and satisfaction patterns.
- Compare order prices between restaurants.
- Identify patterns in customer orders and payment methods.
- Develop data-driven insights and recommendations to improve the customer experience.

## Dataset

The original dataset contains **2,050 rows and 12 columns**. It includes order details, customer identifiers, restaurant and city information, delivery times, menu items, quantities, prices, discounts, payment methods, and customer ratings.

| Column | Description |
|---|---|
| `order_id` | Order identifier |
| `customer_id` | Customer identifier |
| `restaurant` | Restaurant name |
| `city` | City associated with the order |
| `order_date` | Date and time of the order |
| `delivery_time_minutes` | Delivery duration in minutes |
| `item` | Ordered food item |
| `quantity` | Number of items ordered |
| `price` | Original order price |
| `discount` | Discount percentage |
| `payment_method` | Payment method used |
| `rating` | Customer rating |

## Data Preparation

The initial data quality assessment identified missing values, repeated records, inconsistent city capitalization, and invalid negative delivery times.

| Data quality issue | Initial finding | Treatment |
|---|---:|---|
| Missing `city` values | 103 | Filled using the mode |
| Missing `delivery_time_minutes` values | 107 | Filled using the median |
| Missing `rating` values | 105 | Filled using the mean |
| Duplicate rows | 50 | Removed |
| Negative delivery times | 3 | Removed as invalid values |
| Inconsistent city capitalization | Multiple formats | Standardized using title case |

After these preparation steps, the analysis dataset contains **1,997 rows**.

## Analysis Workflow

1. **Dataset inspection:** reviewed the dataset structure, columns, data types, and summary statistics.
2. **Data quality assessment:** checked missing values, duplicate records, inconsistent text values, and invalid delivery times.
3. **Data cleaning:** removed duplicates and invalid delivery records, filled missing values, and standardized city names.
4. **Outlier review:** used box plots to inspect price, quantity, delivery time, and rating. Potentially meaningful observations were retained rather than automatically removed.
5. **Exploratory data analysis:** analyzed numerical distributions, order counts, payment preferences, and relationships between variables.
6. **Feature engineering:** created additional columns to support pricing and delivery-performance analysis.
7. **Business interpretation:** translated the analysis into findings and recommendations.

## Feature Engineering

### `final_price`

Calculates the order price after applying the discount percentage:

`final_price = price - (price * discount / 100)`

### `delivery_performance`

Groups delivery durations into three categories: **Fast**, **Normal**, and **Slow**, using the thresholds defined in the notebook.

## Selected Visualizations

### Average Delivery Time by Restaurant

![Average delivery time by restaurant](assets/delivery_time_by_restaurant.png)

### Average Customer Rating by Restaurant

![Average customer rating by restaurant](assets/rating_by_restaurant.png)

### Orders by City

![Orders by city](assets/orders_by_city.png)

### Price Distribution

![Price distribution](assets/price_distribution.png)

### Delivery Time Distribution

![Delivery time distribution](assets/delivery_time_distribution.png)

## Key Findings

The following figures are calculated from the cleaned dataset produced by the notebook:

- Average delivery time: approximately **35.37 minutes**.
- Average order price: approximately **172.07** in the dataset's price units.
- Average order quantity: approximately **2.66 items**.
- Average customer rating: approximately **2.98 out of 5**.
- **Kebab House** has the lowest average delivery time in this dataset, at approximately **33.32 minutes**.
- **Pizza Hub** has the highest average delivery time in this dataset, at approximately **36.48 minutes**.
- Average ratings are relatively close across restaurants, ranging from approximately **2.89** to **3.07**.

These are descriptive results from the supplied dataset; they do not establish the causes of differences between restaurants.

## Business Recommendations

- Monitor delivery performance regularly and investigate restaurants with longer average delivery times.
- Review pricing strategies across restaurants to ensure that prices reflect the value offered.
- Use discounts thoughtfully and evaluate their effect on orders and final prices.
- Track customer ratings over time to identify service-quality issues and opportunities for improvement.
- Monitor unusually long delivery times to help identify operational delays.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook / Google Colab

## Project Structure

```text
Food-Delivery-Data-Analysis/
├── README.md
├── Food_Delivery_Data_Analysis.ipynb
├── Food_Delivery.csv
└── assets/
    ├── delivery_time_by_restaurant.png
    ├── rating_by_restaurant.png
    ├── orders_by_city.png
    ├── price_distribution.png
    └── delivery_time_distribution.png
```

## How to Run

1. Clone or download this repository.
2. Make sure `Food_Delivery.csv` is in the same directory as the notebook.
3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib jupyter
   ```

4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Food_Delivery_Data_Analysis.ipynb` and run the cells from top to bottom.

You can also upload the notebook and CSV file to Google Colab, keeping both files in the same working directory.

## Notes

- The notebook was executed successfully with the included CSV file, and its outputs are saved in the notebook.
- The visualizations in this README are exported from that execution.
- Before making the repository public, confirm that you have permission to redistribute the dataset. If the dataset is restricted, remove `Food_Delivery.csv` and update the setup instructions accordingly.
