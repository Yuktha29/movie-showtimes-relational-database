# Query Performance & Indexing

This document summarizes query optimization using indexing and execution plan
analysis.

## Query 1: Showtimes by Movie
Retrieves all showtimes for a given movie ordered by start time.

Index:
```sql
CREATE INDEX idx_showtimes_movie ON showtimes(movie);

CREATE INDEX idx_travelpaths_user_dist
ON travel_paths(user_loc, distance);

``` Finds theaters within a user’s search radius.```
CREATE INDEX idx_travelpaths_user_dist
ON travel_paths(user_location, distance);

CREATE INDEX idx_pricing_showtime_id
ON pricing(showtime_id);



#  `triggers-and-transactions.md`

```md
# Triggers & Transactions

## Purpose
To ensure data integrity when inserting or updating travel paths, especially
preventing invalid (negative or null) distances.

## Trigger Function
```sql
CREATE OR REPLACE FUNCTION check_valid_distance()
RETURNS TRIGGER AS $$
BEGIN
    IF CAST(NEW.distance AS FLOAT) < 0 THEN
        RAISE EXCEPTION 'Travel distance must be non-negative.';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;


CREATE TRIGGER distance_check_trigger
BEFORE INSERT OR UPDATE ON paths
FOR EACH ROW
EXECUTE FUNCTION check_valid_distance();



