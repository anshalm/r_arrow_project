# r_arrow_project
# R Arrow Project — NYC Taxi Cabs Large Dataset Analysis

Hi everyone! This project focuses on working with large datasets 
using the Arrow package in R — specifically the NYC Taxi Cabs 
dataset containing 1.7 million rows of ride data. We filter 
down to January 2022 and perform descriptive statistical analysis.
Please leave feedback — it would be much appreciated, thank you!

## What This Project Covers
- arrow — open_dataset(), collect(), parquet format handling
- dplyr — filter, group_by, summarise, reframe
- janitor — remove_empty() for large dataset column cleaning
- naniar — missing value awareness
- DescTools — Mode() for statistical mode calculation
- Descriptive Statistics — sum, mean, mode, median on real data

## Key Concept — Working with Large Datasets
When working with datasets too large to load into memory directly:
1. Use open_dataset() to open the file reference without loading
2. Filter by year, month or other indicator before collecting
3. Use collect() to pull only the filtered subset into memory
4. Remove empty columns with remove_empty() from janitor
5. Use na.rm = TRUE for calculations on columns with NA values

This lazy evaluation pattern — filter first, collect second — 
is how data professionals handle production scale datasets 
without crashing R or exhausting memory.

## Dataset
NYC Taxi Cabs Dataset — 1.7 million rows across multiple years
stored in Parquet format. Filtered to January 2022 — 5,442 rows
and 20 columns after cleaning.

## Key Findings — January 2022
- VTS vendor carried 5,334 passengers vs CMT with 1,895 — 
  nearly 3x more rides
- Average trip distance — 3.05 miles
- Most common payment method — Credit Card
- Median fare amount — $9.00 USD

## Why Parquet Format
Parquet is a columnar storage format optimized for large datasets
— faster to read, smaller file size than CSV, and natively 
supported by arrow for efficient filtering before loading.

## Notes
README written with AI assistance. All R code written organically.