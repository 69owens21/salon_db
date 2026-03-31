# Salon Appointment Scheduler 

An interactive Bash script that uses a PostgreSQL database to manage salon services, customer records, and appointment scheduling. 

This project was built as part of the **freeCodeCamp Relational Database Certification**.

##  Technologies Used
* **Bash Scripting:** For the interactive command-line interface and logic.
* **PostgreSQL:** For managing relational data (Customers, Services, Appointments).
* **Linux Command Line:** For executing scripts and managing file permissions.

##  Features
* **Interactive Menu:** Displays a list of available salon services dynamically from the database.
* **Customer Lookup:** Checks if a customer exists based on their phone number.
* **New Customer Registration:** Automatically prompts new customers for their name and adds them to the database.
* **Appointment Booking:** Links the customer, selected service, and requested time together in an `appointments` table.
* **Data Formatting:** Uses `sed` to cleanly format database outputs by stripping trailing and leading whitespaces.

##  Database Structure
The project uses a PostgreSQL database named `salon` with the following three tables:

1.  **`services`**
    * `service_id` (Primary Key, SERIAL)
    * `name` (VARCHAR)
2.  **`customers`**
    * `customer_id` (Primary Key, SERIAL)
    * `phone` (VARCHAR, UNIQUE)
    * `name` (VARCHAR)
3.  **`appointments`**
    * `appointment_id` (Primary Key, SERIAL)
    * `time` (VARCHAR)
    * `customer_id` (Foreign Key referencing `customers(customer_id)`)
    * `service_id` (Foreign Key referencing `services(service_id)`)

##  How to Run the Project

### 1. Set up the Database
First, log into PostgreSQL and create the database:
```sql
CREATE DATABASE salon;

2. Grant Execution Permissions
Before running the script, ensure it has executable permissions:
Bash

chmod +x salon.sh
3. Run the Script
Execute the script from your terminal:
Bash

./salon.sh
 Lessons Learned
Building this project solidified my understanding of tying Bash scripts to a relational database. It required handling raw SQL queries inside shell variables, managing edge cases (like empty database returns for new users), and using tools like sed to format terminal output for a clean user experience.
