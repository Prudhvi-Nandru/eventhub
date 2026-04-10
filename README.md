# EventHub API

## About the Project

EventHub is a simple backend application built to simulate an event booking system.
The main idea behind this project is to allow users to view events, book seats, and cancel reservations while making sure that overbooking does not happen.

This project was built using Django and Django REST Framework as part of a backend development assignment.

---

## What This Application Does

With this API, a user can:

* View all available events
* Filter events based on status or venue
* Reserve seats for an event
* Cancel a reservation
* Automatically update seat availability
* Prevent booking more seats than available

---

## Tech Stack Used

* Python
* Django
* Django REST Framework
* SQLite

---

## How to Run the Project

Clone the repository:

```bash
git clone https://github.com/<your-username>/eventhub-api.git
cd eventhub-api
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run migrations:

```bash
python manage.py makemigrations
python manage.py migrate
```

Start the server:

```bash
python manage.py runserver
```

Now open:
http://127.0.0.1:8000/

---

## API Endpoints

### Events

* GET `/api/events/` → Get all events
* POST `/api/events/` → Create a new event
* GET `/api/events/?status=upcoming` → Filter by status
* GET `/api/events/?venue=hyderabad` → Filter by venue

---

### Reservations

* POST `/api/reservations/` → Book seats
* GET `/api/reservations/?event_id=1` → Get reservations for an event
* POST `/api/reservations/{id}/cancel/` → Cancel a reservation

---

## Example Request

Create an event:

```json
{
  "title": "Music Concert",
  "venue": "Hyderabad",
  "date": "2025-09-20",
  "total_seats": 5,
  "available_seats": 5,
  "status": "upcoming"
}
```

---

## How Overbooking is Prevented

Before creating a reservation, the system checks:

* If the event is active (upcoming or ongoing)
* If the requested seats are available

If not, it returns an error instead of creating the booking.

---

## Design Decision

I handled seat updates inside the serializer itself.
When a reservation is created, the available seats are reduced immediately.
When a reservation is cancelled, the seats are added back.

This approach keeps the logic simple and ensures consistency.

---

## Testing

I tested the API using Postman with the following scenarios:

* Successful reservation (201 Created)
* Overbooking attempt (400 Bad Request)
* Successful cancellation (200 OK)

---

## Future Improvements

If this were a real-world application, I would:

* Use database transactions to handle concurrent bookings
* Add user authentication
* Deploy the application
* Improve logging and monitoring

---

## Author

Prudhvi Nandru
