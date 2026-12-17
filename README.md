# Real-Time Chat Application --- Mini Project Assignment

## Project Objective

Build a real-time chat application where users can register, log in, and
exchange messages instantly without refreshing the page.

## 1. Fixed Technology Stack

### Frontend

-   React.js + Vite
-   JavaScript (ES6+)
-   Axios
-   React Router DOM
-   CSS

### Backend

-   Node.js
-   Express.js
-   JavaScript (ES6+)
-   `ws` (native WebSocket implementation)

### Database

-   PostgreSQL
-   Sequelize ORM

### Authentication and Validation

-   JWT (`jsonwebtoken`)
-   `bcrypt`
-   Joi

### Testing

-   Postman for REST API and WebSocket testing

### Technology Restrictions

-   Do not use Socket.IO.
-   Do not use MongoDB, Prisma, Mongoose, or TypeScript.
-   Use the native browser WebSocket API with the Node.js `ws` package.
-   Keep this technology stack unchanged throughout the project.

## 2. Authentication Requirements

### Registration

-   Collect full name, email, password, and confirm password.
-   Validate input and reject duplicate email addresses.
-   Hash passwords with `bcrypt`.
-   Store users in PostgreSQL.

### Login

-   Validate email and password.
-   Generate a JWT access token.
-   Return the token and basic user information.
-   Protect private REST APIs using JWT middleware.

### Logout

-   Clear the frontend authentication state.
-   Close the active WebSocket connection.
-   Redirect to the login page.

## 3. REST API Requirements

  Method   Endpoint               Description
  -------- ---------------------- ----------------------------
  `POST`   `/api/auth/register`   Register a user
  `POST`   `/api/auth/login`      Log in
  `GET`    `/api/auth/me`         Get the authenticated user
  `POST`   `/api/auth/logout`     Log out
  `GET`    `/api/users`           Get registered users
  `GET`    `/api/users/online`    Get online users
  `GET`    `/api/messages`        Get recent messages

Use a consistent JSON response structure and appropriate HTTP status
codes.

## 4. WebSocket Requirements

**Endpoint:** `ws://localhost:5000/ws`

### Connection Workflow

1.  The user logs in through the REST API.
2.  React receives the JWT.
3.  React opens a WebSocket connection.
4.  The client sends an `AUTH` message containing the JWT.
5.  The server verifies the token.
6.  The server marks the user online and permits chat events.

Do not accept chat messages before WebSocket authentication succeeds.

### Application Event Types

  -----------------------------------------------------------------------
  Event                   Direction               Purpose
  ----------------------- ----------------------- -----------------------
  `AUTH`                  Client → Server         Authenticate the client

  `AUTH_SUCCESS`          Server → Client         Confirm authentication

  `AUTH_ERROR`            Server → Client         Reject authentication

  `USER_JOINED`           Server → Clients        Notify clients that a
                                                  user joined

  `USER_LEFT`             Server → Clients        Notify clients that a
                                                  user disconnected

  `ONLINE_USERS`          Server → Client(s)      Send the current online
                                                  user list

  `CHAT_MESSAGE`          Both                    Send or receive a chat
                                                  message

  `ERROR`                 Server → Client         Report an
                                                  application-level error
  -----------------------------------------------------------------------

### Example Client Message

``` json
{
  "type": "CHAT_MESSAGE",
  "payload": {
    "message": "Hello everyone!"
  }
}
```

### WebSocket Implementation Requirements

-   Maintain a collection of authenticated connected clients.
-   Broadcast messages to connected users.
-   Notify clients when users join or leave.
-   Update online user lists.
-   Handle errors and unexpected disconnections.
-   Implement a ping/pong heartbeat to detect dead connections.

## 5. Database Design

### Users Table

  Column         Type / Constraint
  -------------- -----------------------------
  `id`           Primary key
  `name`         `VARCHAR`
  `email`        Unique `VARCHAR`
  `password`     `VARCHAR` (hashed password)
  `created_at`   `TIMESTAMP`

