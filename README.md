# Reliable Movie Showtime Finder (Relational Database Project)

## Overview
This project designs and evaluates a relational database system for managing
dynamic movie showtimes, theater information, pricing, accessibility features,
and user travel paths. The system focuses on handling frequently changing data
while maintaining integrity, scalability, and query performance.

The project integrates real-world data sources and emphasizes database design,
normalization, indexing, transactions, and triggers rather than application UI
or deployment.

## Problem Addressed
Finding accurate movie showtimes near a user’s location is challenging due to:
- Constantly changing showtimes
- Errors and corrections in movie listings
- Location-based constraints and travel distance
- Accessibility requirements

Static tools such as spreadsheets cannot reliably manage these relationships or
support scalable querying under frequent updates.

## Data Sources
- IMDb showtime data (scraped using a modified open-source scraper)
- OpenStreetMap (Overpass API) for theater geolocation
- User-provided location and search radius

## Key Design Decisions
- Used stable identifiers (IMDb IDs) to avoid inconsistencies caused by movie
  title typos or edits
- Normalized schema (BCNF) to eliminate redundancy
- Separated pricing logic using a PersonType table
- Stored travel paths with validation to prevent invalid distances

## Technical Highlights
- Fully normalized relational schema
- Triggers and transactions to enforce data integrity
- Indexed queries achieving up to **12× performance improvements**
- Location-aware and accessibility-aware querying
- Query plan analysis using `EXPLAIN ANALYZE`

## Tools & Technologies
PostgreSQL, SQL, Python, OpenStreetMap (Overpass API), IMDb data

# Reliable Movie Showtime Finder — Relational Database Project

This repository contains the project documentation for a relational database
system designed to manage dynamic movie showtimes, theater data, pricing,
accessibility features, and user travel paths.

 **Full project documentation:**  
[Movie_Showtime_Finder.pdf](./Movie_Showtime_Finder.pdf)

## Highlights
- Normalized relational schema (BCNF)
- SQL query optimization with indexing (up to 12× improvement)
- Triggers and transactions for data integrity
- Location-aware and accessibility-aware querying
- Looker Studio analytics dashboard

This project focuses on database design, SQL performance, and data analysis
rather than application development.

## Project Context & Contributions

This project was completed as a **group-based academic project** focused on
relational database design, SQL optimization, and data analysis.

**My contributions included:**
- Designing the **E/R diagram** and overall relational schema
- Defining table structures, primary keys, and foreign key relationships
- Writing and analyzing **SQL queries** and indexing strategies
- Performing **query performance analysis** using `EXPLAIN ANALYZE`
- Designing and documenting **transactions and triggers** to enforce data integrity

Other team members contributed to data collection, stored procedures, and
dashboard visualization. All contributions are documented transparently.
