# SQL Interview Questions & Query Laboratory

Welcome to the SQL Interview Questions repository. This guide covers query writing from basic CRUD through joins, window functions, and performance tuning.

Detailed tracks:
- [Basic SQL](./Basic%20SQL/README.md)
- [Intermediate SQL](./Intermediate%20SQL/README.md)
- [Advanced SQL](./Advanced%20SQL/README.md)

## Table of Contents

### 1. Query Foundations
- 1.1 [What is SQL?](#11-what-is-sql)
- 1.2 [What is the difference between DDL, DML, DCL, and TCL?](#12-what-is-the-difference-between-ddl-dml-dcl-and-tcl)
- 1.3 [What is the logical order of a SELECT?](#13-what-is-the-logical-order-of-a-select)
- 1.4 [WHERE vs HAVING](#14-where-vs-having)

### 2. Joins & Set Operations
- 2.1 [What are the main join types?](#21-what-are-the-main-join-types)
- 2.2 [INNER JOIN vs LEFT JOIN](#22-inner-join-vs-left-join)
- 2.3 [UNION vs UNION ALL](#23-union-vs-union-all)
- 2.4 [IN vs EXISTS](#24-in-vs-exists)

### 3. Intermediate Objects
- 3.1 [What is a view?](#31-what-is-a-view)
- 3.2 [Stored procedure vs function](#32-stored-procedure-vs-function)
- 3.3 [What is a CTE?](#33-what-is-a-cte)
- 3.4 [Temp table vs table variable](#34-temp-table-vs-table-variable)

### 4. Advanced Querying
- 4.1 [What are window functions?](#41-what-are-window-functions)
- 4.2 [ROW_NUMBER vs RANK vs DENSE_RANK](#42-row_number-vs-rank-vs-dense_rank)
- 4.3 [What is a recursive CTE?](#43-what-is-a-recursive-cte)
- 4.4 [What are gaps and islands?](#44-what-are-gaps-and-islands)

### 5. Performance
- 5.1 [How do you read an execution plan?](#51-how-do-you-read-an-execution-plan)
- 5.2 [What makes a query SARGable?](#52-what-makes-a-query-sargable)
- 5.3 [Clustered vs non-clustered index in query design](#53-clustered-vs-non-clustered-index-in-query-design)
- 5.4 [How do you prevent SQL injection?](#54-how-do-you-prevent-sql-injection)

---

## 1. Query Foundations

### 1.1 What is SQL?
- Structured Query Language for defining, querying, and changing relational data.
- Declarative: you describe the result, and the optimizer chooses the plan.

### 1.2 What is the difference between DDL, DML, DCL, and TCL?
- **DDL**: `CREATE`, `ALTER`, `DROP`, `TRUNCATE`.
- **DML**: `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`.
- **DCL**: `GRANT`, `REVOKE`.
- **TCL**: `COMMIT`, `ROLLBACK`, `SAVEPOINT`.

### 1.3 What is the logical order of a SELECT?
- `FROM` / `JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `DISTINCT` → `ORDER BY` → `OFFSET/FETCH`.
- This is why a `SELECT` alias is usually unavailable in `WHERE`.

### 1.4 WHERE vs HAVING
- `WHERE` filters rows before grouping.
- `HAVING` filters groups after aggregation.

[Back to Top](#table-of-contents)

---

## 2. Joins & Set Operations

### 2.1 What are the main join types?
- **INNER**: matching rows only.
- **LEFT**: all left rows plus matches.
- **RIGHT**: all right rows plus matches.
- **FULL**: all rows from both sides.
- **CROSS**: cartesian product.
- **SELF**: a table joined to itself.

### 2.2 INNER JOIN vs LEFT JOIN
- Inner join drops unmatched rows.
- Left join keeps unmatched left rows and fills right columns with `NULL`.
- Filter right-table columns in `ON` when you need to preserve unmatched left rows.

### 2.3 UNION vs UNION ALL
- `UNION` removes duplicates and sorts/hashes.
- `UNION ALL` keeps duplicates and is cheaper when duplicates are acceptable.

### 2.4 IN vs EXISTS
- `EXISTS` stops at the first match and handles correlated checks well.
- `NOT IN` fails when the subquery returns `NULL`. Prefer `NOT EXISTS` for anti-joins.

[Back to Top](#table-of-contents)

---

## 3. Intermediate Objects

### 3.1 What is a view?
- A saved query treated as a virtual table.
- Useful for security, reuse, and stable contracts. Indexed/materialized views store results.

### 3.2 Stored procedure vs function
- **Procedure**: can have side effects, multiple result sets, and transaction control.
- **Function**: returns a value and is meant to be used inside expressions. Scalar UDFs can hurt performance if they run per row.

### 3.3 What is a CTE?
- A named result set defined with `WITH` and used by the following statement.
- Improves readability and enables recursion. It is not automatically materialized.

### 3.4 Temp table vs table variable
- **Temp table** (`#t`): statistics, indexes, visible in plans, better for larger sets.
- **Table variable** (`@t`): lighter for small sets, historically weaker cardinality estimates.

[Back to Top](#table-of-contents)

---

## 4. Advanced Querying

### 4.1 What are window functions?
- Compute values across a related set of rows without collapsing them.
- Syntax: `FUNC(...) OVER (PARTITION BY ... ORDER BY ... ROWS/RANGE ...)`.

### 4.2 ROW_NUMBER vs RANK vs DENSE_RANK
- **ROW_NUMBER**: unique sequence, ties get arbitrary order.
- **RANK**: ties share a rank, next rank skips.
- **DENSE_RANK**: ties share a rank, next rank does not skip.

### 4.3 What is a recursive CTE?
- A CTE that references itself to walk hierarchies or graphs.
- Needs an anchor member, a recursive member, and a termination condition. Guard against cycles.

### 4.4 What are gaps and islands?
- Islands are contiguous groups of sequential values. Gaps are missing ranges.
- Typical pattern: `id - ROW_NUMBER()` stays constant inside an island.

[Back to Top](#table-of-contents)

---

## 5. Performance

### 5.1 How do you read an execution plan?
- Look for scans vs seeks, key lookups, expensive sorts/hashes, and estimated vs actual rows.
- Large cardinality mismatches usually mean stale statistics or non-SARGable predicates.

### 5.2 What makes a query SARGable?
- Predicates that let the engine seek an index: direct comparisons on bare columns.
- Functions on columns, leading wildcards (`LIKE '%abc'`), and implicit conversions often force scans.

### 5.3 Clustered vs non-clustered index in query design
- Clustered index defines row order and covers the table.
- Non-clustered index helps selective filters. Add included columns to avoid lookups.

### 5.4 How do you prevent SQL injection?
- Use parameterized queries or `sp_executesql`.
- Never concatenate untrusted input into dynamic SQL.

[Back to Top](#table-of-contents)

---

Personal Project by Abhinav Jha