### Messages Table

  Column         Type / Constraint
  -------------- ------------------------------------
  `id`           Primary key
  `sender_id`    Foreign key referencing `users.id`
  `message`      `TEXT`
  `created_at`   `TIMESTAMP`

### Relationship

-   One user can send many messages.
-   Each message belongs to one user.

## 6. React Frontend Requirements

### Registration Page

-   Full name, email, password, and confirm password fields.
-   Register button.
-   Link to the login page.

### Login Page

-   Email and password fields.
-   Login button.
-   Link to the registration page.

### Chat Dashboard

-   Logged-in user information.
-   Online users sidebar.
-   Message history showing sender and timestamp.
-   Message input and send button.
-   Connection status: `Connecting`, `Connected`, `Disconnected`, or
    `Reconnecting`.
-   Logout button.

### React Responsibilities

-   Manage authentication state.
-   Connect to WebSocket after login.
-   Authenticate the WebSocket connection.
-   Listen for incoming events and update the UI without refreshing.
-   Handle connection errors and reconnection.
-   Close the WebSocket on logout.

## 7. Suggested Project Structure

``` text
realtime-chat/
├── backend/
│   └── src/
│       ├── config/
│       ├── controllers/
│       ├── routes/
│       ├── middlewares/
│       ├── models/
│       ├── services/
│       ├── websocket/
│       └── server.js
└── frontend/
    └── src/
        ├── components/
        ├── pages/
        ├── context/
        ├── hooks/
        ├── services/
        ├── utils/
        ├── App.jsx
        └── main.jsx
```

## 8. Development Milestones

### Milestone 1 --- Backend Authentication

-   Set up Express and PostgreSQL.
-   Configure Sequelize.
-   Create the User model.
-   Implement registration, login, password hashing, and JWT middleware.

### Milestone 2 --- REST APIs

-   Implement authenticated-user, users, online-users, and
    message-history endpoints.

### Milestone 3 --- WebSocket Backend

-   Create the HTTP server and attach `ws`.
-   Understand the HTTP Upgrade handshake.
-   Implement WebSocket authentication, client management, broadcasting,
    and join/leave events.

### Milestone 4 --- React Frontend

-   Build registration and login pages.
-   Integrate REST APIs.
-   Build the chat dashboard.
-   Connect React to WebSocket.

### Milestone 5 --- Integration and Testing

-   Open multiple browser tabs.
-   Register and log in as different users.
-   Exchange messages in real time.
-   Verify online status and disconnection handling.
-   Test reconnection.

## 9. Acceptance Criteria

-   [ ] Registration and login work.
-   [ ] Duplicate email addresses are rejected.
-   [ ] Passwords are hashed.
-   [ ] Protected REST APIs reject unauthenticated requests.
-   [ ] Only authenticated WebSocket clients can chat.
-   [ ] Messages are broadcast in real time and persisted in PostgreSQL.
-   [ ] Online user lists update correctly.
-   [ ] React updates without a page refresh.
-   [ ] Reconnection works after a temporary connection failure.
-   [ ] Logout closes the active WebSocket connection.

## 10. Interview Concepts to Understand

-   HTTP vs. WebSocket.
-   HTTP Upgrade handshake and `101 Switching Protocols`.
-   Persistent, bidirectional communication.
-   WebSocket authentication.
-   Managing multiple connected clients.
-   Broadcasting and connection lifecycle.
-   Ping/pong heartbeat.
-   Scaling WebSocket servers and Redis Pub/Sub.

## Final Instruction

Build the project independently. Start with **Milestone 1**, test REST
APIs using Postman, then implement and test the WebSocket backend with
multiple clients. Integrate React only after the backend communication
flow is understood.

The primary learning objective is to understand how REST APIs, JWT
authentication, PostgreSQL, React, and WebSocket work together in a real
application.
