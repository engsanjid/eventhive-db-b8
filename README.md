# EventHive — Database Design & SQL Queries

## Project Overview

EventHive is an event ticketing platform where organizers create events and attendees book tickets for those events. The database is built with PostgreSQL and has three tables: `users`, `events`, and `bookings`. A user can be an organizer, an attendee, or both — both roles can book tickets, but an organizer can only book tickets for events run by someone else. The `bookings` table connects users and events, so one user can book many events and one event can receive bookings from many users.

## Design Considerations

- Every table has an auto-generated primary key named `id`, plus `created_at` and `updated_at` timestamps that are filled automatically with `now()`. `updated_at` is refreshed whenever a row changes.
- All fields are required (`NOT NULL`), because every listed attribute is needed for the platform to work.
- `users.email` is `UNIQUE`, so the same email cannot register twice.
- `users.password` is `varchar(255)` because passwords are stored as hashes, and a hash is much longer than a plain password.
- `users.role` defaults to `'attendee'` and a check constraint allows only `'attendee'` or `'organizer'`, so no invalid role can be saved.
- `events.date` is `timestamptz` because an event start time must keep its timezone (Asia/Dhaka).
- Money (`events.price`, `bookings.total_price`) is `numeric(10,2)` so prices keep exactly two decimal places. Price can be zero for a free event but never negative: `check (price >= 0)`.
- Seat rules are protected by checks: `total_seats > 0`, and `available_seats` must stay between 0 and `total_seats`. An event starts with all seats available.
- `bookings.tickets_booked` has `check (tickets_booked >= 1)` because a booking must reserve at least one ticket.
- `bookings.status` defaults to `'confirmed'` and only `'confirmed'` or `'cancelled'` are allowed. A confirmed booking reduces `available_seats`; cancelling restores the seats and keeps the booking in the history. Cancelled bookings are excluded from ticket sales and revenue.
- `bookings.total_price` stores tickets × ticket price at the time of booking, so a later price change does not change earlier booking totals.
- A user can book the same event more than once, so there is no unique constraint on (`event_id`, `attendee_id`).

## Table Attributes

### users

| Attribute | Type | Constraints |
|---|---|---|
| id | serial | Primary key |
| name | varchar(30) | NOT NULL |
| email | varchar(50) | NOT NULL, UNIQUE |
| password | varchar(255) | NOT NULL (hashed) |
| role | varchar(50) | NOT NULL, DEFAULT 'attendee', CHECK role IN ('attendee', 'organizer') |
| created_at | timestamptz | NOT NULL, DEFAULT now() |
| updated_at | timestamptz | NOT NULL, DEFAULT now() |

### events

| Attribute | Type | Constraints |
|---|---|---|
| id | serial | Primary key |
| title | varchar(50) | NOT NULL |
| description | text | NOT NULL |
| category | varchar(30) | NOT NULL |
| date | timestamptz | NOT NULL |
| location | varchar(30) | NOT NULL |
| total_seats | int | NOT NULL, CHECK total_seats > 0 |
| available_seats | int | NOT NULL, CHECK available_seats >= 0 AND available_seats <= total_seats |
| price | numeric(10,2) | NOT NULL, CHECK price >= 0 |
| organizer_id | int | NOT NULL, Foreign key → users(id) |
| created_at | timestamptz | NOT NULL, DEFAULT now() |
| updated_at | timestamptz | NOT NULL, DEFAULT now() |

### bookings

| Attribute | Type | Constraints |
|---|---|---|
| id | serial | Primary key |
| event_id | int | NOT NULL, Foreign key → events(id) |
| attendee_id | int | NOT NULL, Foreign key → users(id) |
| tickets_booked | int | NOT NULL, CHECK tickets_booked >= 1 |
| total_price | numeric(10,2) | NOT NULL |
| status | varchar(33) | NOT NULL, DEFAULT 'confirmed', CHECK status IN ('confirmed', 'cancelled') |
| created_at | timestamptz | NOT NULL, DEFAULT now() |
| updated_at | timestamptz | NOT NULL, DEFAULT now() |

## Table Relationships

- **users 1:N events** — one organizer can run zero or more events; each event belongs to exactly one organizer (`events.organizer_id` → `users.id`).
- **users 1:N bookings** — one user can make zero or more bookings; each booking belongs to exactly one user (`bookings.attendee_id` → `users.id`).
- **events 1:N bookings** — one event can receive zero or more bookings; each booking is for exactly one event (`bookings.event_id` → `events.id`).
- Attendance is a many-to-many (M:N) relationship between users and events, resolved through the `bookings` junction table. The organizer relationship is separate from attendance.

## ERD

[View the ERD on DrawSQL](https://drawsql.app/teams/md-sanjid/diagrams/eventhive-erd)

## Query Explanations

### Query 1 — Booking history

Lists every booking, including cancelled ones, ordered by booking ID. It uses `INNER JOIN` across all three tables: `bookings` joined with `users` on `attendee_id` to get the attendee's name, and with `events` on `event_id` to get the event title. Aliases give the required column names (`booking_id`, `attendee_name`, `event_title`).

### Query 2 — Events with no booking history

Finds events that have never been booked. It uses `NOT EXISTS` with a correlated subquery: for each event, it checks whether any booking row exists with that `event_id`. An event with only cancelled bookings still has booking history, so it is not included.

### Query 3 — Available tech events

Lists `tech` category events that still have at least one available seat and start on or after 1 February 2027, 09:00 Asia/Dhaka time. Three conditions are combined with `WHERE` and `AND`, and the result is ordered by start time, then event ID.

### Query 4 — Ticket sales and revenue

Shows only events with more than two confirmed bookings. `WHERE` keeps only confirmed bookings, `GROUP BY e.id, e.title` groups bookings per event (so two events with the same title stay separate), `COUNT` and `SUM` calculate confirmed bookings, tickets sold and revenue, and `HAVING count(b.id) > 2` filters the groups. Results are ordered by revenue from highest to lowest, then by event ID.

## Viva Video



## Conclusion

This project practised designing a small relational database from business rules: choosing types and constraints, modelling 1:N and M:N relationships with foreign keys, and writing queries with joins, subqueries, grouping and aggregation. The main lesson was that constraints in the schema protect the data rules (unique email, valid roles and statuses, seat limits) before any application code runs.
