# QuickShow: Movie Ticket Booking

A full-stack movie ticket booking app. Users browse movies, pick seats for a show and pay with Stripe Checkout. Admins manage shows, bookings and users from a separate dashboard.

[Live demo](https://quick-show-zuez.vercel.app) · [Case study](https://www.ayushagarwal.online/projects/quickshow)

![QuickShow home page](docs/screenshot.jpg)

## Features

**For users**
- Browse and search movies, open a movie for its details, and watch trailers on the home page
- Choose a date and time, then pick seats on a seat map
- Pay with Stripe Checkout and see the result under **My Bookings**
- Save movies to **Favorites**
- Sign up and log in (JWT authentication)

**For admins** (role-protected routes)
- Dashboard overview
- Add shows and list shows
- List all bookings
- Manage users

## How a booking works

1. The user selects seats for a show (date and time) in the React app.
2. The Express API re-checks that every selected seat is still free.
3. The booking is saved in MongoDB and the seats are marked occupied.
4. A Stripe Checkout session is created (it expires after 30 minutes) with the booking ID in its metadata.
5. After payment, Stripe sends a signed webhook. The API verifies the signature and only then marks the booking as paid.

## Tech stack

| Part | Tools |
|---|---|
| Client | React, Vite, Tailwind CSS, React Router, Axios, Framer Motion, React Hot Toast |
| Server | Node.js, Express, MongoDB with Mongoose |
| Auth | JSON Web Tokens, bcryptjs. The user's role is re-read from the database on every request |
| Payments | Stripe Checkout and a signature-verified webhook |
| Movie data | TMDB API |
| Hosting | Vercel (client and server are separate projects) |

## Project structure

```
client/   React app (pages, components, admin screens)
server/   Express API
  configs/       database connection
  controllers/   auth, shows, bookings, admin, users, Stripe webhook
  middleware/    JWT auth (protect, protectAdmin)
  models/        User, Movie, Show, Booking, NowPlaying
  routes/        /api/auth, /api/show, /api/booking, /api/admin, /api/user
docs/     screenshot
```

## Run it locally

You need Node.js, a MongoDB database and a Stripe account (test mode is fine).

```bash
# 1. API
cd server
npm install
cp .env.example .env     # then fill in the values
npm run server           # http://localhost:3000

# 2. Client (in another terminal)
cd client
npm install
cp .env.example .env
npm run dev
```

Environment variables:

| File | Variable | Purpose |
|---|---|---|
| `server/.env` | `MONGODB_URI` | MongoDB connection string |
| `server/.env` | `JWT_SECRET` | Secret used to sign tokens (required, there is no default) |
| `server/.env` | `STRIPE_SECRET_KEY` | Stripe secret key |
| `server/.env` | `STRIPE_WEBHOOK_SECRET` | Signing secret for the Stripe webhook |
| `client/.env` | `VITE_BASE_URL` | URL of the API |
| `client/.env` | `VITE_CURRENCY` | Currency symbol shown in the UI |
| `client/.env` | `VITE_TMDB_IMAGE_BASE_URL` | Base URL for TMDB images |

To test payments locally, forward Stripe events to the API:

```bash
stripe listen --forward-to localhost:3000/api/stripe
```

## Known limitations and next steps

- Seats are marked occupied when a booking is created, and the webhook only handles successful payments, so seats from an expired or cancelled Checkout session are not released yet.
- Seat reservation is a read-then-write. Making it a single atomic update would stop two simultaneous bookings from passing the availability check together.
- The seat map is not updated live for other visitors (WebSockets would solve this).

## Author

Built by [Ayush Agarwal](https://www.ayushagarwal.online): frontend engineer, React and Next.js.
