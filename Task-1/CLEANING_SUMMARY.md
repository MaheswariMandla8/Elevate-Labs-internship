# Cleaning Summary

## Dataset

- Source file: `Sample - Superstore.csv`

## Before Cleaning

- Shape: (9994, 21)

- Duplicate rows: 0

- Null counts (non-zero): {}

## Actions Performed

- Renamed columns to `snake_case`.

- Trimmed whitespace; standardized casing for key text columns.

- Converted `order_date` and `ship_date` to datetime.

- Type fixes attempted for: ['postal_code', 'profit', 'sales', 'quantity', 'discount'].

- Missing values: dropped rows with missing `order_id`; numeric filled with 0; text filled with 'Unknown'.

- Removed exact duplicate rows.

- Winsorized potential outliers in: ['sales', 'profit', 'discount', 'quantity'] (1st–99th percentile).

## After Cleaning

- Shape: (9994, 23)

- Null counts (non-zero): {}

## Outputs

- Cleaned CSV: `Superstore_cleaned.csv`
