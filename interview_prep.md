# Interview Preparation Guide

## Technical Question 1: Explain a LEFT JOIN

A LEFT JOIN returns all records from the table on the left and matching records from the table on the right. If there is no match, NULL values are returned for the right table columns.

Example use case:
A company wants to view all customers and any orders they have made, including customers who have never placed an order.

---

## Technical Question 2: How do you handle missing data?

The approach depends on the data and business problem.

Common strategies include:

- Removing rows with excessive missing values.
- Imputing numerical values using mean or median.
- Filling categorical values using the mode.
- Using forward-fill or backward-fill methods for time-series data.

The chosen method should minimize bias and preserve analytical accuracy.

---

## Technical Question 3: Mean vs Median

Mean:
- Average of all values.
- Sensitive to outliers.

Median:
- Middle value after sorting.
- Resistant to outliers.

Median is preferred when data contains extreme values.

---

## Technical Question 4: What is a p-value?

A p-value measures the probability of observing the obtained results if the null hypothesis is true.

- p-value < 0.05 indicates statistical significance.
- p-value ≥ 0.05 suggests insufficient evidence to reject the null hypothesis.

---

## Technical Question 5: How Would You Investigate a Sudden Drop in Sales?

1. Verify data quality.
2. Examine sales trends over time.
3. Segment customers and products.
4. Review recent operational changes.
5. Check marketing performance.
6. Compare competitor and market activities.
7. Identify affected locations or product categories.

---

# STAR Story 1: Solving a Data Quality Problem

## Situation

While analyzing a sales dataset, I discovered numerous missing values and duplicate records.

## Task

Ensure data quality before conducting analysis.

## Action

I performed a full data-quality audit, identified inconsistencies, removed duplicates, and applied appropriate missing-value treatments using Python and Pandas.

## Result

The cleaned dataset improved analysis reliability and allowed accurate reporting of key business metrics.

---

# STAR Story 2: Delivering a Business Insight

## Situation

A retail sales analysis project required identifying opportunities for revenue growth.

## Task

Determine which products and customer groups contributed most to revenue.

## Action

I analyzed transactional data using SQL and Python, created visualizations, and developed KPI scorecards.

## Result

The analysis identified the highest-performing product categories and customer segments, providing actionable recommendations for inventory planning and marketing investment.
