# EventHub

A backend API for a simplified event ticketing platform. Users can browse events,
reserve seats, and cancel reservations. Built with Django and Django REST Framework.

## Tech Stack

- Django 6.0
- Django REST Framework 3.17
- SQLite (default development database)

## How to Run

```bash
# 1. Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Apply migrations (creates db.sqlite3)
python manage.py migrate

# 4. Start the development server
python manage.py runserver
```

The API is then available at `http://127.0.0.1:8000/api/`.

DRF's browsable API works in the browser, or you can use Postman / curl.

## Endpoints

Base path: `/api/`

### Events

| Method              | Endpoint              | Description                                                    |
| ------------------- | --------------------- | -------------------------------------------------------------- |
| `GET`             | `/api/events/`      | List all events. Supports`?status=` and `?venue=` filters. |
| `POST`            | `/api/events/`      | Create an event. Rejects`available_seats > total_seats`.     |
| `GET`             | `/api/events/{id}/` | Retrieve a single event, including`reservations_count`.      |
| `PUT` / `PATCH` | `/api/events/{id}/` | Update an event.                                               |
| `DELETE`          | `/api/events/{id}/` | Delete an event.                                               |

**Filtering examples**

- `/api/events/?status=upcoming` — events with a given status.
- `/api/events/?venue=mumbai` — case-insensitive partial match on venue.

### Reservations

| Method   | Endpoint                           | Description                                           |
| -------- | ---------------------------------- | ----------------------------------------------------- |
| `GET`  | `/api/reservations/`             | List all reservations. Supports`?event_id=` filter. |
| `POST` | `/api/reservations/`             | Create a reservation. Deducts seats from the event.   |
| `GET`  | `/api/reservations/{id}/`        | Retrieve a single reservation.                        |
| `POST` | `/api/reservations/{id}/cancel/` | Cancel a reservation and restore its seats.           |

A reservation is rejected (`400`) when:

- `seats_reserved` is less than 1,
- the event is not `upcoming` or `ongoing`, or
- the requested seats exceed the event's `available_seats` (overbooking).

## Sample Requests

**Create an event** — `POST /api/events/`

```json
{
  "title": "PyCon India 2025",
  "venue": "NIMHANS Convention Centre, Bangalore",
  "date": "2025-09-20",
  "total_seats": 500,
  "available_seats": 500,
  "status": "upcoming"
}
```

**Reserve seats** — `POST /api/reservations/`

```json
{
  "event": 1,
  "attendee_name": "Priya Sharma",
  "attendee_email": "priya@example.com",
  "seats_reserved": 2
}
```

**Overbooking response** — `400 Bad Request`

```json
{ "non_field_errors": ["Only 1 seat(s) available."] }
```

**Cancel a reservation** — `POST /api/reservations/1/cancel/`

No request body needed. Returns the updated reservation with `status: "cancelled"`.

## Request Logging

`events/middleware.py` contains `RequestLoggingMiddleware`, which logs the method,
path, status code, and duration of every request to the terminal, e.g.:

```
POST /api/reservations/ - 201 - 0.01s
```

## Design Decision

**Seat deduction lives inside `ReservationSerializer.create()`.** When a reservation
is created, the same method both saves the reservation and decrements the event's
`available_seats`. Keeping both writes in one place means availability can never drift
out of sync with the reservations that caused it, and the validation that guards against
overbooking sits right next to the write it protects.

For this assignment a single `create()` method is enough. In a high-concurrency
production system, two users could read the same `available_seats` before either writes,
so both bookings would succeed and oversell the event. The fix is to wrap the read,
check, and write in a `transaction.atomic()` block with row locking
(`select_for_update()`), which is a topic for a later session.
