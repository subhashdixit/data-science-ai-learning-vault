# Pandas

*Last updated: 27 November 2026 · Simple explanations, editable processes and detailed topic notes.*

**Contents**

- [01 · Start here](#pandas-start)
- [02 · Follow one complete process](#pandas-worked-process)
- [03 · Keep the meaning of each row](#practice-keep-the-meaning-of-each-row)
- [04 · Series and DataFrames](#series-and-dataframes)
- [05 · Data Loading](#data-loading)
- [06 · Data Cleaning](#data-cleaning)
    - [6.1 · Missing Values](#missing-values)
    - [6.2 · Duplicates](#duplicates)
    - [6.3 · Outliers](#outliers)
    - [6.4 · Data Types](#data-types)
- [07 · Data Transformation](#data-transformation)
    - [7.1 · Filtering and Selection](#filtering-and-selection)
    - [7.2 · Sorting](#sorting)
    - [7.3 · GroupBy Operations](#groupby-operations)
    - [7.4 · Aggregations](#aggregations)
    - [7.5 · Merging and Joining](#merging-and-joining)
    - [7.6 · Reshaping](#reshaping)
- [08 · Time Series in Pandas](#time-series-in-pandas)
- [09 · Performance Tips](#performance-tips)
- [10 · Reconcile customer orders without silently multiplying revenue](#practical-case)
- [11 · Data Manipulation Made Easy](#pandas-data-manipulation-made-easy)
- [12 · WHAT IS PANDAS?](#pandas-what-is-pandas)
    - [12.1 · Why Pandas?](#pandas-why-pandas)
    - [12.2 · Pandas vs Alternatives](#pandas-pandas-vs-alternatives)
- [13 · DATA STRUCTURES](#pandas-data-structures)
    - [13.1 · Series (1D)](#pandas-series-1d)
    - [13.2 · DataFrame (2D)](#pandas-dataframe-2d)
    - [13.3 · Visual Comparison](#pandas-visual-comparison)
    - [13.4 · DataFrame Anatomy](#pandas-dataframe-anatomy)
- [14 · LOADING DATA](#pandas-loading-data)
    - [14.1 · Pandas Can Read 50+ Formats](#pandas-pandas-can-read-50-formats)
    - [14.2 · Common Read Functions](#pandas-common-read-functions)
    - [14.3 · Reading CSV (Most Common)](#pandas-reading-csv-most-common)
    - [14.4 · Writing Data](#pandas-writing-data)
- [15 · SELECTION AND INDEXING](#pandas-selection-and-indexing)
    - [15.1 · Selection Methods Comparison](#pandas-selection-methods-comparison)
    - [15.2 · Visual Guide](#pandas-visual-guide)
    - [15.3 · loc vs .iloc Decision Tree](#pandas-loc-vs-iloc-decision-tree)
    - [15.4 · Selection Patterns](#pandas-selection-patterns)
- [16 · TRANSFORMATIONS](#pandas-transformations)
    - [16.1 · Transformation Methods](#pandas-transformation-methods)
    - [16.2 · Common Transformations](#pandas-common-transformations)
    - [16.3 · Apply vs Vectorized](#pandas-apply-vs-vectorized)
    - [16.4 · Speed Comparison](#pandas-speed-comparison)
- [17 · AGGREGATIONS AND GROUPBY](#pandas-aggregations-and-groupby)
    - [17.1 · GroupBy Concept](#pandas-groupby-concept)
    - [17.2 · GroupBy Workflow](#pandas-groupby-workflow)
    - [17.3 · Common Aggregations](#pandas-common-aggregations)
    - [17.4 · Aggregation Functions](#pandas-aggregation-functions)
    - [17.5 · Real-World Example](#pandas-real-world-example)
- [18 · MERGING AND JOINING](#pandas-merging-and-joining)
    - [18.1 · Join Types Visual](#pandas-join-types-visual)
    - [18.2 · Join Types Decision Tree](#pandas-join-types-decision-tree)
    - [18.3 · Merge vs Join vs Concat](#pandas-merge-vs-join-vs-concat)
    - [18.4 · Common Merge Patterns](#pandas-common-merge-patterns)
- [19 · TIME SERIES](#pandas-time-series)
    - [19.1 · Date Operations](#pandas-date-operations)
    - [19.2 · Resampling Time Series](#pandas-resampling-time-series)
    - [19.3 · Common Time Operations](#pandas-common-time-operations)

<a id="pandas-start"></a>
## 01 · Start here

**Pandas is a Python library for labelled tables and data analysis.** A `Series` is one labelled column; a `DataFrame` is a two-dimensional table. Start with one clear meaning for each row.

| Need | Operation | Important check |
|---|---|---|
| Inspect | `head`, `info`, `dtypes`, `describe` | Shape, units, missing values and record grain |
| Select | `.loc` by label, `.iloc` by position | Labels and positions can differ |
| Filter | Boolean condition | Use `&` / `|` with parentheses for vector conditions |
| Create a column | Vectorized assignment | Index alignment can change the result |
| Summarize groups | `groupby().agg(...)` | Missing groups, categories and denominator definitions |
| Combine | `merge`, `join`, `concat` | Key uniqueness and row multiplication |
| Handle dates | Parse, timezone, resample, rolling | Time order, label availability and window boundaries |

Pandas aligns many operations by labels, while NumPy usually works by position. Know which behavior you need. Prefer one explicit `.loc[...] = ...` assignment to chained assignment. Copy-on-Write behavior and migration details depend on pandas version; use the [official guide](https://pandas.pydata.org/docs/user_guide/copy_on_write.html) for the installed release.


<a id="pandas-worked-process"></a>
## 02 · Follow one complete process

We want total order value per city. First check what one row represents; then join the customer lookup and aggregate.

```python
import pandas as pd
orders = pd.DataFrame({"customer_id": [1, 1, 2], "amount": [100, 200, 300]})
customers = pd.DataFrame({"customer_id": [1, 2], "city": ["A", "B"]})
joined = orders.merge(customers, on="customer_id", how="left", validate="many_to_one")
assert joined["city"].notna().all()
totals = joined.groupby("city", dropna=False)["amount"].sum()
assert totals.to_dict() == {"A": 300, "B": 300}
```

![Three orders become one summed result per city](../../images/curriculum/01-Foundations/03-Pandas/002-pandas-groupby-sums.png)

| Step | What happens | Check |
|---|---|---|
| Load | Three order rows; two customer rows | One customer can have several orders |
| Join | Attach one city to each order | `many_to_one` rejects duplicate lookup keys |
| Audit | Three rows remain; no city is missing | A left join alone does not prove complete matching |
| Group | A has 100 + 200; B has 300 | Two summary rows, each total 300 |

![Two order rows matching two duplicate lookup rows produce four joined rows](../../images/curriculum/01-Foundations/03-Pandas/001-pandas-join-cardinality.png)

A duplicated customer key can multiply revenue without an error unless we validate it. `drop_duplicates` is not a universal fix: decide which record/version is correct.

A missing value is not zero. Use nullable types when absence matters. `fillna` is a modelling/business decision; the training subset must define learned imputation. For `pivot`, duplicate keys can fail; `pivot_table` aggregates under a stated rule.

For time features, sort within entity before lag/rolling operations. Shift the target before using its history to predict it. Save timezone and unit conventions with the dataset.

Reference: [merging and joins](https://pandas.pydata.org/docs/user_guide/merging.html).


<a id="practice-keep-the-meaning-of-each-row"></a>
## 03 · Keep the meaning of each row

A DataFrame join is like pairing receipts with store details. Two matching store rows can silently double a receipt.


**Inspect** → **Transform** → **Check**

Join 10 listing rows to a property table. If two rows match property A, an ordinary left join duplicates A's listings. Verify a many-to-one relationship and compare counts before and after the join.


| Situation | What to try |
| --- | --- |
| Attach attributes | Join by a validated key. |
| Calculate one value per group | Aggregate, then name the new grain. |
| Keep the original rows | Use a group transform rather than an aggregation. |


<a id="series-and-dataframes"></a>
## 04 · Series and DataFrames

![A Series is one labeled axis, while a DataFrame is a table of labeled columns sharing a row index. Arithmetic aligns labels. Two columns in different row orders can still add correctly by index, but duplicate labels or an unintended index can expand or misalign results.](../../images/curriculum/01-Foundations/01-Programming/03-Pandas/003-series-and-dataframes.png)

A Series is one labeled axis, while a DataFrame is a table of labeled columns sharing a row index. Arithmetic aligns labels. Two columns in different row orders can still add correctly by index, but duplicate labels or an unintended index can expand or misalign results.


<a id="data-loading"></a>
## 05 · Data Loading

![Load a small sample first, then set dtype, date parsing, and missing markers based on the source contract. Preserve IDs as strings so leading zeroes survive. Validate shape, column names, and key uniqueness immediately after parsing.](../../images/curriculum/01-Foundations/01-Programming/03-Pandas/004-data-loading.png)

Load a small sample first, then set dtype, date parsing, and missing markers based on the source contract. Preserve IDs as strings so leading zeroes survive. Validate shape, column names, and key uniqueness immediately after parsing.


<a id="data-cleaning"></a>
## 06 · Data Cleaning

Profile the raw table, separate invalid from unusual rows, apply documented rules, and compare row counts and metric totals before and after. Keep quarantine reasons so a sudden missingness spike can be traced back to the producer.

**💙 Real Data is Messy - Cleaning is 80% of Work!**

**Missing Data Handling**


```mermaid
graph TD
    A[Missing Data] --> B[Detect]
    A --> C[Handle]
    
    B --> D[.isnull<br/>.notnull<br/>.isna]
    C --> E[Drop]
    C --> F[Fill]
    
    E --> G[.dropna<br/>Remove rows/cols]
    F --> H[.fillna<br/>Replace with value]
    
    style C fill:#fff9c4
```

**Missing Data Strategies**


**💡 When to Drop vs Fill**

```
DECISION TREE:

Missing data → How much is missing?

< 5% missing:
  → Safe to drop rows
  → df.dropna()

5-30% missing:
  → Depends on column importance
  → Fill with mean/median/mode
  → df.fillna(df.mean())

> 30% missing:
  → Column might be useless
  → Consider dropping entire column
  → df.drop(columns=['bad_column'])

100% missing:
  → Always drop!
  → df.dropna(axis=1, how='all')
```

**Fill Strategies by Data Type**


```
Numerical columns:
- Mean: For normal distribution
- Median: For skewed data (better!)
- Mode: For discrete values
- Forward fill: Time series
- Interpolate: Smooth time series

Categorical columns:
- Mode: Most frequent value
- 'Unknown': Create new category
- Forward fill: Time series

Boolean columns:
- Mode: Most common
- False: Conservative default
```

**Duplicate Handling**


```
Detect duplicates:
df.duplicated() → Boolean mask
df[df.duplicated()] → View duplicates

Remove duplicates:
df.drop_duplicates() → Keep first occurrence
df.drop_duplicates(keep='last') → Keep last
df.drop_duplicates(subset=['email']) → By column

Check for duplicates in specific column:
df['email'].duplicated().sum() → Count
```

**Data Type Cleaning**


```
Common issues:

1. Numbers stored as strings:
   df['price'] = df['price'].astype(float)

2. Dates stored as strings:
   df['date'] = pd.to_datetime(df['date'])

3. Categories as objects:
   df['category'] = df['category'].astype('category')
   (Uses less memory!)

4. Remove whitespace:
   df['name'] = df['name'].str.strip()

5. Lowercase everything:
   df['email'] = df['email'].str.lower()
```

**⚠️ Cleaning Mistakes**
```
❌ Dropping all missing data blindly:
df.dropna()  # Might lose 90% of data!

✅ Check first:
df.isnull().sum()  # See how much is missing
Then decide strategy per column

❌ Filling numerical with 0:
df.fillna(0)  # 0 might be a real value!

✅ Use mean/median:
df.fillna(df.median())
```

---


<a id="missing-values"></a>
### 6.1 · Missing Values

![Use isna() to locate missing values. Test missingness by source and segment before filling. A missing purchase amount and a purchase amount of zero have different meanings. In ML, fit imputation on training rows only and apply that same fitted rule to later rows.](../../images/curriculum/01-Foundations/01-Programming/03-Pandas/006-missing-values.png)

Use `isna()` to locate missing values. Test missingness by source and segment before filling. A missing purchase amount and a purchase amount of zero have different meanings. In ML, fit imputation on training rows only and apply that same fitted rule to later rows.


<a id="duplicates"></a>
### 6.2 · Duplicates

![Decide whether identical values describe duplicate events or separate events with equal amounts. For a unique source event ID, sort by the intended precedence and deduplicate on that key. Use repeated arrivals as an operational signal rather than silently discarding them without measurement.](../../images/curriculum/01-Foundations/01-Programming/03-Pandas/007-duplicates.png)

Decide whether identical values describe duplicate events or separate events with equal amounts. For a unique source event ID, sort by the intended precedence and deduplicate on that key. Use repeated arrivals as an operational signal rather than silently discarding them without measurement.


<a id="outliers"></a>
### 6.3 · Outliers

![Check units and provenance before removing extremes. A currency mix can create a cluster a hundred times larger, while a promotion can create genuine large orders. Compare summaries with and without the candidate outliers and document the chosen treatment.](../../images/curriculum/01-Foundations/01-Programming/03-Pandas/008-outliers.png)

Check units and provenance before removing extremes. A currency mix can create a cluster a hundred times larger, while a promotion can create genuine large orders. Compare summaries with and without the candidate outliers and document the chosen treatment.


<a id="data-types"></a>
### 6.4 · Data Types

![Use nullable integer or Boolean dtypes when missing values must coexist with nonfloating semantics, datetime types for temporal arithmetic, and categoricals for repeated labels when appropriate. Parsing amounts or timestamps without validating failed conversions can turn invalid inputs into missing values silently.](../../images/curriculum/01-Foundations/01-Programming/03-Pandas/009-data-types.png)

Use nullable integer or Boolean dtypes when missing values must coexist with nonfloating semantics, datetime types for temporal arithmetic, and categoricals for repeated labels when appropriate. Parsing amounts or timestamps without validating failed conversions can turn invalid inputs into missing values silently.


<a id="data-transformation"></a>
## 07 · Data Transformation

Write transformations at an explicit row grain. A filtered order table remains one row per order, while a customer aggregate changes to one row per customer. Use names that indicate grain and test expected uniqueness after each change.


<a id="filtering-and-selection"></a>
### 7.1 · Filtering and Selection

![Use df.loc〔mask, 〔"order_id", "amount"〕〕 for labeled selection. Combine vector conditions with parentheses and bitwise operators. Select through .loc for assignment as well, which clearly identifies which frame is being modified.](../../images/curriculum/01-Foundations/01-Programming/03-Pandas/011-filtering-and-selection.png)

Use `df.loc[mask, ["order_id", "amount"]]` for labeled selection. Combine vector conditions with parentheses and bitwise operators. Select through `.loc` for assignment as well, which clearly identifies which frame is being modified.

**💙 Boolean Indexing - Pandas Superpower**

**Filtering Concept**


```
Start with DataFrame:
   name    age  salary
0  Alice   25   50000
1  Bob     30   60000
2  Carol   28   55000
3  David   35   70000

Create Boolean mask:
df['age'] > 28
0    False
1    True
2    False
3    True

Apply mask:
df[df['age'] > 28]
   name    age  salary
1  Bob     30   60000
3  David   35   70000

Only rows where condition is True!
```

**Filtering Operators**


```mermaid
graph TD
    A[Comparison] --> B[Single Condition]
    A --> C[Multiple Conditions]
    A --> D[String Operations]
    A --> E[Membership]
    
    B --> F[> < >= <= ==<br/>!=]
    C --> G[& AND<br/>| OR<br/>~ NOT]
    D --> H[.str.contains<br/>.str.startswith<br/>.str.endswith]
    E --> I[.isin list<br/>.between a, b]
    
    style A fill:#bbdefb
```

**Common Filters**


**✅ Essential Patterns**

```
Single condition:
df[df['age'] > 25]
df[df['city'] == 'NYC']
df[df['salary'] >= 50000]

Multiple conditions (AND):
df[(df['age'] > 25) & (df['salary'] > 50000)]
MUST use parentheses!

Multiple conditions (OR):
df[(df['city'] == 'NYC') | (df['city'] == 'SF')]

Negation (NOT):
df[~(df['age'] > 25)]  # age <= 25

String contains:
df[df['name'].str.contains('A')]  # Names with 'A'

Multiple values (isin):
df[df['city'].isin(['NYC', 'SF', 'LA'])]

Range (between):
df[df['age'].between(25, 35)]  # 25 <= age <= 35
```

**Complex Filtering**


```
Real-world example:
Find customers who:
- Live in NYC or SF
- Age between 25 and 40
- Salary > 50000
- Name starts with 'A' or 'B'

df[
    (df['city'].isin(['NYC', 'SF'])) &
    (df['age'].between(25, 40)) &
    (df['salary'] > 50000) &
    (df['name'].str[0].isin(['A', 'B']))
]

Build complex filters step by step!
```

**💡 Pro Tip: Query Method**
```
Instead of brackets, use .query() for readable code:

Bracket way (hard to read):
df[(df['age'] > 25) & (df['salary'] > 50000)]

Query way (easier):
df.query('age > 25 and salary > 50000')

Query is cleaner for complex conditions!
```

**⚠️ Common Mistakes**
```
❌ Missing parentheses:
df[df['age'] > 25 & df['salary'] > 50000]  # ERROR!

✅ With parentheses:
df[(df['age'] > 25) & (df['salary'] > 50000)]

❌ Using 'and' instead of '&':
df[(df['age'] > 25) and (df['salary'] > 50000)]  # ERROR!

✅ Use & for Pandas:
df[(df['age'] > 25) & (df['salary'] > 50000)]
```

---


<a id="sorting"></a>
### 7.2 · Sorting

![Sort on the business key and a deterministic tiebreaker before selecting first or last records. A sort by timestamp alone cannot choose a stable winner when two records share that timestamp.](../../images/curriculum/01-Foundations/01-Programming/03-Pandas/012-sorting.png)

Sort on the business key and a deterministic tiebreaker before selecting first or last records. A sort by timestamp alone cannot choose a stable winner when two records share that timestamp.


<a id="groupby-operations"></a>
### 7.3 · GroupBy Operations

![A group-by splits rows by keys, applies group calculations, and combines results. Use .size() for number of rows, .count() for nonmissing values, and .transform() when results should align back to the original rows. Review how null group keys are handled.](../../images/curriculum/01-Foundations/01-Programming/03-Pandas/013-groupby-operations.png)

A group-by splits rows by keys, applies group calculations, and combines results. Use `.size()` for number of rows, `.count()` for nonmissing values, and `.transform()` when results should align back to the original rows. Review how null group keys are handled.

**Worked process — Grouping defines the denominator and the retained row grain**

![Grouping defines the denominator and the retained row grain. Orders: A:80, A:40, B:30. A has sum 120 and count 2, so mean=60. B has sum 30 and count 1, so mean=30. Overall order mean=150/3=50. A mean of customer means is (60+30)/2=45, a different equally-customer-weighted quantity.](../../images/curriculum/01-Foundations/01-Programming/03-Pandas/020-groupby-operations-worked-calculation.png)

Orders: A:80, A:40, B:30.

Group by customer and aggregate at the requested grain. Compute sums and counts from the same eligible rows before deriving per-order quantities.

A has sum 120 and count 2, so mean=60. B has sum 30 and count 1, so mean=30. Overall order mean=150/3=50.

A mean of customer means is (60+30)/2=45, a different equally-customer-weighted quantity.

**When this helps.** Choose which population receives equal weight: orders or customers. Reconcile sums before publishing an average.

**Check before applying.** Missing amounts can make count of rows differ from count of nonmissing amounts. State which denominator the aggregate uses.


<a id="aggregations"></a>
### 7.4 · Aggregations

![Specify each aggregation and resulting column name. For rates, often sum the numerators and denominators and divide afterwards. Averaging daily conversion rates equally answers a different question than calculating conversion over every visit.](../../images/curriculum/01-Foundations/01-Programming/03-Pandas/014-aggregations.png)

Specify each aggregation and resulting column name. For rates, often sum the numerators and denominators and divide afterwards. Averaging daily conversion rates equally answers a different question than calculating conversion over every visit.


<a id="merging-and-joining"></a>
### 7.5 · Merging and Joining

![Orders. A: 80, A: 40. Total 120 at order grain. Customer records. A has two rows, for the old region and the new region. Joining on customer ID alone matches each order to both rows. Fix the grain. Select one current row per customer or join each order to one time-valid version. Check cardinality and assert the total remains 120.](../../images/curriculum/01-Foundations/01-Programming/03-Pandas/015-merging-and-joining.png)

Check whether the right-hand key should be unique and enforce it with `validate="many_to_one"`. Use the indicator to count unmatched inputs and reconcile totals before and after. Pandas can match missing join keys to each other, unlike usual SQL equality join behavior. [Pandas merge reference](https://pandas.pydata.org/pandas-docs/stable/generated/pandas.merge.html)

Validate the expected cardinality before trusting the output. Three line items joined to a well-formed customer dimension still produce three rows. When an ID has two dimension records, a merge may duplicate every associated line item. Inspect the key values that failed validation, then resolve their time history or correct the dimension before grouping.


<a id="reshaping"></a>
### 7.6 · Reshaping

![Use melt to turn month columns into one month column and one value column. Use pivot when the output coordinates are unique, or use pivot_table with an intentional aggregation if repeated coordinates occur. Compare grand totals after reshaping.](../../images/curriculum/01-Foundations/01-Programming/03-Pandas/016-reshaping.png)

Use `melt` to turn month columns into one month column and one value column. Use `pivot` when the output coordinates are unique, or use `pivot_table` with an intentional aggregation if repeated coordinates occur. Compare grand totals after reshaping.


<a id="time-series-in-pandas"></a>
## 08 · Time Series in Pandas

![Parse timestamps with a known timezone, sort, and choose how interval endpoints are defined before resampling. Distinguish a missing interval from zero events. Shift or lag features before rolling calculations when the present observation is unavailable at prediction time.](../../images/curriculum/01-Foundations/01-Programming/03-Pandas/017-time-series-in-pandas.png)

Parse timestamps with a known timezone, sort, and choose how interval endpoints are defined before resampling. Distinguish a missing interval from zero events. Shift or lag features before rolling calculations when the present observation is unavailable at prediction time.


<a id="performance-tips"></a>
## 09 · Performance Tips

![Read only necessary columns, use vectorized operations, and profile memory before choosing chunks or another engine. Group totals combine cleanly across chunks, but an exact median generally needs more than the median from each chunk.](../../images/curriculum/01-Foundations/01-Programming/03-Pandas/018-performance-tips.png)

Read only necessary columns, use vectorized operations, and profile memory before choosing chunks or another engine. Group totals combine cleanly across chunks, but an exact median generally needs more than the median from each chunk.


<a id="practical-case"></a>
## 10 · Reconcile customer orders without silently multiplying revenue

![Three bars show correct revenue 120, duplicated revenue 240, and corrected revenue 120.](../../images/curriculum/01-Foundations/01-Programming/03-Pandas/019-practical-case.png)

Two orders for customer A have amounts 80 and 40. The customer table has two rows for A because they moved. Joining on customer_id alone creates four rows and reports 240 instead of 120.

Pick one customer row as of each order or maintain a dimension snapshot with one row per customer. For a snapshot merge, use validate=many_to_one and indicator=True. Compare input and output row counts, then inspect unmatched orders separately.

A left join preserves unmatched orders. If each order still needs a region, assign an explicit Unknown group and report its amount. Verify that summing across regions returns the original order total before publishing.


<a id="pandas-data-manipulation-made-easy"></a>
## 11 · Data Manipulation Made Easy

**⭐ THE #1 DATA SCIENCE TOOL!**
If you work with data, you MUST know Pandas. It's used in 95% of data science jobs!

**Time to Complete:** 2-3 weeks  
**Difficulty:** ⭐⭐⭐ Intermediate  
**Interview Weight:** ⭐⭐⭐⭐⭐ CRITICAL!

---


<a id="pandas-what-is-pandas"></a>
## 12 · WHAT IS PANDAS?

**💙 What is Pandas?**
Pandas is Python's data manipulation library - like Excel but with code, 1000x more powerful!


<a id="pandas-why-pandas"></a>
### 12.1 · Why Pandas?

```
Problem:
- Excel can't handle millions of rows
- CSV files are just text
- Need to automate repetitive tasks
- Complex transformations difficult

Solution: PANDAS!
- Handle millions of rows easily
- Read 50+ file formats
- Automate everything
- Rich operations library
```


<a id="pandas-pandas-vs-alternatives"></a>
### 12.2 · Pandas vs Alternatives

```mermaid
graph TD
    A[Data Tasks] --> B[Excel]
    A --> C[SQL]
    A --> D[Pandas]
    
    B --> E[Good for:<br/>Small data<br/>Manual work<br/>Visual inspection]
    C --> F[Good for:<br/>Database queries<br/>Joins<br/>Aggregations]
    D --> G[Good for:<br/>Data cleaning<br/>Transformations<br/>Analysis<br/>ML prep]
    
    D --> H[BEST: Combines both!]
    
    style D fill:#ffd700
    style H fill:#c8e6c9
```

**💡 Real-World Power**
```
Task: Clean 1 million customer records

Excel: 
- Opens slowly (if at all)
- Manual clicks
- Crashes likely
- Hours of work

Pandas:
- Loads in seconds
- Automated pipeline
- Never crashes
- Minutes of work

This is why data scientists LOVE Pandas!
```

---


<a id="pandas-data-structures"></a>
## 13 · DATA STRUCTURES

**💙 Two Core Structures**


<a id="pandas-series-1d"></a>
### 13.1 · Series (1D)

```
Series = One column of data

Example: Customer ages
0    25
1    30
2    28
3    35
4    22
Name: age, dtype: int64

Like a NumPy array + index labels
```


<a id="pandas-dataframe-2d"></a>
### 13.2 · DataFrame (2D)

```
DataFrame = Table of data (rows × columns)

Example: Customer data
   customer_id  age  city        purchase
0  C001         25   NYC         150.00
1  C002         30   SF          200.00
2  C003         28   Chicago     175.00
3  C004         35   Boston      225.00

Like Excel spreadsheet or SQL table
```


<a id="pandas-visual-comparison"></a>
### 13.3 · Visual Comparison

```mermaid
graph TD
    A[Pandas Data] --> B[Series]
    A --> C[DataFrame]
    
    B --> D[1 dimensional<br/>One column<br/>Like Python list<br/>+ index labels]
    C --> E[2 dimensional<br/>Multiple columns<br/>Like Excel table<br/>+ row/col labels]
    
    C --> F[Made of multiple Series!]
    
    style C fill:#c8e6c9
```


<a id="pandas-dataframe-anatomy"></a>
### 13.4 · DataFrame Anatomy

```
DataFrame Structure:

           Column 1    Column 2    Column 3
         ┌──────────┬──────────┬──────────┐
Index 0  │   Value  │   Value  │   Value  │
Index 1  │   Value  │   Value  │   Value  │
Index 2  │   Value  │   Value  │   Value  │
         └──────────┴──────────┴──────────┘

Components:
- Index: Row labels (left side)
- Columns: Column names (top)
- Values: Actual data (cells)
- dtypes: Data type for each column
```

**💡 Think of it as:**
```
Series = One Excel column
DataFrame = Entire Excel sheet

Each column in DataFrame is a Series!
```

---


<a id="pandas-loading-data"></a>
## 14 · LOADING DATA

**💙 Reading Data from Anywhere**


<a id="pandas-pandas-can-read-50-formats"></a>
### 14.1 · Pandas Can Read 50+ Formats

```mermaid
graph TD
    A[Pandas Read] --> B[Files]
    A --> C[Databases]
    A --> D[Web]
    A --> E[Clipboard]
    
    B --> F[CSV<br/>Excel<br/>JSON<br/>Parquet<br/>HDF5]
    C --> G[SQL<br/>PostgreSQL<br/>MySQL<br/>SQLite]
    D --> H[HTML tables<br/>APIs<br/>URLs]
    E --> I[Copy from Excel<br/>Paste into Pandas!]
    
    style A fill:#bbdefb
```


<a id="pandas-common-read-functions"></a>
### 14.2 · Common Read Functions

**✅ Quick Reference**

```
Format          Function           Common Use
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CSV             read_csv()         90% of the time
Excel           read_excel()       Business data
JSON            read_json()        API responses
SQL             read_sql()         Database queries
HTML            read_html()        Web scraping
Parquet         read_parquet()     Big data (compressed)
Clipboard       read_clipboard()   Copy-paste from Excel
```


<a id="pandas-reading-csv-most-common"></a>
### 14.3 · Reading CSV (Most Common)

```
Basic:
pd.read_csv('data.csv')

With options:
- sep=';'              → Different delimiter
- header=0             → Row 0 is column names
- index_col=0          → Column 0 is index
- usecols=['A', 'B']   → Only read columns A, B
- nrows=1000           → Read first 1000 rows
- parse_dates=['date'] → Convert date column
- na_values=['NA', '?'] → Treat as missing
```


<a id="pandas-writing-data"></a>
### 14.4 · Writing Data

```
Format          Function           Use Case
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CSV             to_csv()           Share with anyone
Excel           to_excel()         Share with business
JSON            to_json()          APIs, web apps
SQL             to_sql()           Database storage
Parquet         to_parquet()       Big data (10x smaller!)
HTML            to_html()          Reports, dashboards
```

**⚠️ Common Loading Mistakes**
```
❌ Not specifying encoding: read_csv('file.csv')
   Gets error on special characters
✅ Specify encoding: read_csv('file.csv', encoding='utf-8')

❌ Loading entire 10GB file into memory
✅ Use chunks: for chunk in read_csv(..., chunksize=10000)

❌ Wrong delimiter: File uses ';' but assumes ','
✅ Check first: read_csv('file.csv', sep=';')
```

---


<a id="pandas-selection-and-indexing"></a>
## 15 · SELECTION AND INDEXING

**💙 Three Ways to Select Data**


<a id="pandas-selection-methods-comparison"></a>
### 15.1 · Selection Methods Comparison

```mermaid
graph TD
    A[Select Data] --> B[Brackets]
    A --> C[.loc]
    A --> D[.iloc]
    
    B --> E[Simple column<br/>df 'column']
    C --> F[Label-based<br/>df.loc 'row', 'col']
    D --> G[Position-based<br/>df.iloc 0, 1]
    
    style C fill:#c8e6c9
    style F fill:#c8e6c9
```


<a id="pandas-visual-guide"></a>
### 15.2 · Visual Guide

```
DataFrame:
       name  age  city
0      Alice  25   NYC
1      Bob    30   SF
2      Carol  28   LA

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SELECT COLUMNS:
df['age'] → Series with ages
df[['name', 'age']] → DataFrame with 2 columns

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SELECT ROWS BY LABEL (.loc):
df.loc[0] → First row (by index label)
df.loc[0:2] → Rows 0 to 2 (INCLUSIVE)
df.loc[0, 'age'] → Single value (row 0, age column)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SELECT ROWS BY POSITION (.iloc):
df.iloc[0] → First row (by position)
df.iloc[0:2] → Rows 0 to 1 (EXCLUSIVE like Python)
df.iloc[0, 1] → Single value (row 0, column 1)
```


<a id="pandas-loc-vs-iloc-decision-tree"></a>
### 15.3 · loc vs .iloc Decision Tree

```mermaid
graph TD
    A[Which to use?] --> B{Know exact<br/>row/column<br/>names?}
    B -->|Yes| C[Use .loc<br/>Label-based]
    B -->|No| D{Know exact<br/>positions?}
    D -->|Yes| E[Use .iloc<br/>Position-based]
    D -->|No| F[Use boolean<br/>condition]
    
    style C fill:#c8e6c9
    style E fill:#c8e6c9
    style F fill:#fff9c4
```


<a id="pandas-selection-patterns"></a>
### 15.4 · Selection Patterns

**✅ Common Patterns**

```
Pattern 1: One column
df['age'] → Series

Pattern 2: Multiple columns
df[['name', 'age', 'city']] → DataFrame

Pattern 3: Rows by condition
df[df['age'] > 25] → Filtered DataFrame

Pattern 4: Specific rows and columns
df.loc[0:5, ['name', 'age']] → First 6 rows, 2 columns

Pattern 5: By position
df.iloc[0:5, 0:2] → First 5 rows, first 2 columns

Pattern 6: Single value
df.loc[0, 'age'] → One number (fastest)
df.at[0, 'age'] → Even faster for single value!
```

**⚠️ Critical Difference**
```
.loc[0:5] → Includes row 5 (INCLUSIVE)
.iloc[0:5] → Excludes row 5 (like Python slicing)

This confuses many beginners!

Rule: 
- .loc thinks like Excel (A1:C5 includes C5)
- .iloc thinks like Python (list[0:5] excludes 5)
```

---


<a id="pandas-transformations"></a>
## 16 · TRANSFORMATIONS

**💙 Apply Functions to Transform Data**


<a id="pandas-transformation-methods"></a>
### 16.1 · Transformation Methods

```mermaid
graph TD
    A[Transform Data] --> B[.apply]
    A --> C[.map]
    A --> D[.applymap]
    A --> E[Vectorized]
    
    B --> F[Row/column-wise<br/>Functions]
    C --> G[Series only<br/>Element-wise]
    D --> H[DataFrame<br/>Element-wise]
    E --> I[Built-in operations<br/>FASTEST!]
    
    style E fill:#c8e6c9
```


<a id="pandas-common-transformations"></a>
### 16.2 · Common Transformations

**✅ Everyday Operations**

```
1. Create new column:
   df['total'] = df['price'] * df['quantity']

2. Conditional column:
   df['category'] = 'High' if age > 30 else 'Low'
   (Use .apply for this)

3. String operations:
   df['name_upper'] = df['name'].str.upper()
   df['first_name'] = df['name'].str.split().str[0]

4. Mathematical:
   df['log_price'] = np.log(df['price'])
   df['price_squared'] = df['price'] ** 2

5. Date operations:
   df['year'] = df['date'].dt.year
   df['month'] = df['date'].dt.month
   df['day_of_week'] = df['date'].dt.dayofweek
```


<a id="pandas-apply-vs-vectorized"></a>
### 16.3 · Apply vs Vectorized

```
Task: Convert temperatures from Celsius to Fahrenheit

❌ SLOW (Loop):
for i in range(len(df)):
    df.loc[i, 'temp_f'] = df.loc[i, 'temp_c'] * 9/5 + 32

🔶 MEDIUM (Apply):
df['temp_f'] = df['temp_c'].apply(lambda x: x * 9/5 + 32)

✅ FAST (Vectorized):
df['temp_f'] = df['temp_c'] * 9/5 + 32

Vectorized is 100x faster!
ALWAYS prefer vectorized when possible.
```


<a id="pandas-speed-comparison"></a>
### 16.4 · Speed Comparison

```mermaid
graph LR
    A[Speed Ranking] --> B[Vectorized]
    A --> C[NumPy functions]
    A --> D[.apply]
    A --> E[Python loop]
    
    B --> F[🚀 FASTEST<br/>1x baseline]
    C --> G[⚡ Very Fast<br/>~2x slower]
    D --> H[🐢 Slow<br/>~100x slower]
    E --> I[🐌 SLOWEST<br/>~1000x slower]
    
    style B fill:#c8e6c9
    style F fill:#c8e6c9
```

**⭐ When to Use Each**
```
Vectorized operations:
- Simple math: df['a'] + df['b']
- Comparisons: df['age'] > 25
- Built-in functions: df.mean(), df.sum()
USE ALWAYS when possible!

.apply():
- Custom logic: Complex if-else
- Functions not vectorizable
- Row-wise operations
USE when vectorization impossible

Python loops:
- NEVER use for data transformation!
- Only for non-Pandas logic
```

---


<a id="pandas-aggregations-and-groupby"></a>
## 17 · AGGREGATIONS AND GROUPBY

**💙 GroupBy: Split-Apply-Combine**


<a id="pandas-groupby-concept"></a>
### 17.1 · GroupBy Concept

```
Original Data:
   name     department  salary
0  Alice    Sales       50000
1  Bob      Sales       60000
2  Carol    Marketing   55000
3  David    Marketing   70000

GroupBy department:
┌─────────────────────────────────┐
│ Sales Group                      │
│  Alice    50000                  │
│  Bob      60000                  │
└─────────────────────────────────┘
┌─────────────────────────────────┐
│ Marketing Group                  │
│  Carol    55000                  │
│  David    70000                  │
└─────────────────────────────────┘

Aggregate (mean salary):
   department  salary
0  Sales       55000
1  Marketing   62500

This is the POWER of GroupBy!
```


<a id="pandas-groupby-workflow"></a>
### 17.2 · GroupBy Workflow

```mermaid
graph LR
    A[1. Split] --> B[2. Apply]
    B --> C[3. Combine]
    
    A --> D[Group by key<br/>department, date, etc]
    B --> E[Aggregate<br/>sum, mean, count, etc]
    C --> F[Combine results<br/>New DataFrame]
    
    style A fill:#e1f5fe
    style B fill:#fff9c4
    style C fill:#c8e6c9
```


<a id="pandas-common-aggregations"></a>
### 17.3 · Common Aggregations

**✅ Essential Aggregations**

```
Single aggregation:
df.groupby('department')['salary'].mean()
→ Average salary by department

Multiple aggregations:
df.groupby('department')['salary'].agg(['mean', 'sum', 'count'])
→ Multiple stats at once

All columns:
df.groupby('department').mean()
→ Mean of all numerical columns

Multiple columns:
df.groupby(['department', 'city'])['salary'].mean()
→ Nested grouping

Custom aggregation:
df.groupby('department')['salary'].agg(
    total='sum',
    average='mean',
    max_salary='max'
)
→ Named aggregations
```


<a id="pandas-aggregation-functions"></a>
### 17.4 · Aggregation Functions

```
Function          What it does           Use case
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
.count()          Count non-null         Data completeness
.sum()            Total                  Revenue, quantity
.mean()           Average                Typical value
.median()         Middle value           Robust average
.std()            Spread                 Variability
.min() / .max()   Range                  Bounds
.first() / .last() Edge values           Time series
.nunique()        Unique count           Distinct customers
.agg()            Custom combo           Multiple at once
```


<a id="pandas-real-world-example"></a>
### 17.5 · Real-World Example

**⭐ Sales Analysis**
```
Question: What is the total sales by region and product?

Data:
   region  product   sales
0  East    A         100
1  East    B         150
2  West    A         200
3  West    B         180

Solution:
df.groupby(['region', 'product'])['sales'].sum()

Result:
region  product  sales
East    A        100
        B        150
West    A        200
        B        180

Now you have a pivot-table-like view!
```

---


<a id="pandas-merging-and-joining"></a>
## 18 · MERGING AND JOINING

**💙 Combining Multiple DataFrames**


<a id="pandas-join-types-visual"></a>
### 18.1 · Join Types Visual

```
Left DataFrame (df1):     Right DataFrame (df2):
   id  name                  id  salary
0  1   Alice              0  1   50000
1  2   Bob                1  2   60000
2  3   Carol              2  4   70000

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

INNER JOIN (only matching):
   id  name   salary
0  1   Alice  50000
1  2   Bob    60000

LEFT JOIN (all from left):
   id  name   salary
0  1   Alice  50000
1  2   Bob    60000
2  3   Carol  NaN

RIGHT JOIN (all from right):
   id  name   salary
0  1   Alice  50000
1  2   Bob    60000
2  4   NaN    70000

OUTER JOIN (all from both):
   id  name   salary
0  1   Alice  50000
1  2   Bob    60000
2  3   Carol  NaN
3  4   NaN    70000
```


<a id="pandas-join-types-decision-tree"></a>
### 18.2 · Join Types Decision Tree

```mermaid
graph TD
    A[Which join?] --> B{Want only<br/>matching rows?}
    B -->|Yes| C[INNER JOIN]
    B -->|No| D{From which<br/>table?}
    D -->|Left| E[LEFT JOIN]
    D -->|Right| F[RIGHT JOIN]
    D -->|Both| G[OUTER JOIN]
    
    C --> H[Most common<br/>Safe choice]
    E --> I[Keep all left<br/>Add right info]
    F --> J[Keep all right<br/>Add left info]
    G --> K[Keep everything<br/>Lots of NaN]
    
    style C fill:#c8e6c9
    style E fill:#fff9c4
```


<a id="pandas-merge-vs-join-vs-concat"></a>
### 18.3 · Merge vs Join vs Concat

```
merge():
- SQL-style joins
- Join on columns
- Most flexible
Use: Combining tables with shared keys

join():
- Join on index
- Simpler syntax
- Less flexible
Use: DataFrames with meaningful index

concat():
- Stack DataFrames
- Vertically (rows) or horizontally (columns)
- No matching needed
Use: Combining similar DataFrames
```


<a id="pandas-common-merge-patterns"></a>
### 18.4 · Common Merge Patterns

**✅ Real-World Scenarios**

```
Pattern 1: Add customer info to orders
orders = [order_id, customer_id, amount]
customers = [customer_id, name, email]

pd.merge(orders, customers, on='customer_id', how='left')
→ Orders with customer details

Pattern 2: Multiple join keys
pd.merge(df1, df2, on=['date', 'product_id'])
→ Match on both date AND product

Pattern 3: Different column names
pd.merge(df1, df2, left_on='cust_id', right_on='customer_id')
→ Join when columns have different names

Pattern 4: Stack same structure
pd.concat([jan_data, feb_data, mar_data])
→ Combine monthly data
```

**⚠️ Merge Mistakes**
```
❌ Duplicate keys:
Multiple rows with same id in both tables
Result: Cartesian product (explosion!)

✅ Check first:
df1['id'].duplicated().any()
df2['id'].duplicated().any()

❌ Wrong join type:
Using inner when you need left
Result: Losing data

✅ Default to LEFT:
Keep all from main table
```

**💡 SQL to Pandas Translation**
```
SQL:
SELECT *
FROM orders o
INNER JOIN customers c
  ON o.customer_id = c.customer_id

Pandas:
pd.merge(orders, customers, 
         on='customer_id', how='inner')

They're identical!
```

---


<a id="pandas-time-series"></a>
## 19 · TIME SERIES

**💙 Working with Dates and Times**


<a id="pandas-date-operations"></a>
### 19.1 · Date Operations

```
Convert to datetime:
df['date'] = pd.to_datetime(df['date'])

Extract components:
df['year'] = df['date'].dt.year
df['month'] = df['date'].dt.month
df['day'] = df['date'].dt.day
df['day_of_week'] = df['date'].dt.dayofweek
df['quarter'] = df['date'].dt.quarter

Date arithmetic:
df['days_since'] = (today - df['date']).dt.days
df['next_week'] = df['date'] + pd.Timedelta(days=7)
```


<a id="pandas-resampling-time-series"></a>
### 19.2 · Resampling Time Series

```mermaid
graph TD
    A[Time Series<br/>Resampling] --> B[Downsample]
    A --> C[Upsample]
    
    B --> D[Daily → Monthly<br/>Aggregate]
    C --> E[Monthly → Daily<br/>Fill/Interpolate]
    
    D --> F[.resample 'M' .mean]
    E --> G[.resample 'D' .ffill]
    
    style A fill:#bbdefb
```


<a id="pandas-common-time-operations"></a>
### 19.3 · Common Time Operations

**✅ Time Series Recipes**

```
1. Set date as index:
   df = df.set_index('date')
   → Now can use time-based slicing

2. Select date range:
   df['2023-01-01':'2023-12-31']
   → All data in 2023

3. Resample to monthly:
   df.resample('M').sum()
   → Monthly totals

4. Rolling window (moving average):
   df['price'].rolling(window=7).mean()
   → 7-day moving average

5. Shift for lag features:
   df['prev_day'] = df['sales'].shift(1)
   → Yesterday's sales

6. Time difference:
   df['days_between'] = (df['end_date'] - df['start_date']).dt.days
```

---
