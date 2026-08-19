# Tena Care - Telemedicine Platform

Tena Care is a telemedicine demo for Ethiopia. It lets patients register, browse doctors, book appointments, make payments, and view FAQs in English and Amharic.

## Stack

- React 18 + TypeScript
- Vite
- Tailwind CSS
- PHP backend APIs
- MySQL database

## App Structure

```text
src/
  components/
  contexts/
  lib/
    api.ts
  pages/
  App.tsx
  main.tsx

backend/
  api/
  config/
  database/
```

## Main Features

- Patient and doctor registration/login
- Doctor listing from the PHP backend
- Appointment booking through PHP APIs
- Payment submission through PHP APIs
- FAQ loading from MySQL through PHP
- English and Amharic UI support

## Database Tables

1. `users`
2. `doctors`
3. `appointments`
4. `payments`
5. `faqs`

## Development

```bash
npm install
npm run dev
```

The frontend uses `VITE_API_URL` from `.env` and defaults to:

```text
http://localhost/tena-care/backend/api
```
