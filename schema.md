# Database Schema

## Users
Stores user preferences and location data.

- UserID (PK, int)
- Age (int, FK → PersonType.Age, nullable)
- SearchRadius (int, meters)
- Location (string, coordinates)

## Theaters
Represents movie theaters in New York and nearby regions.

- TheaterName (PK, string)
- PhoneNumber (string)
- Email (string)
- OSM_ID (string)
- Coordinates (string)

## Movies
Stores information for all movies that have ever appeared in the system.
Movies are never deleted to preserve referential integrity.

- Title (PK, string)
- Runtime (int)
- RottenTomatoesRating (int)
- AgeRating (string)
- IMDbLink (string)
- IMDbID (string)

## Showtimes
Represents individual movie showings.

- TheaterName (PK, FK → Theaters.TheaterName)
- MovieTitle (PK, FK → Movies.Title)
- StartTime (PK, time)
- ScreenNumber (int)
- ShowtimeID (int, FK → Pricing.ShowtimeID)

## Pricing
Stores ticket pricing per showtime.

- ShowtimeID (PK)
- SeatType (PK)
- PersonType (PK)
- Price (float)

## TravelPaths
Stores computed travel paths between users and theaters.

- UserLocation (PK)
- TheaterLocation (PK)
- TravelPath (string)
- Distance (float, meters)
- Time (int, minutes)

## CastMembers
Maps actors to movies.

- Name (PK)
- Role (PK)
- MovieID (PK)
- MovieTitle (string)

## Bookings
Tracks ticket availability.

- ShowtimeID (PK)
- TicketsRemaining (int)
- Age (int)
- Price (float)

## TheaterAmenities
Accessibility features per theater.

- TheaterName (PK)
- IsHearingAccessible (bool)
- IsWheelchairAccessible (bool)

## PersonType
Defines pricing categories.

- Age (PK)
- PersonType (string)
