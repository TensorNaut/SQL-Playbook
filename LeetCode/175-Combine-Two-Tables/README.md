# 175. Combine Two Tables

**Platform:** LeetCode  
**Difficulty:** Easy

## Problem Summary

Retrieve the first name, last name, city, and state for every person. If a person's address doesn't exist, return `NULL` for the address fields.

---

## Concepts Used

- LEFT JOIN
- Table Relationships
- NULL Handling

---

## Approach

Use a `LEFT JOIN` between the `Person` and `Address` tables on `personId` so that every person is included in the result. If a matching address does not exist, the address columns return `NULL`.

---

## Key Takeaway

`LEFT JOIN` returns all rows from the left table and matching rows from the right table. If there is no match, the right-side columns are filled with `NULL`.