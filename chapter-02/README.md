# Chapter 02 - Preparing Data for Analysis

## Overview

This chapter focuses on the data preparation process (also known as data munging or data wrangling), a fundamental step prior to analysis that typically consumes a significant portion of an analyst's time. It covers everything from understanding different data types and reviewing SQL query structure to applying practical techniques for profiling, cleaning, and shaping data, ensuring it is optimized for use in Business Intelligence, visualization, statistical, or Machine Learning tools.

## Learning objectives

- Understand the different categories and types of data (structured vs. unstructured, quantitative vs. qualitative and sparse data).
- Review the fundamental structure of SQL queries.
- Profile data to analyze distributions by creating histograms, frequencies, binning, and quantiles (n-tiles).
- Evaluate and ensure data quality by detecting and removing duplicate records using `GROUP BY` and `DISTINCT`.
- Clean data using `CASE` statement transformations, applying type conversions (casting), and handling null or missing values with specific functions such as `COALESCE` and `NULLIF`.
- Reshape query results (shaping data) using transposition techniques (pivoting with `CASE` and unpivoting with `UNION`) tailored to the final analytical goal.

## Concepts learned

So far in this chapter, I have learned the foundational concepts of data preparation and data exploration. The key concepts include:

- **Data Preparation & Data Dictionaries:** Understanding that data cleaning and wrangling typically take up around 60% of an analyst's time, and recognizing the importance of a data dictionary to understand field definitions, data types, and business context.
- **Core Data Types:** Identifying the main categories of database data types: strings, numeric, logical (boolean), and datetime.
- **Structured vs. Unstructured Data:** Differentiating between structured data (organized into rows for entity instances and columns for attributes in relational databases) and unstructured data (documents, emails, web pages, images, videos, and audio files), which lacks a predetermined data model and is harder for relational databases to store and query with SQL.
- **Quantitative vs. Qualitative Data:** Distinguishing numeric measurements of people, things, and events—often accompanied by descriptors such as customer information or product type (e.g., temperature and humidity readings)—from text-based descriptions, opinions, and feelings (e.g., "hot and humid").
- **SQL Query Structure:** Reviewing the fundamental clauses of a SQL query, including `SELECT`, `FROM`, `JOIN`, `WHERE`, and `GROUP BY`.
- **Database Protection (`LIMIT` and Sampling):** Using row limits and sampling techniques as essential tools to explore large datasets without overloading the database (noting dialect differences: PostgreSQL and MySQL use `LIMIT`, whereas SQL Server uses `TOP`).

## Reference

Book: SQL for Data Analysis: Advanced Techniques
for Transforming Data into Insights.

Author: Cathy Tanimura.

Publisher: O'Reilly Media.

Official code repository:
https://github.com/cathytanimura/sql_book
