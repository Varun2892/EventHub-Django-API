# EventHub – Django REST API

**EventHub** is a Django REST Framework-based Event Management and Reservation API designed to manage events and handle seat reservations efficiently.

## 🚀 Features

- Create and manage events.
- View all available events.
- Retrieve individual event details.
- Update and delete existing events.
- Register attendees for events.
- Reserve multiple seats.
- Validate seat availability before confirming reservations.
- Automatically update available seat counts.
- Track reservation status.

## 🛠️ Technologies Used

- Python
- Django
- Django REST Framework
- SQLite
- RESTful API

## 📁 Project Structure

```text
EventHub/
├── eventhub/
├── events/
│   ├── migrations/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│   └── admin.py
├── manage.py
├── requirements.txt
└── .gitignore
```

## ⚙️ Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/Varun2892/EventHub-Django-API.git
cd EventHub-Django-API
```

**2. Create a virtual environment**

```bash
python3 -m venv venv
```

**3. Activate the environment**

```bash
source venv/bin/activate
```

**4. Install dependencies**

```bash
pip install -r requirements.txt
```

**5. Apply database migrations**

```bash
python manage.py migrate
```

**6. Run the development server**

```bash
python manage.py runserver
```

Open your browser:

`http://127.0.0.1:8000/`

## 🔗 API Endpoints

### Events API

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/api/events/` | Retrieve all events |
| POST | `/api/events/` | Create a new event |
| GET | `/api/events/1/` | Retrieve event details |
| PUT | `/api/events/1/` | Update an event |
| PATCH | `/api/events/1/` | Partially update an event |
| DELETE | `/api/events/1/` | Delete an event |

### Reservations API

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/api/reservations/` | Retrieve all reservations |
| POST | `/api/reservations/` | Create a reservation |

## 🧪 API Testing

The API was tested using the Django REST Framework Browsable API.

Tested operations include:
- Event creation and retrieval.
- Event updates using PUT.
- Reservation creation.
- Seat availability validation.
- Reservation listing.
- Automatic seat count updates.

## 🎯 Project Objective

To develop a RESTful event management system that simplifies event creation, attendee registration, and seat reservation while maintaining accurate seat availability.

## 👨‍💻 Author

**Varun Srinivas K G**

GitHub: [Varun2892](https://github.com/Varun2892)

---

⭐ If you find this project interesting, feel free to explore the repository!