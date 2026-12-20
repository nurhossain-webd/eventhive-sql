# EventHive: Database Design & SQL Queries

**Batch 8 | Assignment 3 | PostgreSQL**

## Project Overview

EventHive is an event management and ticket booking database system designed using PostgreSQL. The system manages users, events and ticket bookings while maintaining data integrity, seat availability, booking history and revenue information.

The project focuses on relational database design, entity relationships, database constraints and SQL queries.

## Technologies Used

- PostgreSQL
- Draw.io (diagrams.net)
- SQL
- Git and GitHub
- Visual Studio Code

## Entity Relationship Diagram (ERD)

The database consists of three entities: `users`, `events` and `bookings`.

![EventHive ERD](./EventHive-ERD.drawio.png)

## Database Design

### Users

Stores user account information, including name, unique email, hashed password and role. Users can register as attendees or organizers. Both roles can book tickets, but organizers cannot book their own events.

### Events

Stores event information, including title, description, category, date, location, seating capacity, available seats, ticket price and organizer information.

### Bookings

Stores ticket booking information, including the associated event, attendee, ticket quantity, original booking total and booking status.

## Database Relationships

| Relationship                     | Cardinality        |
| -------------------------------- | ------------------ |
| Users to Events                  | One-to-Many (1:N)  |
| Users to Bookings                | One-to-Many (1:N)  |
| Events to Bookings               | One-to-Many (1:N)  |
| Users to Events through Bookings | Many-to-Many (M:N) |

## Business Rules

- Each user must have a unique email address.
- User roles are limited to attendee and organizer.
- Organizers cannot book their own events.
- Event capacity must be positive.
- Available seats cannot exceed total seating capacity or fall below zero.
- Ticket prices cannot be negative.
- Each booking must contain at least one ticket.
- Booking statuses are limited to confirmed and cancelled.
- Confirmed bookings reduce seat availability.
- Bookings are rejected when insufficient seats are available.
- Cancelled bookings restore reserved seats and remain in booking history.
- Original booking totals remain unchanged when event prices change.
- Cancelled bookings are excluded from ticket sales and revenue.
- All tables have automatically populated creation and update timestamps, with update timestamps refreshed whenever records change.

## SQL Queries

All four SQL queries are available in the [queries.sql](./queries.sql) file.

| Query   | Description                                                                      | SQL Concepts                        |
| ------- | -------------------------------------------------------------------------------- | ----------------------------------- |
| Query 1 | Retrieve complete booking history, including cancelled bookings.                 | INNER JOIN, ORDER BY                |
| Query 2 | Identify events that have never received a booking.                              | NOT EXISTS                          |
| Query 3 | Find available tech events starting on or after the specified Dhaka time cutoff. | WHERE, AND, ORDER BY                |
| Query 4 | Calculate confirmed bookings, ticket sales and revenue for qualifying events.    | WHERE, GROUP BY, HAVING, COUNT, SUM |

## Viva Video

**Video Link:** [Watch Viva Video]https://drive.google.com/drive/folders/1hV6sed_CGdwhaF7Cxq4Iu7RXoqMJSBVN?usp=sharing

The viva covers the following PostgreSQL concepts:

1. Primary keys and their properties.
2. Foreign keys and referential integrity.
3. Differences between WHERE and HAVING.
4. Differences between INNER JOIN and LEFT JOIN.

# eventhive-sql
