# Sales Data Analysis

Welcome to the Data Science challenge! Your task is to clean a messy e-commerce dataset and compute some key business metrics.

## The Data

You have been provided with `sales_data.csv`, which contains 500 rows of recent sales data. Unfortunately, the data extraction process was flawed, and the dataset is messy:
- `order_id`: Some IDs are missing.
- `date`: Dates are in mixed formats (e.g., `YYYY-MM-DD`, `MM/DD/YYYY`, `MMM DD, YYYY`). Some dates are corrupted entirely (e.g. `Invalid Date`).
- `item`: Inconsistent casing (e.g., `Widget A`, `widget a`, `WIDGET A`).
- `quantity`: Some quantities are negative, and some are missing.
- `price`: Prices are represented as strings with a leading `$` (e.g., `$10.50`), and some are missing.

## Your Task

Open the `analysis.ipynb` Jupyter Notebook and complete the pipeline. You must perform the following transformations strictly using `pandas`:

1. **Remove Missing Orders**: Drop any rows where `order_id` is missing (`NaN`).
2. **Clean Dates**: Convert the `date` column to a standard `YYYY-MM-DD` string format. Drop any rows where the date is invalid or cannot be parsed.
3. **Standardize Items**: Standardize the `item` names to Title Case (e.g., `Widget A`).
4. **Fix Quantities**: Convert any negative `quantity` values to their absolute positive values. If `quantity` is missing, fill it with `1`. Ensure the final column is an integer.
5. **Clean Prices**: Remove the `$` sign and convert the `price` column to a float. If `price` is missing, fill it with the **median price** for that specific `item` across the rest of the dataset.
6. **Calculate Revenue**: Create a new column called `total_revenue` which is `quantity * price`.
7. **Save Data**: Export the cleaned DataFrame to `cleaned_sales.csv` without the index.

## Business Questions

In addition to cleaning the data, you must answer three specific business questions by calculating them and storing the result in the predefined variables at the bottom of the notebook:

- `total_revenue_all`: A float representing the sum of all `total_revenue`.
- `most_popular_item`: A string representing the name of the `item` that had the highest total `quantity` sold.
- `average_order_value`: A float representing the average `total_revenue` per order.

## Testing

You can use the cell at the bottom of the notebook to print and verify your results. 
When you are ready, our hidden automated test suite will execute your notebook from top to bottom and verify your `cleaned_sales.csv` and your metric variables.

Best of luck!