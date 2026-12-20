# EventHive — Event Management & Ticket Booking System

## Project Overview
EventHive is a PostgreSQL database project for managing community events and ticket bookings.  
It stores users (attendees and organizers), events, and bookings, and answers practical questions such as which events have never received a booking, which tech events still have available seats, and how much revenue each popular event has earned.

The project demonstrates relational database design (primary keys, foreign keys, constraints) together with the four core SQL query types: joins, existence checks, filtering, and grouping.

---

## Design Considerations
- The database has three tables: `users`, `events`, and `bookings`.
- One user can book the same event more than once, and one event can be booked by many users.
- Both `attendee` and `organizer` roles can book tickets, though an organizer can only book tickets for events run by someone else.
- Roles and booking statuses use `CHECK` constraints, making allowed values easy to update later.
- A booking stores `total_price` as it was at the time of booking (`tickets_booked * price`). Later changes to an event's ticket price do not affect earlier bookings.
- The number of `available_seats` for an event always stays between `0` and `total_seats`, inclusive.
- Passwords are stored as hashes, never as plain text.
- Every table has `created_at` and `updated_at` timestamps that populate automatically.

---

## Database Tables

### Users Table (`users`)
Stores the people who use EventHive (both attendees and organizers).

Attributes:
- `id` (Primary Key, auto-generated `INT GENERATED ALWAYS AS IDENTITY`)
- `name` (required)
- `email` (Unique, required)
- `password` (required, hashed)
- `role` (`attendee` or `organizer`, default `attendee`)
- `created_at`, `updated_at`

---

### Events Table (`events`)
Stores the events hosted on EventHive.

Attributes:
- `id` (Primary Key, auto-generated `INT GENERATED ALWAYS AS IDENTITY`)
- `title` (required, not unique because different events can share a title)
- `description` (required)
- `category` (required)
- `date` (required, `TIMESTAMPTZ` for date and time)
- `location` (required)
- `total_seats` (greater than `0`)
- `available_seats` (between `0` and `total_seats`, inclusive)
- `price` (`0` or more, two decimal places)
- `organizer_id` (Foreign Key referencing `users.id`)
- `created_at`, `updated_at`

---

### Bookings Table (`bookings`)
Stores every ticket booking made by a user for an event. It links `users` and `events`.

Attributes:
- `id` (Primary Key, auto-generated `INT GENERATED ALWAYS AS IDENTITY`)
- `event_id` (Foreign Key referencing `events.id`)
- `attendee_id` (Foreign Key referencing `users.id`)
- `tickets_booked` (at least `1`)
- `total_price` (`0` or more, fixed at booking time)
- `status` (`confirmed` or `cancelled`, default `confirmed`)
- `created_at`, `updated_at`

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User → Events | 1:N | N:1 | An organizer can run zero or more events. Each event has one organizer. |
| User → Bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings | 1:N | N:1 | An event can have zero or more bookings. Each booking is for one event. |
| Users ↔ Events | M:N | M:N | A user can attend many events and an event can have many attendees. The `bookings` table sits in the middle and holds extra data such as `tickets_booked`, `total_price`, and `status`. |

---

## ERD
- Local diagram file: [eventHive.drawio](https://app.diagrams.net/?title=eventHive.drawio&dark=auto#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1v08jW14E912YCAec4Pq68uVi2njlq6G0%26export%3Ddownload)

---

## queries.sql Explanation

All four queries are written in `queries.sql`, in order, and each one is labelled with a comment.

---

### Query 1: `INNER JOIN` — Booking history 
Return the booking ID, attendee's name, event ID, event title, ticket quantity, original booking total, and status for every booking, including cancelled bookings, ordered by booking ID from lowest to highest.

---

### Query 2: `NOT EXISTS` — Events with no booking history 
Find events that have never received a booking (an event with only cancelled bookings still has booking history). Return `event_id`, `title`, and `category` in ascending event ID order.

---

### Query 3: `WHERE`, `AND`, `ORDER BY` — Available tech events 
Find events in the `tech` category that have at least one available seat and start on or after `2027-02-01 09:00:00+06`. Sort by start time, then event ID, both ascending.

---

### Query 4: `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, `SUM` — Ticket sales and revenue
Report only events with more than two confirmed bookings, showing `event_id`, `title`, `confirmed_bookings`, `tickets_sold`, and `revenue` from confirmed bookings. Keep events with the same title separate, and order by highest revenue first, then smallest event ID.

## Key Features
- Clean three-table design (`users`, `events`, `bookings`) with proper keys and constraints
- Ticket price snapshot stored at booking time (`total_price`)
- Use of `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`
- Queries designed and verified against the EventHive sample dataset (5 users, 7 events, 15 bookings)

---

## Viva Video
- Interview Q/A Video: [Interview Q/A Video Link](https://drive.google.com/drive/folders/15ePNzE-8CJbUYHKublvC4Mz5UAZ7nOSs?usp=sharing)

---

## Conclusion
EventHive demonstrates how an event management and ticket booking system can be modelled with three related tables and queried with joins, existence checks, filters, and grouped reports.
