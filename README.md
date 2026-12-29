
# Advanced SQL Queries and Aggregations

**Database:** MySQL  
**Assignment:** Questions 1–4

---

## Question 1: Total Payment Amount for Each Payment Date

Write an SQL query to show the total payment amount for each payment date from the payments table.

```sql
SELECT
    paymentDate,
    SUM(amount) AS total_amount
FROM payments
GROUP BY paymentDate
ORDER BY paymentDate DESC
LIMIT 5;
```

**Explanation:**
- SUM(amount) calculates the total payment amount.
- GROUP BY paymentDate groups payments by date.
- ORDER BY paymentDate DESC sorts dates from newest to oldest.
- LIMIT 5 displays only the five latest payment dates.

---

## Question 2: Average Credit Limit of Each Customer

Write an SQL query to find the average credit limit of each customer from the customers table.

```sql
SELECT
    customerName,
    country,
    AVG(creditLimit) AS average_credit_limit
FROM customers
GROUP BY customerName, country;
```

**Explanation:**
- AVG(creditLimit) calculates the average credit limit.
- GROUP BY customerName, country groups the results by customer name and country.

---

## Question 3: Total Price of Products Ordered

Write an SQL query to find the total price of products ordered from the orderdetails table.

```sql
SELECT
    productCode,
    quantityOrdered,
    SUM(quantityOrdered * priceEach) AS total_price
FROM orderdetails
GROUP BY productCode, quantityOrdered;
```

**Explanation:**
- productCode identifies each product.
- quantityOrdered displays the quantity ordered.
- quantityOrdered * priceEach calculates the total value of each order-detail record.
- SUM() calculates the total price for each product and quantity combination.

---

## Question 4: Highest Payment Amount for Each Check Number

Write an SQL query to find the highest payment amount for each check number from the payments table.

```sql
SELECT
    checkNumber,
    MAX(amount) AS highest_amount
FROM payments
GROUP BY checkNumber;
```

**Explanation:**
- MAX(amount) identifies the highest payment amount.
- GROUP BY checkNumber groups payments according to their check numbers.

---

## Conclusion

In this assignment, I practiced using SQL aggregate functions and grouping techniques.

The SQL functions and clauses covered include:

1. SUM() – Calculates the total value.
2. AVG() – Calculates the average value.
3. MAX() – Finds the highest value.
4. GROUP BY – Groups records with similar values.
5. ORDER BY – Sorts query results.
6. LIMIT – Restricts the number of returned records.

These SQL techniques help me retrieve, organize, and analyze information efficiently in a database.
