# Olist E-Commerce: SQL Analysis

Its me answering business questions about a Brazilian online marketplace using SQL. Each analysis I do
states the question i'm answering, shows the query I wrote by hand, and documents how I checked the results and my findings.

> **Status:** work in progress. Analyses are added to the table below as they are completed.

## The data

The [Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
is a public set of about 100,000 real, anonymized orders placed on the Olist marketplace between
2016 and 2018. It links orders to their items, payments, customer reviews, customers, sellers,
and products, along with order timestamps from purchase through delivery.

## Analyses

| # | Question | Area |
|---|----------|------|
| | *First analysis in progress* | |

## How each analysis is built

Every analysis is in [`reps/`](reps/) and goes over:

1. **Question**: the business question, with any ambiguous terms defined up front
   (for example, exactly what counts as a "late" delivery).
2. **Tables and grain**: which tables are used, and what one row of the result represents.
3. **Joins**: how the tables connect, checking that joins don't duplicate rows.
4. **Query**: the SQL.
5. **Validation**: written checks that the numbers are right.
6. **Finding**: two or three sentences on what the result means for the business.

## Running the queries

The data isn't stored in this repo. To reproduce an analysis, download the CSVs from Kaggle
and load them into a SQLite database; the queries are written for SQLite.

## Exclaimers about AI use

Anthropics Claude was used in this project as tutor. Learning SQL I primarily rely on primary sources available online. Claude is then used only to cover specific topics, review SQL code, and provide insight on different ways to write cleaner and readable code. It is not used to write parts 1-6 of the analysis. 
