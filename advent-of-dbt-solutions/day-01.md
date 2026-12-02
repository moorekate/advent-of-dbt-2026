# Day 01 : The First Toast

[See here for challenge details](https://dbt-labs.github.io/advent-of-dbt/day-01.html)
***

## Pt 1 : How many rows does the orders model have?

### Solution

Use `dbt show` and `--inline` to write a SQL query directly in the terminal. Use `ref` when querying the orders table!

*Tip: make sure to `dbt build` first so that the models materialize as tables, otherwise you'll get an error related to a "missing orders table"*

**command:**

```bash
dbt show --inline "select count(distinct order_id) from {{ ref('orders') }}"
```

**answer:** 15344

---

## Pt 2 : Run a compile with strict static analysis. Which line of models/marts/crumb_report.sql does the error point at?

*Tip: remember to add the `crumb_report.sql` file according to the website directions*

### Solution pt 1:

run `dbt compile` with `--static-analysis strict`

**Notes on Static Analysis in dbt v2:**
- dbt v2 can check your SQL before it runs anything! dbt compares every column a model asks for with the columns it knows exist.
- By default it's relaxed about this. Switch it to strict and it checks everything, and the error names the exact spot in the file.

**Note:** Strict static analysis requires logging into dbt (you'll need a free dbt platform account login, even though it does not require a paid dbt Cloud/platform subscription). If you don't want to bother with logging in (like me), you can run `dbt build` and it'll retutn the line the SQL error is on anyway so you can reference the number that way (cheating a little bit here, hehe).

**answer:** line 14

### Solution pt 2:

Fix the spelling error in the SQL. Then rerun to confirm your fix succeeds.
