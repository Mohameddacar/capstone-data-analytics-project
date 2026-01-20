
# Bulaal Shopping Behavior — Data Analysis

Presented by: Mohamed Da’ar Muhumed

Last Updated: 19/01/2026

Purpose Statement
-----------------
The purpose of this project is to analyze customer shopping behavior at Bulaal using transactional and behavioral data. The analysis focuses on understanding how customer demographics, purchase patterns, loyalty, and product categories influence revenue and business performance. The objective is to transform raw data into clear insights that support management decision-making, customer retention strategies, and revenue optimization.

Dataset
-------
- File: `mogadishu_customer_shopping.csv`
- Records: 2,450 customer records related to shopping activity in Bulaal
- Columns: 25 (customer details, purchase behavior, product and location attributes)

Data loading
------------
The dataset is loaded into Python using pandas. Example:

```python
import pandas as pd
df = pd.read_csv('mogadishu_customer_shopping.csv')
```

This confirms the dataset is successfully imported and ready for inspection and analysis.

Data structure & initial checks
-------------------------------
- The dataset contains 25 columns describing customers, transactions, products, and locations.
- Initial inspection displays the number of rows and columns, column names, and data types (numeric vs categorical).
- A null-value check shows all columns have zero missing values, indicating the source data is complete and does not require imputation or record removal.

Data cleaning & transformations
------------------------------
- Renamed `Purchase Amount (SOS)` to `purchase_amount` to improve readability and ensure compatibility with SQL, Python, and visualization tools.
- Converted all column names to snake_case (for example: `customer_id`, `review_rating`) to follow data engineering best practices and maintain consistency across tools.

Feature engineering
-------------------
- Age groups: customers were grouped into four segments for easier demographic analysis:
   - Young Adult (18–25)
   - Adult (26–35)
   - Middle Aged (36–50)
   - Senior (51+)

Key findings
------------
- Revenue distribution across age groups indicates the 18–25 (Young Adult) group generates the highest revenue, followed by 26–35 and 36–50 — identifying Young Adults as the most valuable customer segment.
- Aggregation by gender (total orders, total revenue, average order value) shows similar revenue contributions from male and female customers, suggesting gender is not a major driver of purchasing differences at Bulaal.

Customer segmentation & loyalty
------------------------------
- Customers were segmented by previous purchase count:
   - New: 0 purchases
   - Returning: 1–4 purchases
   - Loyal: 5+ purchases
- Loyal customers generate the majority of total revenue despite being fewer in number, demonstrating the critical value of retention programs.
- Loyalty vs subscription analysis shows loyal customers are much more likely to be subscribers than first-time buyers, implying subscription strategies should target repeat buyers.

Dashboard & executive summary
-----------------------------
An interactive dashboard consolidates the analysis and allows filtering by category, gender, shipping type, and discount usage. Key highlights include:
- Total customers: 2.45K
- Average purchase amount: $55.8K
- Average review rating: 4.10
- Top-performing categories: Clothing (highest revenue)
- Top customer segment: Young Adults (most sales and spending)
- Discount usage: ~30% of purchases used discounts

Conclusion
----------
Customer behavior and loyalty — more than basic demographics — are the strongest drivers of revenue at Bulaal. Prioritizing Young Adults, nurturing loyal customers, and focusing on high-performing product categories will deliver the greatest business impact. Combining Python for data preparation, SQL for aggregation, and Power BI for visualization demonstrates a complete end-to-end data analysis workflow suitable for operational use.

Appendix
--------
- Python scripts: data loading, cleaning, and feature engineering (see notebook `mogadishu_shoping_behavior.ipynb`)
- SQL queries: segmentation and aggregation examples used in the analysis
- Power BI: dashboard file and exported visuals

Reproducibility & next steps
---------------------------
1. Create/activate a Python environment (Python 3.8+ recommended).
2. Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open the notebook:

```bash
jupyter notebook mogadishu_shoping_behavior.ipynb
```

If you’d like, I can add a `requirements.txt`, export the notebook to HTML, or commit and push these changes to your repository.

Author
------
Mohamed Da’ar Muhumed

