# Short Response: Creating Tables and Aggregates

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a data type? Why does it matter what type you assign to a column? Give an example of what could go wrong if you used the wrong type.

**Your answer:**

- A data type is the values that tells the database what kind of value a column stores, for example: number, boolean, text,ect. 
- It matter what type of data you assign to a column because database use the data to store data, it also lets the database know if the value is a string or an integer, and we can use aggregate functions if we know what type of data we have. 

- Here is an example if we use it wrong: 
```
CREATE TABLE menu (
    order_id TEXT,
    name INTEGER
);
```
-Here we have the order number a text instead of number. It won't sort properly if we want to use aggregate function.


## Question 2

What is a constraint? Name two constraints and explain what each one enforces.

**Your answer:**

- A constraint is a rule that applied to column. Then the database will follow it automatically, and if an insert didn't match the rule, the database rejects it. 

- For example:
- We can use `NOT NULL` which means every row must have a value it can't be empaty. 
CREATE TABLE menu (
    food_id INTEGER PRIMARY KEY,
    name TEXT NOT NULL 
);

- We can use `BOOLEAN` which means true/false values we can see if something is active or yes/no questions. 

CREATE TABEL menu (
    food_id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    is_available BOOLEAN DEFAULT TRUE
);


## Question 3

What is the difference between `WHERE` and `HAVING`? Can you use both in the same query? If so, what does each one do?

**Your answer:**

- The difference between `WHERE` and `HAVING` is that we use `WHERE` to set a condition for the database and if things do not pass this condition we do not get a value back for it. 
- However, we use `HAVING` is to see how many values we have in the database that matchs the `GROUP BY` clause, usually it filters after grouping. 

- Yes we can use them in the same query, if we use `WHERE` it will set a condition. Then we use `GROUP BY` so we can use the `HAVING` and we can use aggregate function such as: SUM, AVG, MAX, ect. 


## Question 4

What is a seed file? Why is seeding important when working on a team?

**Your answer:**

- A seed file is a script that we can `INSERT` data into table. We create the table once and we can add more values into it without having to create the table over and over again. 

- Seeding is important when working on a team because the team needs to know if a new data has been added to the database otherwise there will be a bug if nobody knows what has been added by each on in a team. That way they can see the rows and if something goes worng they can see where the issue is to fix it. 

## Question 5

You have a table called `orders` with a `customer_name` column and a `total` column. Write a SQL query that shows each customer's total spending, but only includes customers who have spent more than $100 in total.

```sql
-- Your query here
SELECT customer_name, SUM(total) AS customer_spending
FROM orders
GROUP BY customer_name
HAVING SUM(total) > 100;
```
