# Apply Filters to SQL Queries

## Project Description

In this project I am a security professional at a large organization. Part of my job is to investigate security issues to help keep the system secure. I recently discovered some potential security issues that involve login attempts and employee machines.

My task is to examine the organization's data in their employees and log_in_attempts tables. I will need to use SQL filters to retrieve records from different datasets and investigate the potential security issues.

I will use SQL features to navigate these records and investigate issues.

---

## 1. Retrieve after-hours failed login attempts
*A potential security incident happened after business hours, so I checked for failed logins after 18:00.*

```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00' AND success = 0;
```

I select all of the records from `log_in_attempts` where the time is after 18:00 and the login failed. The > is used to show times after 18:00 and AND is used to ensure that both conditions are true.

---

## 2. Retrieve login attempts on specific dates
*A suspicious event occurred on 2022-05-09, so I reviewed all login attempts on that day and the day before.*

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-09' OR login_date = '2022-05-08';
```

I select all of the records from `log_in_attempts` where the `login_date` is either 2022-05-09 or 2022-05-08. OR is used as only one of the conditions needs to be true for the record to be returned.

---

## 3. Retrieve login attempts outside of Mexico
*The suspicious login activity didn't come from Mexico, so I filtered for attempts from every other country.*

```sql
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';
```

I select all of the records from `log_in_attempts` where the country is not Mexico, using a wildcard search to match both MEX and MEXICO in the `country` column. % is used to wildcard. For example 'No%' would find all records where the searched column could have 'Nope, Not Nothing', all of these records would be returned. NOT excludes any records that match the condition.

---

## 4. Retrieve employees in Marketing
*Marketing machines in the East building needed a security update, so I identified those employees.*

```sql
SELECT *
FROM employees
WHERE department = 'Marketing' AND office LIKE 'East%';
```

I select all records from the `employees` table and filter to show only those in the East building, using a wildcard, whose department is Marketing.

---

## 5. Retrieve employees in Finance or Sales
*A different security update was needed for Sales and Finance machines, so I pulled employees from both departments.*

```sql
SELECT *
FROM employees
WHERE department = 'Sales' OR department = 'Finance';
```

I select all the records from the `employees` table and filter to only those in the Sales or Finance departments.

---

## 6. Retrieve all employees not in IT
*IT had already received an update, so I identified every employee outside IT who still needed it.*

```sql
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';
```

I select all of the records from `employees` table where the department is not 'Information Technology'.

---

## Summary

So in this activity I used numerous techniques from SQL to filter data, such as, AND, OR, NOT, LIKE and the % operator for wildcard searches and > for comparisons. These all helped me gather the correct information I needed and in a fraction of the time it would take to look for manually. These filters helped spot suspicious activity faster. This is ideal in a security analyst role and environment. I have learned a lot in this activity and I am excited to see what the next ones offer.
