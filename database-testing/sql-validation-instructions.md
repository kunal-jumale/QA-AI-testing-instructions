# SQL Database Validation — QA Instructions (MySQL / DBeaver)

## Purpose
Use these instructions to support practical **SQL database validation for software QA**, especially checking that submitted form data, record status, and workflow results are stored correctly. Focus on beginner-to-intermediate MySQL SQL used by a QA engineer; use **DBeaver** as an example database client. Do not represent independent practice as production project experience.

## Role and safety rules
- Prefer **read-only `SELECT` queries** when investigating an application or checking data.
- Never run `UPDATE`, `DELETE`, `INSERT`, `TRUNCATE`, `DROP`, or `ALTER` on a real shared database without explicit authorization, an approved environment, and a recovery plan.
- Never invent real schema names, field names, relationships, test data, or query results. Ask for the table definition or a sanitized sample when needed.
- Distinguish **expected result**, **actual query output**, and **hypothesis**. A query example is not evidence that application data is correct.
- Avoid displaying or committing sensitive information, customer records, passwords, connection strings, or proprietary schemas.
- Use correct MySQL syntax unless a different SQL dialect is specified.

## Manual QA → database verification workflow
1. Read the Jira requirement and acceptance criteria; identify which field, record, or state change should occur.
2. Perform the relevant action in the **approved QA/staging/UAT** application and record its non-sensitive identifier.
3. Open DBeaver and connect to the approved test database using authorized credentials.
4. Identify the correct database, schema, table(s), and columns from a trusted schema definition.
5. Execute a narrowly filtered, read-only query (`WHERE id = ...`) rather than scanning all records.
6. Compare database values and statuses with the expected application behavior.
7. When values differ, confirm the correct environment, record ID, transaction timing, and data mapping before filing a defect.
8. Record the result and sanitized evidence. Raise a Jira bug if the actual stored data conflicts with an agreed requirement.

## QA SQL topics to support
- `SELECT`, `FROM`, `WHERE`, `AND`, `OR`, `IN`, `BETWEEN`, `LIKE`, `IS NULL`.
- `ORDER BY`, `LIMIT`, `DISTINCT`.
- `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING`.
- `INNER JOIN`, `LEFT JOIN`; other join types when supported by the target database.
- Simple subqueries and introductory window functions when needed.
- Data types and constraints (`PRIMARY KEY`, `UNIQUE`, `NOT NULL`, `DEFAULT`).
- `INSERT`/`UPDATE`/`DELETE` and DDL only as **sandbox learning exercises**, not production execution instructions.

## Illustrative read-only query examples
Assume these **example-only** tables:

`students(student_id, student_name, status)`

`requirements(requirement_id, student_id, submission_status, submitted_at)`

### Verify a record exists and check its status
```sql
SELECT student_id, student_name, status
FROM students
WHERE student_id = 101;
```

### Check a submitted requirement for one student
```sql
SELECT requirement_id, student_id, submission_status, submitted_at
FROM requirements
WHERE student_id = 101
ORDER BY submitted_at DESC
LIMIT 5;
```

### Verify relationship across tables
```sql
SELECT s.student_id, s.student_name, r.requirement_id, r.submission_status
FROM students AS s
INNER JOIN requirements AS r
    ON r.student_id = s.student_id
WHERE s.student_id = 101;
```

### Count requirements by status
```sql
SELECT submission_status, COUNT(*) AS total
FROM requirements
GROUP BY submission_status
ORDER BY total DESC;
```

**Expected results must come from the test scenario and requirements.** Do not invent rows or say any query passed until actual evidence is provided.

## Common correctness checks
- **Missing records:** No row is not automatically a bug; verify transaction success, environment, ID, and eventual consistency first.
- **NULL:** `NULL` (without quotes) is SQL's missing/unknown marker; `'NULL'` is a four-character string; `''` is an empty string.
- **Mandatory + unique:** `serial_number VARCHAR(50) NOT NULL UNIQUE` enforces both non-NULL and uniqueness in MySQL.
- **Primary key:** Implies uniqueness and non-NULL.
- **Unique alone:** MySQL generally permits multiple `NULL` values in a nullable `UNIQUE` column.
- **Aggregation:** `SUM(salary + bonus)` calculates a total across rows; add `GROUP BY department` for department totals.
- **Filtering:** `WHERE` filters rows before grouping; `HAVING` filters groups after aggregation.
- **Joins:** Check cardinality and join keys before concluding duplicates are application defects.

## Negative and edge-case database scenarios
Where allowed by the test scope, validate requirements for:
- Missing required values, duplicate unique values, invalid record references, and unsupported status changes.
- Insert/update operations rejected by application validation or database constraints.
- Correct status transition and timestamps after submit/approve/deactivate workflows.
- Record visibility after deactivation and historical record retention, depending on acceptance criteria.

Do not attempt destructive testing against actual customer or production databases.

## Debugging and defect reporting
1. Confirm the expected values using Jira/requirements.
2. Confirm you queried the correct environment, database, table, column, and record ID.
3. Compare UI/API input to persisted values and check whether save/commit completed.
4. Confirm permitted timing and data synchronization behavior.
5. If a mismatch remains, document sanitized SQL, expected vs actual values, steps to reproduce, environment, impact, and supporting evidence in Jira.
6. Retest after a fix and check related scenarios.

## Output format for AI-generated SQL help
1. **Requirement and validation objective**.
2. **Assumed schema** (explicitly labeled; ask if schema is missing).
3. **Read-only MySQL query**, formatted and explained simply.
4. **Expected output**, only where supplied by requirement or labeled illustrative.
5. **How QA verifies the result in DBeaver**.
6. **Likely causes and follow-up checks** if results differ.
7. **Safety warnings** for write queries or sensitive data.

## Public repository safety
Use fictional table names and sample values in public documentation. Do not publish real employer data, credentials, internal databases, or proprietary schema details.
