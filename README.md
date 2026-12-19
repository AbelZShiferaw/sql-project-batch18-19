# sql-project-batch18-19

### Capstone Project — DVD Rental Database
**Section 1: DDL and DML (Scenario-Based)**
Scenario 1: A new customer walks into the store to rent a movie. You need to capture all the necessary information.

1. Write the DDL to create a new temporary table called new_customer with appropriate fields (first_name, last_name, email, address_id, active, etc.).
2. Insert a record for the new customer into the new_customer table.
3. Insert the customer into the main customer table based on the record in new_customer.
Simulate a new rental:
Insert a new record into the rental table for this customer, including rental date, inventory_id (assume it’s available), and staff_id.

Insert a corresponding payment record into the payment table for this rental, recording the amount and payment date.
Scenario 2: A new film is released and needs to be added to the system.

Create a temporary table new_film with fields such as title, description, release_year, language_id, rental_duration, rental_rate, length, replacement_cost, and rating.
Insert a record for the new film into new_film table.
Insert the new film into the main film table using the data from new_film.
Add inventory: insert 3 available copies of this new film into the inventory table, assigning them to different store locations.

**Key Notes:**

- Think carefully about foreign keys (e.g., a rental must reference an inventory item and a customer).
- Insert realistic values for things like rental dates and amounts.
- No need for JOINS in this part, only DDL and DML.


**Section 2: DQL — Data Query Language (SELECT, WHERE, Aggregates, GROUP BY, HAVING, ORDER BY, JOINS, Subqueries)**
General Analysis

List the top 10 longest movies along with their length and title.
Find all customers who have rented more than 10 movies.
Get the average rental rate for each movie rating (G, PG, R, etc.).
Find the top 5 cities with the most customers.
Show the total revenue (payment amount) collected by each staff member.
Retrieve the 10 most rented films along with how many times each was rented.
Find the customer who has spent the most in total payments.
List all movies that have never been rented.
JOINs and Subqueries

Show each rental, including customer full name, film title, and rental date.
Display the customers who have rented a film categorized as “Comedy”.
Find the names of staff members who processed rentals in 2006.
Retrieve all customers who rented a film with a rental rate greater than the average rental rate.
List all actors who have appeared in more than 20 films.
:white_check_mark: Notes :

Use meaningful column aliases (AS) where appropriate.
Sort your final results clearly (use ORDER BY) when applicable.
Use HAVING instead of WHERE when filtering groups after aggregation.
Limit results when asked (use LIMIT).
No need for window functions (e.g., ROW_NUMBER, RANK) — stay within basic SQL.