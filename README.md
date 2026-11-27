# Teradata → Databricks DDL Converter

Paste a Teradata `CREATE TABLE` or `CREATE VIEW` statement, get Databricks DDL back, with a plain-language list of every decision the converter made.

**Try it: https://adarishashank.github.io/Teradata2DDL/**

It is one HTML file with no dependencies. The conversion runs in your browser and the DDL you paste is not sent anywhere.

## What it handles

- **Types.** Teradata numeric, text, binary, date and time types are mapped to Databricks types. `CHAR` and `VARCHAR` become `STRING` by default, or keep their lengths if you choose.
- **Teradata-only clauses.** `CHARACTER SET`, `NOT CASESPECIFIC`, `FORMAT`, `FALLBACK`, journal and map options are dropped. The explanation notes the character-set and case-sensitivity changes.
- **Primary index.** Becomes `CLUSTER BY`, or `PARTITIONED BY` if you prefer.
- **Keys.** `PRIMARY KEY` and `UNIQUE` are emitted as `NOT ENFORCED` constraints, or kept as comments.
- **Object type.** Tables, volatile tables and views are detected. In auto mode it recommends a Delta table and tells you why; you can force Delta, Parquet or a view.
- **Target name.** Set the Unity Catalog `catalog.schema` and, if needed, a new object name.

The output can be copied or downloaded as SQL, and the explanation can be downloaded as well.

## Example

Input:

```sql
CREATE MULTISET TABLE SALES_WORK.SALES_PERF_DELTA ,FALLBACK
     (
      CUSTOMER_KEY BIGINT,
      CUSTOMER_ID VARCHAR(100) CHARACTER SET UNICODE NOT CASESPECIFIC,
      POSTING_DATE DATE FORMAT 'YYYY-MM-DD',
      CAL_MONTH VARCHAR(6) NOT NULL
     )
PRIMARY INDEX (CUSTOMER_KEY);
```

Output:

```sql
CREATE OR REPLACE TABLE SALES_PERF_DELTA (
  CUSTOMER_KEY BIGINT,
  CUSTOMER_ID STRING,
  POSTING_DATE DATE,
  CAL_MONTH STRING NOT NULL
)
USING DELTA
CLUSTER BY (CUSTOMER_KEY)
TBLPROPERTIES ( ... );
```

## Limits

- The parser is pattern-based. It covers common Teradata DDL, not every edge of the grammar, so review the output before running it.
- Teradata `PARTITION BY` expressions are reported but not translated.
- View bodies are passed through as written; Teradata-specific SQL inside them is not rewritten.

## Related

[TD_ADB-Conversion-Tool](https://github.com/adarishashank/TD_ADB-Conversion-Tool) does this in bulk: it reads column metadata for a list of tables directly from Teradata and generates the Databricks DDL for all of them.
