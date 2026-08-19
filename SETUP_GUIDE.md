# Tena Care - Setup Guide

This project uses a React frontend with a local PHP/MySQL backend.

## Requirements

- Node.js 18+
- npm
- XAMPP or another PHP + MySQL stack

## Backend Setup

1. Start Apache and MySQL in XAMPP.
2. Copy the `backend` folder into `C:\xampp\htdocs\tena-care\backend`.
3. Open `http://localhost/phpmyadmin`.
4. Run the SQL in `backend/database/schema.sql`.
5. Confirm `backend/config/db.php` matches your MySQL credentials.

## Frontend Setup

1. Install dependencies:

```bash
npm install
```

2. Confirm `.env` points at the PHP API:

```text
VITE_API_URL=http://localhost/tena-care/backend/api
```

3. Start the frontend:

```bash
npm run dev
```

## Useful Endpoints

- `GET http://localhost/tena-care/backend/api/doctors/list.php`
- `GET http://localhost/tena-care/backend/api/faqs/list.php`
- `POST http://localhost/tena-care/backend/api/auth/register.php`
- `POST http://localhost/tena-care/backend/api/auth/login.php`
- `POST http://localhost/tena-care/backend/api/appointments/book.php`
- `POST http://localhost/tena-care/backend/api/payments/process.php`

## Notes

- The frontend now talks only to the PHP backend.
- Auth state is stored in browser local storage for the demo flow.
- Payment processing is still a demo integration.
