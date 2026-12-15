# olist-sql-portfolio

SQL practice on relevant domain topics: analyst-style questions answered with SQL I wrote on the
[Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
(about 100k orders from 2016 to 2018: orders, items, payments, reviews, customers, sellers, products).

## How each analysis is done

Every file in `reps/` follows the same steps (see `reps/_template.md`):

1. **Question**: the business question in plain language, with any terms defined first
   (for example, what counts as a "late" delivery).
2. **Tables**: which tables answer it, and why.
3. **Grain**: what one row of the result represents.
4. **Joins**: how the tables connect, and a check that joins don't duplicate rows (fan-out).
5. **Validation**: written checks that the result is right, not just that the query runs.
6. **Finding**: two or three sentences in business language.

## Repo layout

```
reps/        one file per analysis, numbered in the order written
.gitignore   keeps the database and raw CSVs out of the repo
```

## Data

The data is not stored here. Download it from Kaggle (link above) and load the CSVs into a local
SQLite database. Queries are written for SQLite.

## Status

In progress.
