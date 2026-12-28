# BookMyShow Clone — Django Full-Stack Project

A movie ticket booking project built with Python and Django. The repository documents movie filtering, booking workflows, payment handling, email confirmation, and an admin analytics dashboard.

## Features

- Multi-select genre and language filtering with pagination.
- Database-level aggregation for filter counts.
- HTML and plain-text booking confirmation email templates.
- Background email processing and retry handling with Celery.
- YouTube trailer URL validation and lazy-loaded embeds.
- Razorpay payment workflow with signature verification and webhook idempotency.
- Seat reservation workflow using database transactions and row-level locking.
- Admin analytics for bookings, revenue, theaters, and peak booking periods.
- Redis caching for selected analytics queries.

## Tech Stack

- **Backend:** Python, Django
- **Frontend:** HTML, CSS, JavaScript, Chart.js
- **Database:** SQLite for development; PostgreSQL configuration may be used for production
- **Background tasks/cache:** Celery, Celery Beat, Redis
- **Payments:** Razorpay
- **Security:** Django security middleware, CSRF protection, input sanitization, payment signature verification

## Getting Started

The repository includes a project ZIP and a requirements.txt file.

1. Clone the repository and extract the project files if using the ZIP.
2. Create and activate a Python virtual environment.
3. Install dependencies using: pip install -r requirements.txt
4. Configure the required environment variables in a local .env file.
5. Apply migrations using: python manage.py migrate
6. Create a local administrator account using: python manage.py createsuperuser
7. Start the development server using: python manage.py runserver

Open http://127.0.0.1:8000/ in your browser.

## Configuration

Keep credentials and secret values in local environment variables. Do not commit real Django secret keys, email passwords, or Razorpay credentials.

Example variable names: SECRET_KEY, DEBUG, REDIS_URL, EMAIL_HOST_USER, EMAIL_HOST_PASSWORD, RAZORPAY_KEY_ID, and RAZORPAY_KEY_SECRET.

## Background Services

For features that use Celery and Redis, start Redis, a Celery worker, and Celery Beat in separate terminals before testing the related workflows.

- redis-server
- celery -A bookmyshow worker -l info
- celery -A bookmyshow beat -l info --scheduler django_celery_beat.schedulers:DatabaseScheduler

## Project Structure

- bookmyshow/ — Django project configuration
- movies/ — Movie catalog and filtering
- bookings/ — Seat selection and reservations
- payments/ — Payment workflow and webhooks
- accounts/ — User accounts and authentication
- analytics/ — Admin analytics
- templates/ — HTML and email templates
- static/ — CSS, JavaScript, and images
- requirements.txt
- manage.py

## Notes

- Use test credentials and sandbox payment settings when testing payment workflows.
- The project is intended for development and demonstration; configure and review all production security settings before any real deployment.
