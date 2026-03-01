# SQL Incident Investigation: Filtering & Security Audits
> **Security investigation project completed during the Google Cybersecurity Professional Certificate.**
> *Focus: Using SQL to query databases, investigate suspicious login attempts, and filter employee records.*

---

## 1. Project Description
As a security professional, I was tasked with investigating potential security issues related to login attempts and employee machine updates. ]Using a MariaDB environment, I queried the `log_in_attempts` and `employees` tables to extract critical data needed for incident response and system hardening.

---

## 2. Security Investigations

### Task 1: After-Hours Failed Login Attempts
A potential incident occurred after business hours (after 18:00). I investigated all failed login attempts that took place after this time to identify unauthorized access patterns.

**Query:**
```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00' AND success = 0;

```

I used the `WHERE` clause with the `AND` operator to filter for attempts that were both after 18:00 and unsuccessful (success = 0 or FALSE).

### Task 2: Suspicious Event Investigation (Specific Dates)

A suspicious event was reported on 2022-05-09. I retrieved all login activity for that day and the day before (2022-05-08) to track the attacker's timeline.

**Query:**

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-09' OR login_date = '2022-05-08';

```

The `OR` operator allowed me to capture records from both critical dates for the investigation.

### Task 3: Investigating Traffic Outside Mexico

Security analysis suggested issues originating from countries other than Mexico . I filtered for all login attempts that did NOT originate from Mexico.

**Query:**

```sql
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';

```

I used `NOT` combined with `LIKE 'MEX%'` to exclude results labeled as "MEX" or "MEXICO".

---

## 3. System Maintenance & Compliance

### Task 4: Marketing Department Updates (East Building)

The team needed to perform security updates on Marketing department machines located specifically in the East building.

**Query:**

```sql
SELECT *
FROM employees
WHERE department = 'Marketing' AND office LIKE 'East%';

```

The `LIKE` operator with the `%` wildcard helped identify all offices starting with "East".

### Task 5: Department-Specific Security Patching

A different security update was required specifically for employees in the Sales and Finance departments.

**Query:**

```sql
SELECT *
FROM employees
WHERE department = 'Finance' OR department = 'Sales';

```

I used the `OR` operator to ensure all employees from either department were included in the update list.

### Task 6: Excluding IT for Patching

Finally, an update was needed for all employees except those in the Information Technology department, who had already received the patch.

**Query:**

```sql
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';

```

The `NOT` operator efficiently filtered out the IT department to avoid redundant patching.

---

## 4. Summary

This project demonstrates my ability to use SQL filters (`WHERE`, `AND`, `OR`, `NOT`) and wildcards (`LIKE`) to perform precise security audits and investigations.
