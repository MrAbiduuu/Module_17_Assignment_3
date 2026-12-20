
# EventHive — Event Management System

> **Database assignment.** This project demonstrates a PostgreSQL database design for an event management platform. It includes three related tables, an Entity Relationship Diagram (ERD), and four SQL queries.

## Project Overview

EventHive is a PostgreSQL database project for an event management platform.

It stores users, events and ticket bookings. Organizers can create events, while users can book tickets for available events.

The project demonstrates relational database design using primary keys, foreign keys and constraints, along with four core SQL query techniques: joins, existence checks, filtering and grouping.

---

## Design Considerations

- The database has three tables: `users`, `events` and `bookings`.
- One organizer can create multiple events, but each event belongs to one organizer.
- One user can make multiple bookings, and one event can receive multiple bookings.
- A user can book the same event more than once.
- User roles use CHECK constraints with two allowed values: `attendee` and `organizer`.
- Booking statuses use CHECK constraints with two allowed values: `confirmed` and `cancelled`.
- Event titles are not unique because different events can have the same title.
- Ticket prices cannot be negative and support two decimal places.
- Available seats must remain between zero and the event's total capacity.
- A booking stores its original total price. Later changes to an event's ticket price do not affect previous bookings.
- Cancelled bookings remain in the database as booking history but are excluded from confirmed ticket sales and revenue.
- Passwords are stored as hashes, never as plain text.
- Every table has `created_at` and `updated_at` timestamps.
- SQL keywords are written in UPPERCASE, and table aliases are used to keep queries readable.

---

## Database Tables

### Users Table

Stores information about registered users, including attendees and organizers.

Attributes:
- id (Primary Key, auto-generated)
- name (required)
- email (Unique, required)
- password (required, hashed)
- role (`attendee` or `organizer`, default `attendee`)
- created_at, updated_at

---

### Events Table

Stores information about events created by organizers.

Attributes:
- id (Primary Key, auto-generated)
- title (required, not unique)
- description (required)
- category (required)
- date (required, event starting date and time)
- location (required)
- total_seats (greater than 0)
- available_seats (between 0 and total_seats)
- price (0 or more, two decimal places)
- organizer_id (Foreign Key referencing Users)
- created_at, updated_at

---

### Bookings Table

Stores ticket booking records and connects users with events.

Attributes:
- id (Primary Key, auto-generated)
- event_id (Foreign Key referencing Events)
- attendee_id (Foreign Key referencing Users)
- tickets_booked (at least 1)
- total_price (0 or more, fixed at booking time)
- status (`confirmed` or `cancelled`, default `confirmed`)
- created_at, updated_at

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| Users → Events | 1:N | N:1 | One organizer can create multiple events. Each event belongs to one organizer. |
| Users → Bookings | 1:N | N:1 | One user can make multiple bookings. Each booking belongs to one user. |
| Events → Bookings | 1:N | N:1 | One event can receive multiple bookings. Each booking belongs to one event. |
| Users ↔ Events | M:N | M:N | A user can book multiple events, and an event can be booked by multiple users. The bookings table connects them and stores ticket quantity, total price and booking status. |

---

## ERD

[EventHive_Diagram](https://drawsql.app/teams/mr-abiduuu/diagrams/event-hive)

The ERD contains three entities: `users`, `events` and `bookings`, including their attributes, primary keys, foreign keys and relationships.

---

## queries.sql Explanation

All four queries are written in the `queries.sql` file, in order, and each one is labelled with a comment.

### Query 1: INNER JOIN

**Requirement:**

Show every booking with the attendee's name and event title, ordered by booking ID from lowest to highest.

**Explanation:**

The bookings table is joined to users through `attendee_id` and to events through `event_id`, using INNER JOIN.

The query retrieves the booking ID, attendee name, event ID, event title, ticket quantity, original booking total and status.

Cancelled bookings are also included because there is no status filter. The result is sorted by booking ID in ascending order.

---

### Query 2: NOT EXISTS

**Requirement:**

Find events that have never received any booking.

**Explanation:**

For each event, the inner SELECT checks whether any booking record exists with the same event ID.

NOT EXISTS keeps an event only when no matching booking is found.

An event with only cancelled bookings is not included because cancelled bookings still count as booking history.

---

### Query 3: WHERE

**Requirement:**

Find tech events that have at least one available seat and start on or after 1 February 2027 at 09:00 in Dhaka.

**Explanation:**

The query uses three conditions with AND:

- The event category must be `tech`.
- Available seats must be greater than or equal to 1.
- The event date must be on or after `2027-02-01 09:00:00+06`.

The cutoff is fixed and does not depend on the date when the query is executed.

Results are sorted by event starting time, followed by event ID, both in ascending order.

---

### Query 4: GROUP BY and HAVING

**Requirement:**

Find events with more than two confirmed bookings and calculate their total tickets sold and revenue.

**Explanation:**

The query joins events with bookings and uses WHERE to remove cancelled bookings before grouping.

GROUP BY event ID and title creates a separate group for each event, even when multiple events share the same title.

COUNT calculates the number of confirmed booking records, while SUM calculates the total tickets sold and revenue from the original booking totals.

HAVING keeps only events with more than two confirmed bookings.

Finally, results are sorted by revenue in descending order. If two events have the same revenue, the smaller event ID appears first.

---

## Key Features

- Three-table relational database design.
- Primary keys and foreign key relationships.
- User roles and booking statuses with CHECK constraints.
- Event seat capacity and availability validation.
- Original booking price preserved at booking time.
- Cancelled bookings retained as historical records.
- Use of INNER JOIN, NOT EXISTS, WHERE, GROUP BY, HAVING, COUNT and SUM.
- Four SQL queries tested using PostgreSQL sample data (5 users, 7 events and 15 bookings).

---

## Viva Video

**Video submission link:** [Viva_Questions_Answers](https://drive.google.com/drive/folders/1s2sxCJul0pwFf71Ap58fF4OkTreZ13Rc?usp=drive_link)

Paste your Google Drive or YouTube video link here.

Make sure the link is publicly accessible or available to anyone with the link. Your face should remain visible throughout the recording.

---

## Conclusion

EventHive demonstrates how an event management platform can be represented using three related PostgreSQL tables. The database maintains relationships between users, events and bookings while supporting practical queries for booking history, events without booking history, available events and ticket sales reports.
