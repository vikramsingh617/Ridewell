# RideWell — MERN Car Rental Marketplace

A full-stack car rental marketplace where customers can browse and book cars, hosts can list their vehicles, and admins approve listings and oversee bookings.

## Features

- Customer and host registration/login (bcrypt password hashing, JWT authentication)
- Role-based access control for customer, host and admin
- Approved vehicle catalogue with city / category / transmission / seat / price filters
- Host vehicle submission workflow with an admin approval queue
- Booking requests with server-side price snapshots and date-overlap checks
- Booking lifecycle: `PENDING → CONFIRMED → PICKUP_PENDING → ACTIVE → RETURN_PENDING → COMPLETED`
- Customer/host booking views and admin overview metrics
- Reviews model scaffold, security headers (Helmet), API rate limiting, Zod request validation

## Tech Stack

- **Frontend:** React 18, Vite 6, React Router 7, Axios, Lucide icons
- **Backend:** Node.js, Express 4, Mongoose 8
- **Database:** MongoDB 6+ (local or Atlas)
- **Auth/Security:** JWT, bcryptjs, Helmet, express-rate-limit, Zod

## Project Structure

```
client/   React + Vite frontend (pages: Home, Cars, CarDetail, Auth, Dashboard)
server/   Express API (routes: auth, cars, bookings, admin; models: User, Car, Booking, Review)
```

## How to Run

Requirements: Node.js 20+, MongoDB 6+ running locally or an Atlas connection string.

1. Start MongoDB.
2. Copy `server/.env.example` to `server/.env` and set `MONGODB_URI` and a long random `JWT_SECRET`.
3. Install and run:

```bash
npm install
npm --prefix server install
npm --prefix client install
npm run dev
```

Web app: http://localhost:5173 · API health check: http://localhost:5000/api/health

### Create the first admin

Register a normal account, then promote its role directly in MongoDB (public admin registration is intentionally not exposed):

```js
db.users.updateOne({ email: "admin@yourdomain.com" }, { $set: { role: "admin" } })
```

## Status / Before Production

This is a working MVP foundation, not a certified production payments/insurance/KYC system — do not accept real money yet. Still needed before launch: a payment provider (e.g. Razorpay/Stripe) with signed webhooks and refunds/payouts, KYC document verification, pickup/return inspection evidence and dispute workflows, transactional/atomic booking creation for high concurrency, email/SMS OTP, refresh-token rotation, audit logs, monitoring, backups, tests, CI/CD, HTTPS and legal/insurance compliance for the operating region.

## Author

**Vikram Singh**
- GitHub: https://github.com/vikramsingh617
- LinkedIn: http://www.linkedin.com/in/vikramsingh617
