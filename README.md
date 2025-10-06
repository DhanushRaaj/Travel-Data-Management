# Travel Data Management (SQL Practice Project)

## 📘 Overview

This project demonstrates **data management and SQL querying** skills using a simulated **Travel Database**.
It focuses on creating, modifying, and querying relational data to extract meaningful insights related to buses, passengers, schedules, bookings, and destinations.

## 🧩 Database Structure

The project includes five main tables:

* **Bus** – Bus details (`bid`, `bdriver`, `bloc`, `bcap`)
* **Passenger** – Passenger info linked to buses (`pid`, `fname`, `lname`, `page`, `psex`, `bid`)
* **Schedule** – Bus schedule details (`sid`, `bid`, `sdate`, `stime`)
* **Place** – Travel destinations and coordinates (`plid`, `sid`, `name`, `location`, `latitude`, `longitude`)
* **Booking** – Passenger bookings (`boid`, `pid`, `bid`, `sid`, `plid`, `bodate`)

## ⚙️ Key SQL Operations

* **Table Creation & Relationships**: `CREATE TABLE`, `PRIMARY KEY`, `FOREIGN KEY`
* **Data Manipulation**: `INSERT`, `UPDATE`, `DELETE`, `ALTER`, `RENAME`, `DROP`
* **Querying Data**: `SELECT`, `JOIN`, `WHERE`, `GROUP BY`, `ORDER BY`
* **Aggregate & String Functions**: `COUNT`, `AVG`, `MAX`, `MIN`, `ROUND`, `SUBSTR`, `REPLACE`
* **Date Functions**: `ADD_MONTHS`, `LAST_DAY`, `NEXT_DAY`, `TO_DATE`
* **Views & Derived Tables**: `CREATE TABLE AS SELECT` for filtered or computed subsets

## 🧠 Example Queries

* Passengers above 18 years:

  ```sql
  SELECT fname, lname FROM Passenger WHERE page > 18;
  ```
* Total male and female passengers:

  ```sql
  SELECT COUNT(CASE WHEN psex='M' THEN 1 END) AS male,
         COUNT(CASE WHEN psex='F' THEN 1 END) AS female,
         COUNT(*) AS total
  FROM Passenger;
  ```
* Bus drivers scheduled before June 4, 2021:

  ```sql
  SELECT bdriver FROM Bus
  JOIN Schedule ON Bus.bid = Schedule.bid
  WHERE sdate <= '04-JUNE-2021';
  ```

## 🎯 Learning Focus

* Practicing **SQL schema design** and **referential integrity**
* Using **joins and subqueries** for real-world data analysis
* Exploring **data transformation** with SQL functions
* Demonstrating proficiency in **database maintenance and reporting**

## 🗂️ Environment

* SQL Platform: Oracle / any SQL-compliant RDBMS
* Language: Standard SQL with Oracle-style syntax (`varchar2`, `number`, etc.)

See [Report.pdf](Report.pdf) for more details
