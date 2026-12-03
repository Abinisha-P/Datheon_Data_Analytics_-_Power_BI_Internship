# Superstore Retail Sales -- Exploratory Data Analysis (EDA)

## Project Overview

This project performs Exploratory Data Analysis (EDA) on a Superstore
retail sales dataset. The goal is to understand customer purchasing
patterns, monthly sales trends, product-category performance, regional
performance, and the relationship between discounts and profit.

## Objectives

-   Analyze customer purchase volume.
-   Explore monthly sales trends and seasonality.
-   Compare sales and profit across product categories, regions, and
    customer segments.
-   Examine how discount levels are associated with profit.
-   Identify useful business insights and recommendations.

## Dataset

-   **Source:** [Datheon -- Superstore Sales
    Dataset](https://www.datheon.in/datasets/superstore_sales.csv)
-   **Initial size:** 10,800 rows and 21 columns.
-   **Final cleaned size:** 9,994 rows and 23 columns.
-   The additional columns are `year_month` and `month`, created for
    time-based analysis.

## Tools and Technologies

-   **Python** -- Programming language
-   **Jupyter Notebook** -- Development environment
-   **Pandas** -- Data cleaning and data analysis
-   **Matplotlib** -- Data visualization
-   **Seaborn** -- Statistical data visualization
-   **GitHub** -- Project hosting and version control

## Data Cleaning

The following data preparation steps were performed: 1. Checked the
dataset structure, column names, data types, and missing values. 2.
Removed duplicate records. 3. Removed rows missing important values such
as order date, order ID, sales, or profit. 4. Converted order and
shipping dates into datetime format. 5. Standardized column names. 6.
Created `year_month` and `month` columns for monthly analysis. 7.
Checked missing values after cleaning. A small number of postal-code
values remained missing; the main analysis fields were complete.

## Exploratory Data Analysis

The notebook includes: - Category-wise sales and profit analysis. -
Region-wise sales and profit analysis. - Customer-segment analysis. -
Monthly sales trend and seasonality analysis. - Discount versus profit
analysis. - Top customers by sales. - Top customers by purchase
quantity.

## Key Business Findings

1.  **Category performance:** Technology recorded the highest sales,
    approximately **\$836,154.03**.
2.  **Regional performance:** The West region recorded the highest
    sales, approximately **\$725,457.82**.
3.  **Customer segments:** The Consumer segment generated the highest
    sales, approximately **\$1,161,401**.
4.  **Monthly trend:** November recorded the highest monthly sales,
    approximately **\$352,461.07**, followed by December.
5.  **Discount and profit:** Higher discount levels were associated with
    lower average profits in several discount groups. For example, the
    average profit at a 30% discount was approximately **-\$45.68**. The
    discount strategy may need further review.

## How to Run the Project

1.  Download or clone this repository.

2.  Make sure Python and Jupyter Notebook are installed.

3.  Install the required libraries:

    ``` bash
    pip install pandas matplotlib seaborn jupyter
    ```

4.  Open the notebook in Jupyter:

    ``` bash
    jupyter notebook
    ```

5.  Open `Superstore_Analysis.ipynb` and run the cells from top to
    bottom.

## Project Files

-   `Superstore_Analysis.ipynb` -- Jupyter Notebook containing data
    cleaning, analysis, visualizations, and findings.
-   `README.md` -- Project description, methods, and key findings.

## Conclusion

The analysis highlights differences in sales performance across
categories, regions, and customer segments. It also shows seasonal
changes in sales and an association between higher discounts and lower
average profits. These findings can help guide further investigation
into sales planning and discount decisions.

------------------------------------------------------------------------

**Project:** Exploratory Data Analysis on Superstore Retail Sales\
**Internship:** Datheon Data Analytics & Power BI Internship
