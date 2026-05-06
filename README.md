# Event Manager Backend

A simple Node.js/Express backend for an event manager application.

## Features
- **User Authentication**: Register, Login, Reset Password (using JWT).
- **Event Management**: CRUD operations for events.
- **Security**: Protected routes for creating, updating, and deleting events.

## Tech Stack
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB (Mongoose)
- **Authentication**: JWT & bcryptjs

## Installation

1. Install dependencies:
   ```bash
   npm install
   ```

2. Set up environment variables in `.env`:
   ```env
   PORT=8000
   MONGO_URL=mongodb+srv://kennynaty:kennynaty@cluster0.h2lu0jl.mongodb.net/?appName=Cluster0
   JWT_SECRET=your_jwt_secret_key
   ```

3. Start the server:
   ```bash
   node index.js
   ```

## API Endpoints

### Auth
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login and get token
- `POST /api/auth/reset-password` - Reset user password

### Events
- `GET /api/events` - Get all events
- `POST /api/events` - Create an event (Protected)
- `GET /api/events/:id` - Get event by ID
- `PUT /api/events/:id` - Update an event (Protected, Organizer only)
- `DELETE /api/events/:id` - Delete an event (Protected, Organizer only)
