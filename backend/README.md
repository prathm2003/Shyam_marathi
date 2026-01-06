# MERN News Backend

This is the backend part of the MERN News Channel project.

## Setup

1. Copy `.env.example` to `.env` and fill the values (MongoDB Atlas URI and JWT secret).
2. Install dependencies: `npm install`
3. Start server in development: `npm run dev` (needs nodemon) or `npm start`

## API Endpoints

- `POST /api/auth/register` - register a new user
- `POST /api/auth/login` - login (returns JWT)
- `GET /api/news` - get all news
- `POST /api/news` - add news (admin only)
- `DELETE /api/news/:id` - delete news (admin only)
- `POST /api/messages` - send message (authenticated users)
- `GET /api/messages` - get messages (admin only)

There's a `GET /seed-admin` route (development only) which will create an admin user using ADMIN_EMAIL and ADMIN_PASSWORD from environment variables.
