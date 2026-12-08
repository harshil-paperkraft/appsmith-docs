---
description: "Write and execute SQL queries in Appsmith to interact with connected databases. Bind dynamic data and invoke stored procedures."
type: "how-to"
---

---
title: Execute SQL queries
description: Write and execute SQL queries in Appsmith to interact with connected databases. Bind dynamic data and invoke stored procedures.
type: how-to
---

# Execute SQL queries

This guide shows you how to write and execute SQL queries in Appsmith.

## Before you begin

- You must have a connected database datasource.
- <!-- TODO(owner): required role to create and run queries -->

## Create and run a query

To execute an SQL query, follow these steps:

1. Create a new database query by choosing a datasource. <!-- TODO(owner): exact UI steps and labels to create a query -->
2. Write your SQL query in the editor.
3. Run the query. <!-- TODO(owner): exact label for the run button -->

## Bind dynamic data

To bind dynamic data in your query, follow these steps:

1. Enclose the dynamic parts in double curly braces `{{ }}`.

   ```sql
SELECT * FROM users WHERE id = {{ Input1.text }};
```

## Turn off prepared statements

By default, prepared statements are turned on. If you use dynamic table names, column names, keywords (like limit or offset), where clauses, arrays with IN clauses (`= ANY` for Postgres), or mustache bindings in commented code (`--{{ Input1.text }}`), you must turn them off.

To turn off prepared statements, follow these steps:

1. Open your SQL query.
2. Click the **Settings** tab.
3. Turn off **Use Prepared Statement**.

## Invoke a stored procedure

To invoke a stored procedure, follow these steps:

1. Use the `CALL` statement in your query. For example, to call a stored procedure named `get_user`:

   ```sql
CALL get_user({{ Input1.text }});
SELECT 1+1;
```

2. Add an empty `SELECT` statement to the end of the query.

The empty `SELECT` statement makes the return values accessible in Appsmith.

## Verify

<!-- TODO(owner): What you should see after executing a query -->

If it does not work:

- <!-- TODO(owner): Troubleshooting steps -->

## Next steps

- [Prepared statements](how-to-use-prepared-statements.md): how prepared statements protect against SQL injection.
- [Parameterised queries](dynamic-queries.md): how to pass runtime parameters.
- [Stored procedures](returning-data-from-a-stored-procedure.md): how to return data from stored procedures.
