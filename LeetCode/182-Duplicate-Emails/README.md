# 182. Duplicate-Email

**Platform:** LeetCode  
**Difficulty:** Easy

## Problem Summary
Find all duplicate email addresses from the `Person` table, returning each duplicate email exactly once.

## Concepts Used
- SQL `GROUP BY`
- `HAVING` clause
- Aggregate functions

## Approach
1. Group rows by the `Email` column.
2. Use `HAVING COUNT(*) > 1` to filter emails appearing more than once.
3. Select the email values from the filtered groups.

## Key Takeaway
Use aggregation with `GROUP BY` and `HAVING` to identify duplicate records in SQL.