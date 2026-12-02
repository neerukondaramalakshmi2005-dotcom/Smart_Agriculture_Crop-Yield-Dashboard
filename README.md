# Food Waste Redistribution System

A MySQL-based data analytics project that explores how surplus food can
be recorded, stored, and redistributed from donors through collection
centers to recipients. The project uses a relational database, an
Entity--Relationship (ER) diagram, and SQL queries to analyze donations,
stock, distribution, volunteer staffing, and expiry risk.

## Project Overview

Food businesses and organizations may have edible surplus food while
charities and community groups need supplies. This project models the
data needed to track food donations and distributions and uses SQL
analysis to highlight operational patterns and improvement
opportunities.

### Objectives

-   Organize donor, food item, collection center, volunteer, recipient,
    donation, and distribution data.
-   Record donation and distribution quantities and dates.
-   Analyze donor contributions and food-item quantities.
-   Review collection-center capacity and volunteer staffing.
-   Identify food items that have not been distributed and items
    approaching expiry.
-   Practice SQL querying, joins, aggregations, views, and stored
    procedures.

## Technology Stack

-   **Database:** MySQL
-   **Language:** SQL
-   **Database concepts:** DDL, DML, DQL, primary keys, foreign keys,
    constraints, joins, aggregate functions, subqueries, views, and
    stored procedures
-   **Documentation and design:** PowerPoint project presentation and ER
    diagram

## Database Schema

The database is named `food_waste_redistribution` and contains eight
tables:

  -----------------------------------------------------------------------
  Table                               Purpose
  ----------------------------------- -----------------------------------
  `DONORS`                            Stores donor details and donor type

  `COLLECTION_CENTERS`                Stores center names, locations, and
                                      capacities

  `FOOD_ITEMS`                        Stores food names, categories,
                                      quantities, expiry dates, status,
                                      and center references

  `DONATIONS`                         Records donors' food donations,
                                      quantities, and dates

  `VOLUNTEERS`                        Stores volunteer details and
                                      assigned collection centers

  `RECIPIENTS`                        Stores recipient organization
                                      details and addresses

  `DISTRIBUTIONS`                     Records distribution dates,
                                      recipients, centers, and status

  `DISTRIBUTION_DETAILS`              Records food items and quantities
                                      included in each distribution
  -----------------------------------------------------------------------

Primary keys uniquely identify records, while foreign keys connect
related tables.

## Files in This Repository

Suggested repository layout:

``` text
Food-Waste-Redistribution-System/
├── README.md
├── SQL_Queries.txt
├── ER_Diagram.png
└── Food_Waste_Redistribution_Analytics.pptx
```

-   **`SQL_Queries.txt`** --- database creation, table definitions,
    sample data, analytical queries, a reporting view, and stored
    procedures.
-   **`ER_Diagram.png`** --- visual representation of the entities,
    attributes, relationships, and cardinalities.
-   **`Food_Waste_Redistribution_Analytics.pptx`** --- project overview,
    analytical findings, methodology, limitations, and future
    improvements.

Rename the uploaded files to match the names above if you want to use
this exact layout.

## SQL Analysis Included

The SQL work demonstrates:

-   Listing donors, recipients, food items, and collection centers.
-   Calculating total, average, maximum, and minimum donation
    quantities.
-   Summarizing donations by donor and food item.
-   Joining donors with donations and recipients with distribution
    records.
-   Calculating distributed quantities by food item and recipient.
-   Counting volunteers at each collection center.
-   Using `GROUP BY`, `HAVING`, `ORDER BY`, and `LIMIT`.
-   Using a subquery to compare donations against the average.
-   Creating a `food_distribution_summary` view.
-   Using stored procedures to retrieve food-related information.

## Sample Findings

Based on the sample data included with the project:

-   **1,250 units** are recorded as donated.
-   **360 units** are recorded as distributed.
-   The distribution-to-donation ratio is approximately **28.8%** (360 ÷
    1,250).
-   Rice is the highest donated food item in the sample, with **500
    units**.
-   The sample includes **5 donors**, **5 recipients**, **4 collection
    centers**, and **8 volunteers**.
-   The SQL analysis identifies Milk as a food item with no distribution
    detail record in the sample data.

These figures describe the project's sample dataset and should not be
interpreted as real-world operating statistics.

## How to Run

1.  Install MySQL Server and a MySQL client.
2.  Download or clone this repository.
3.  Open the SQL file in your MySQL client.
4.  Review the script before executing it. The script includes
    `DROP DATABASE IF EXISTS food_waste_redistribution`, which deletes
    an existing database with that name before recreating it.
5.  Execute the SQL script to create the database, tables, sample data,
    and analytical objects.
6.  Run the SELECT queries to inspect the results.

> **Important:** Back up any existing database with the same name before
> running the script, because the setup script drops and recreates it.

## Current Limitations

The project presentation identifies several areas for improvement:

-   Automatically reduce food stock when distributions are recorded.
-   Add automatic expiry alerts.
-   Allow recipients to submit requests and match requests with
    available food.
-   Record pickups and food-safety checks.
-   Strengthen data integrity with additional constraints and indexes.
-   Add role-based permissions and an audit log.

## Future Enhancements

-   Add database triggers or transactions to keep stock quantities
    synchronized.
-   Create scheduled expiry alerts and additional request, pickup,
    verification, and expiry tables.
-   Build a web or mobile application with a REST API.
-   Add SMS or WhatsApp notifications and dashboards using Power BI or
    Tableau.
-   Explore pickup-route optimization, demand forecasting, QR-code
    verification, and multi-city deployment.

## Learning Outcomes

This project provides practical experience with relational database
design, ER modeling, SQL data manipulation, analytical queries, joins,
aggregation, views, and stored procedures. It also demonstrates how
database analysis can support better food redistribution planning.

## Author

**Your Name**\
Add your name, course, institution, and project links here if you want
to personalize this repository.
"# Smart_Agriculture_Crop-Yield-Dashboard" 
